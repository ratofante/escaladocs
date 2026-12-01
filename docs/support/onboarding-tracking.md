---
title: "Onboarding tracking"
sidebar_label: "Onboarding tracking"
sidebar_position: 1
description: "Which table or view answers each Support question about a new account: where the person signed up from, whether they named a brand, whether the store connected, and where the people who come from a phone stop."
---

# Onboarding tracking

*After this page you can take a Support question about a new account and know which view to query, what an empty column means, and which two queries show where the people who sign up from a phone stop.*

<small>~8 min · Built on: ESC-855, `features/tracking/README.md`, `features/tracking/org-activity/support-guide.md`</small>

:::tip[In simple terms]

A person sees an ad, opens the sign-up page, creates an account, names a brand, connects the store, finishes the onboarding and, some hours later, sees their first data. Until now that road was recorded in three separate places that did not know about each other: the sign-up pages kept an anonymous log of the browser, the account lived in the login provider, and the setup steps were recorded per organization. Nobody could ask "of the people who signed up from Instagram on a phone, how many connected a store" because nothing joined the three.

The change closes that gap with two links. The first authenticated screen after the sign-up writes one row that says "this browser became this account". The first screen that creates an organization's setup record writes who created it. With those two links, one person is one chain: browser, account, organization, steps.

On top of the chain there is one view, one row per account, with the sign-up device on the left, the organization in the middle and the setup milestones on the right. A Support question about a new account starts there. Questions about one brand's steps, failures and pending attempts keep going to the activity tables, as before. Questions about visits that never became an account go to the visits view, because the funnel only lists accounts.

Three things to keep in mind when reading it. An empty organization means "this user created no organization", which includes invited members. The device is the device of the sign-up, not of each later step. And nothing in these tables holds an email, a phone or a name: the chain is built on ids the system already had. The sign-up log does keep one piece of personal data, the address each request came from, but only as a lead for spotting a person who switched browser; the chain never uses it (see [Sign-up: the address](./signup-address.md)).

:::

## 1. Three ids, one thread

A person leaves three ids behind: the browser's random visitor id, set by a cookie on the sign-up pages; the login provider's user id, born when the account is created; and the organization id, born when a brand is named. The change joins each one to the next with a row the system writes itself, so Support never has to match by email or by time.

In the code, the first authenticated screens (`/org-selection`, and `/onboarding` as a fallback) call `recordAccountCreated`, which inserts one `account_created` row into `signup_event` with the visitor id taken from the `esc_vid` cookie or from the metadata the sign-up page stored on the user. The insert carries its own deduplication: a second render, or the other screen, writes nothing. The row is dated at the user's creation in the login provider, not at the render.

```ts title="features/tracking/signup/record-account-created.ts · L81–L89"
        `INSERT INTO signup_event
           (visitor_id, page, event, device_type, os, browser, in_app, user_agent,
            has_fbclid, lead, clerk_user_id, created_at)
         SELECT $1::text, $2::text, 'account_created', $3::text, $4::text, $5::text, $6::text,
                $7::text, false, $8::text, $9::text, COALESCE($10::timestamptz, now())
          WHERE NOT EXISTS (
                  SELECT 1 FROM signup_event
                   WHERE event = 'account_created' AND clerk_user_id = $9::text
                )`,
```

Migration 039 adds a partial unique index on `(clerk_user_id) WHERE event = 'account_created'`, so the `NOT EXISTS` is an index probe and two renders racing past it cannot leave two rows (`docs/migrations/039_signup_event_account_created_index.sql · L33–L35`).

:::info[Why this way]

The alternative was matching a visit to an account by IP address and time. An IP is shared by a household or a mobile carrier and changes between the sign-up and the first screen. The visitor id is already on the user's metadata, so the join is exact. Since migration 043 the sign-up log stores the address on every row, including `account_created`, but only for the team's browser-switch queries: the account join still never reads it.

:::

## 2. The creator of the organization

The setup record of an organization did not say who created it. Attempts carry a user, but a record born from a page render had none, so the chain stopped at the account. Now the record carries its creator: the user of the request that created it, set once and never overwritten.

In the code, the three places that create a setup record (`ensureOrg` on the onboarding's first render, `ensurePixelOrg` on the first Pixel visit, and the safety net inside `openStepAttempt`) write `org_activity.created_by` with a first-wins upsert.

```ts title="features/tracking/org-activity/ensure-org.ts · L33–L39"
      `INSERT INTO org_activity (org_id, lead, store_platform, created_by)
       VALUES ($1, $2::text, $3::text, $4::text)
       ON CONFLICT (org_id) DO UPDATE
         SET last_activity_at = now(),
             lead = COALESCE(org_activity.lead, EXCLUDED.lead),
             store_platform = COALESCE(EXCLUDED.store_platform, org_activity.store_platform),
             created_by = COALESCE(org_activity.created_by, EXCLUDED.created_by)
```

Records born before the column took the earliest user who opened an attempt for that organization (migration 038 did the backfill). Records with no such attempt have no creator, and their account shows an empty organization in the funnel.

:::info[Why this way]

The login provider has its own notion of owner, a role that can be transferred. The creator here is a fact about the first request, which is what the funnel needs: for a new brand, the person who named it is the one whose onboarding's first render creates the record, so the two coincide without reading the login provider.

:::

## 3. The funnel view: one row per account

With the two links in place, one view does the joins once so every query starts from the same row. It is called `onboarding_funnel`. Each row is an account with its visit on the left (device, in-app browser, method, ad attribution, sign-up milestones), the organization it created in the middle, and that organization's milestones on the right: the first store-connect intent and its first success, the onboarding completion, the dashboard request and the first data.

In the code, the view is created by migration 038. Its first part keeps the earliest `account_created` per user, then four left joins add the visit, the organization, its summary and its `store.connect` attempts.

```sql title="docs/migrations/038_org_activity_created_by_funnel.sql · L62–L113"
CREATE VIEW onboarding_funnel AS
WITH account AS (
  SELECT DISTINCT ON (e.clerk_user_id)
         e.clerk_user_id,
         e.visitor_id,
         e.created_at AS account_created_at,
         e.page,
         e.lead
    FROM signup_event e
   WHERE e.event = 'account_created'
     AND e.clerk_user_id IS NOT NULL
   ORDER BY e.clerk_user_id, e.created_at, e.id
)
…
  FROM account a
  LEFT JOIN signup_visit v         ON v.visitor_id = a.visitor_id
  LEFT JOIN org_activity o         ON o.created_by = a.clerk_user_id
  LEFT JOIN org_activity_summary s ON s.org_id = o.org_id
  LEFT JOIN LATERAL (
         SELECT min(st.started_at) AS store_connect_started_at,
                min(st.ended_at) FILTER (WHERE st.result = 'success') AS store_connected_at
           FROM org_activity_step st
          WHERE st.org_id = o.org_id
            AND st.step = 'store.connect'
       ) sc ON true;
```

Only the `reader` role can select from it, as with the other activity views. Every column is documented in the support guide, section 3, under `onboarding_funnel`.

:::info[Why this way]

A view instead of a table that a job fills: the joins are cheap (the four funnel queries of the guide run under 200 ms on the shared database), and a view can never be stale or need a backfill when a step closes late. A user who created two organizations has two rows on purpose, so the organization side is never lost; the queries that count accounts collapse them (section 5).

:::

:::warning[Gotcha]

Three empties that look alike and are not. An empty `org_id` means "creator of no setup record": a person who never named a brand, **or an invited member** (the inviter is the creator), **or** a brand whose first onboarding render never happened. An empty `visitor_id` means the account has no visit: an invited user, or a sign-up from before the visit log existed, so its device columns are empty too. And the device columns are always the sign-up's: a person who signed up on a phone and connected the store from a laptop shows as the phone. Before this change ships to production, the account row was written only on the onboarding's first render, so accounts from those months appear only if their user came back.

:::

## 4. Which target answers which question

The right target depends on what the question is about. The funnel is for accounts. One brand's steps are in the activity tables. Visits that never became an account are only in the visits view.

| The question is about… | Target | Query in the support guide |
| --- | --- | --- |
| A cohort of accounts (per day, device, campaign) and how far each got | `onboarding_funnel` | 6.21, 6.22 |
| One account: did they name a brand, connect the store, see data | `onboarding_funnel` filtered by `clerk_user_id` | 6.23, 6.24 |
| One brand: what it has pending, what failed, how many tries | `org_activity`, `org_activity_step`, `org_activity_open_step` | 6.1, 6.2 |
| One brand's onboarding milestones and its historical syncs | `org_activity_summary`, `jobs` | 6.18 |
| Browsers that opened the sign-up and never created an account | `signup_visit` | the sign-up section of the guide |
| Everything one browser did on the sign-up pages, event by event | `signup_event` filtered by `visitor_id` | none, a plain `SELECT` ordered by `created_at` |

In the code, the "one brand, what is pending" question reads the open attempts joined to their full rows.

```sql title="features/tracking/org-activity/support-guide.md · L448–L462"
SELECT p.area,
       p.step,
       p.surface,
       p.destination_id,
       s.phase,
       p.started_at,
       p.last_seen_at,
       p.idle_for,
       p.view_count,
       s.started_by,
       s.payload
  FROM org_activity_open_step p
  JOIN org_activity_step s ON s.id = p.id
 WHERE p.org_id = :org_id
 ORDER BY p.area, p.last_seen_at DESC;
```

To go from a funnel row to its brand, take its `org_id` into 6.1 and 6.2. To go from a brand back to its sign-up, take `org_activity.created_by` into the funnel's `clerk_user_id`. Every query in the guide is a `SELECT` with `:placeholders` to replace by hand.

:::info[Why this way]

One wide table for everything would have been simpler to query and wrong for two of the three questions: the per-brand history has many rows per organization, and the visits have no account to hang on. Three targets, one join key between each pair, keeps every row meaning one thing.

:::

## 5. Where the phone users stop

The question that motivated the change is "where do the people who come from a phone stop". The guide answers it with two queries over the funnel. The first counts, per day of account creation and per device kind, how many accounts reached each milestone. The column where the count of a device kind falls the most is the step where those people stop.

In the code, the query collapses each user to their first organization before counting, so a user with two brands counts once, and groups the device by the **device kind**: the in-app browser when there is one, otherwise the device type, and `no visit` for accounts with no visit.

```sql title="features/tracking/org-activity/support-guide.md · L1028–L1044"
WITH account AS (
  SELECT DISTINCT ON (f.clerk_user_id) f.*
    FROM onboarding_funnel f
   WHERE f.account_created_at >= now() - interval '14 days'
   ORDER BY f.clerk_user_id, f.org_started_at NULLS LAST
)
SELECT (account_created_at AT TIME ZONE 'America/Argentina/Buenos_Aires')::date AS day,
       COALESCE('in-app ' || in_app, device_type, 'no visit')                 AS device_kind,
       count(*)                        AS accounts,
       count(org_id)                   AS with_organization,
       count(store_connect_started_at) AS store_intent,
       count(store_connected_at)       AS store_connected,
       count(onboarding_completed_at)  AS onboarding_completed,
       count(first_data_at)            AS first_data
  FROM account
 GROUP BY 1, 2
 ORDER BY 1 DESC, 2;
```

The second query lists the accounts that opened a store connection and never finished it, with the sign-up's device, operating system and browser, so Support can call the brand knowing what they were holding.

```sql title="features/tracking/org-activity/support-guide.md · L1101–L1113"
SELECT f.clerk_user_id,
       f.org_id,
       f.account_created_at,
       f.store_connect_started_at,
       COALESCE('in-app ' || f.in_app, f.device_type, 'no visit') AS device_kind,
       f.in_app,
       f.os,
       f.browser
  FROM onboarding_funnel f
 WHERE f.store_connect_started_at IS NOT NULL
   AND f.store_connected_at IS NULL
   AND f.account_created_at >= now() - interval '30 days'
 ORDER BY f.store_connect_started_at DESC;
```

Query 6.22 of the guide gives the median time between consecutive milestones per device kind, and 6.23 the accounts that never named a brand after N days, with the invited-member caveat of section 3.

:::info[Why this way]

Counting with `count(column)` over one wide row, instead of joining step tables per milestone, means every milestone is counted on the same set of accounts, so the funnel can only go down from left to right. A drop between two adjacent columns is a real drop, not a join artefact.

:::

## Follow a request

1. **Browser** · opens `/sign-up` from an ad. The middleware sets the `esc_vid` cookie; the page writes `page_served` and the browser reports the later events to `signup_event`.
2. **Browser** · creates the account. The sign-up page copies the visitor id into the user's metadata, so the join survives a change of browser.
3. **Server** · renders `/org-selection`. `recordAccountCreated` inserts the `account_created` row, once per user, dated at the account's creation.
4. **Browser** · names a brand. The login provider sends it to `/onboarding`.
5. **Server** · renders `/onboarding`. `ensureOrg` creates the `org_activity` record with `created_by` = this user. The chain is complete.
6. **Browser** · taps "Conectar" on the store. The intent opens a `store.connect` attempt; the OAuth callback closes it with `success` or `failure`.
7. **Server** · the onboarding completes, the dashboard requests the sync, the data service finishes the historical job. `org_activity_summary` reads each milestone from where it lives.
8. **Support** · selects the user's row from `onboarding_funnel` and sees every step above as a column, empty where the person stopped.

## Where to look

| Role | File |
| --- | --- |
| The feature's overview and the identity thread | `features/tracking/README.md` |
| The full Support guide: columns, reading rules, 24 queries, FAQ | `features/tracking/org-activity/support-guide.md` |
| The account row writer | `features/tracking/signup/record-account-created.ts` |
| The creator of the organization | `features/tracking/org-activity/ensure-org.ts` |
| The funnel view and the creator backfill | `docs/migrations/038_org_activity_created_by_funnel.sql` |
| One account row per user, by index | `docs/migrations/039_signup_event_account_created_index.sql` |
| The sign-up log and the visits view | `docs/migrations/035_signup_event.sql` |
| The view's columns, as the app reads them | `features/tracking/funnel/get-onboarding-funnel.schema.ts` |

## Terms

- **Visitor**: a browser on the sign-up pages, identified by the `esc_vid` cookie. Never a person.
- **Account**: the login provider's user, recorded once as `account_created` on the first authenticated screen.
- **Creator**: the user of the request that created an organization's setup record (`org_activity.created_by`). Set once.
- **Funnel row**: one row of `onboarding_funnel`: an account, its visit, the organization it created and that organization's milestones.
- **Device kind**: how the queries group devices: `in-app instagram`, `in-app facebook`, `in-app other`, else `mobile` / `desktop` / `tablet`, or `no visit`.
- **Milestone**: the first time an account or organization reached a point of the funnel. Later repeats change nothing.
- **Attempt**: one row of `org_activity_step`: an intent that opened a step and, when resolved, its close with a result.
