---
title: "Sign-up tracking: the address"
sidebar_label: "Sign-up: the address"
sidebar_position: 3
description: "Why the sign-up visit log now stores the client IP address on every row, how it is read and validated, what it may and may not be used for, and the two queries that pair visitors by address and check that pairing against the exact hand-offs."
---

# Sign-up tracking: the address

*After this page you can say where the address on a sign-up row comes from, why it is stored as it is, which query pairs two browsers by it, and why a pair by address is a lead to check, never a match.*

<small>~8 min · Built on: change `esc-872-visitor-ip-join` (PR #743, ESC-872, merged 2026-12-01), migration `043_signup_event_ip.sql`, `features/tracking/signup/README.md` (section "Personal data: the address, nothing else", queries 7 to 9), `features/tracking/GLOSSARY.md`</small>

:::tip[In simple terms]

The sign-up log follows a browser, not a person. A cookie gives each browser a random id, and every event the page records hangs on that id. That works until the person changes browser. Someone who taps the ad inside Instagram, gets stuck, and copies the link into Chrome becomes two visitors that nothing joins: the first one looks like an abandon, the second one like a stranger who came from nowhere.

A link of ours can carry the first browser's id into the second, and when it does the two visits are joined for certain. But nobody switches browser through a link of ours yet, and the person who switches by hand carries nothing of ours across. The one thing both browsers share is the network they are on.

So every row of the log now keeps the address the request came from. Two visitors from the same address a few minutes apart may be one person who switched browser. They may also be two strangers on the same mobile operator, which puts many people behind one address. The address is therefore a lead for the team's queries, never a way to say who someone is: nothing grants access on it and nothing merges two visitors on it.

An address is personal data. It is the only one the log keeps: no email, no phone, no name.

:::

## 1. One reading of the address

Every place that writes a sign-up row needs the same answer to "where did this request come from". Behind the hosting provider, the connection itself comes from the provider's machines, so the person's public address is the first entry of the forwarded-for header. A header can also carry garbage, and the database column only accepts a real address, so the value is checked before it is stored.

In the code, `clientIp` (`features/tracking/signup/client-ip.ts`) takes the first value of `x-forwarded-for`, or `x-real-ip` without it, and returns it only when Node's `isIP` reads an IPv4 or IPv6 address. A malformed header such as `unknown` gives `null`, so the row is still written, with no address. It takes anything with a `get(name)` method, so a page's `headers()` and a `Request`'s headers both work.

```ts title="features/tracking/signup/client-ip.ts · L14–L18"
export function clientIp(headers: { get(name: string): string | null }): string | null {
  const forwarded = headers.get('x-forwarded-for');
  const raw = forwarded ? forwarded.split(',')[0].trim() : headers.get('x-real-ip')?.trim();
  return raw && isIP(raw) !== 0 ? raw : null;
}
```

It is exported from `features/tracking/server.ts` only, never from the feature's `index.ts`. `node:net` is not an Edge module, and the middleware bundles `index.ts`.

:::info[Why this way]

The OAuth rate limiter already had its own reading of the address (`lib/oauth/rate-limit.ts`), without the validation. Storing an unchecked value in an `inet` column would fail the cast and lose the whole row, so the sign-up log got its own reader that returns null instead. One function for every writer means every row reads the address the same way.

:::

## 2. Every writer stores it

The address is on every row, whoever writes it. The two sign-up pages write their server render, the public endpoint writes what the browser reports, and the first authenticated screens write the account. All of them pass the same reading to the writer.

In the code, the pages `app/(brand)/sign-up/[[...sign-up]]/page.tsx` and `app/registro/[[...registro]]/page.tsx` pass `ip: clientIp(headerStore)` to `recordSignupEvent`. The screens `features/onboarding/pages/org-selection-page.tsx` and `onboarding-page.tsx` pass it to `recordAccountCreated`. The endpoint `POST /api/signup-event` reads it once and uses it twice: as the key of its rate limit, and on the row.

```ts title="features/tracking/api/signup-event.ts · L41–L50"
  const ip = clientIp(req.headers);
  if (ip) {
    const decision = await checkRateLimit(`signup:${ip}`, SIGNUP_EVENTS_PER_MINUTE);
    if (decision && !decision.allowed) {
      return new NextResponse(null, {
        status: 429,
        headers: { 'Retry-After': String(decision.retryAfterSeconds) },
      });
    }
  }
```

The limit is 120 events a minute per address. A request with no well-formed address is not counted, as before. The writer casts the value with `$23::inet`, and a failed write is one log line, never an error the person sees.

:::info[Why this way]

The endpoint already counted requests per address to stop floods. Storing the same value it counts means the row and the limiter can never disagree about where a request came from.

:::

## 3. The column, the index and the view

The address lives in a new column of the sign-up log, with an index built for the one question it answers: which other rows came from this address around this time. The visits view, one row per browser, also gained the address of the browser's first row.

In the code, migration `docs/migrations/043_signup_event_ip.sql` adds `ip inet` to `signup_event`, null on every row written before it. It adds a partial index on `(ip, created_at)` that skips the rows with no address. It also replaces `signup_visit` with one more column, `ip`, appended last so the funnel view `onboarding_funnel` that reads it keeps working. It ran on the shared database on 2026-11-30.

```sql title="docs/migrations/043_signup_event_ip.sql · L30–L34"
ALTER TABLE public.signup_event ADD COLUMN IF NOT EXISTS ip inet;

CREATE INDEX IF NOT EXISTS signup_event_ip_created_idx
    ON public.signup_event (ip, created_at)
 WHERE ip IS NOT NULL;
```

The view's `ip` is the address of the same row the device fields come from: the visitor's first `page_served`, or its first row of any kind when it has none. A browser that moves from WiFi to mobile data has later rows on another address, so the pairing query reads the table, not the view column.

:::info[Why this way]

`inet` instead of text validates the value and lets Postgres compare IPv4 and IPv6 addresses natively. The view column is appended at the end because `CREATE OR REPLACE VIEW` can add columns only there, and dropping the view would also drop `onboarding_funnel`.

:::

:::warning[Gotcha]

Staging and production write the same table. The migration had to run before the first staging deploy of this code: until then, every insert named a column that did not exist and failed, and the log stopped filling. The reverse also holds. Until production runs this code, production keeps inserting without the column, so a row with `ip` NULL written after 2026-11-30 is a **production** row. The feature doc checked this against the staging deployment's runtime logs: 221 such rows in two hours, none from a staging request. Queries 8 and 9 already leave them out with `ip IS NOT NULL`.

:::

## 4. Personal data: what the address is, and what it is not

The address is stored as it arrives, on every row, with no hash, no truncation and no expiry. That was a decision of 2026-11-30, taken for the team lead, to answer the browser-switch question. An IP address is personal data under Argentina's law 25.326 and under the GDPR.

The address is a join key for the team's queries, always read with a time window. It is never a visitor's identity. A mobile operator shares one public address among many people at once, and one person changes address when the phone moves from WiFi to mobile data. Nothing grants access on it, and nothing merges two visitors on it. The visitor id still comes from the cookie and is not derived from the address.

:::warning[Gotcha]

Whoever maintains a published privacy policy must know the address is stored. The [Onboarding tracking](./onboarding-tracking.md) page explains why the account join does not use it: the join from visit to account is exact through the visitor id and needs no address.

:::

## 5. Two browsers, one person: the exact link and the lead

The feature doc has three queries for the browser switch. Query 7 reads the exact pairs: a visit that opened `/sign-up` through a link of ours carrying `?visitor=<id>` stores that id as `handoff_from`, so the two browsers are the same person for certain. No page of ours sends that link yet, so today only manual walks produce those pairs. Query 8 reads the leads: pairs of visitors from the same address, the second one's first event within a window after the first one's. Query 9 checks the second against the first.

In the code, query 8 takes each visitor's first event per address in the last week, leaves bots and link previews out, and joins the list to itself on the address inside the window. Each pair appears once, the earlier visitor first. The window is a parameter, 30 minutes by default.

```sql title="features/tracking/signup/README.md · L354–L369"
SELECT a.ip,
       a.visitor_id                                      AS from_visitor,
       COALESCE('in-app ' || va.in_app, va.device_type) AS from_device,
       a.first_at                                        AS from_first_at,
       b.visitor_id                                      AS to_visitor,
       COALESCE('in-app ' || vb.in_app, vb.device_type) AS to_device,
       b.first_at - a.first_at                           AS gap,
       vb.created_at IS NOT NULL                         AS has_account
  FROM firsts a
  JOIN firsts b
    ON b.ip = a.ip
   AND (a.first_at, a.visitor_id) < (b.first_at, b.visitor_id)
   AND b.first_at <= a.first_at + :window
  JOIN signup_visit va ON va.visitor_id = a.visitor_id
  JOIN signup_visit vb ON vb.visitor_id = b.visitor_id
 ORDER BY a.first_at DESC;
```

In `psql`, set the window with `\set window 'interval ''30 minutes'''`. Elsewhere, replace `:window` with `interval '30 minutes'`. An address shared by dozens of visitors in one window belongs to an operator, not a person: grouping by `a.ip` and ordering by the count shows them.

Query 9 takes the exact pairs of query 7 and asks, for each one, whether both browsers had the same address and how long the switch took. Its aggregate gives the share the address finds (`same_ip`), the misses (`different_ip`, from WiFi to mobile data or IPv6 rotation), the pairs from before the column (`no_ip`), and `gap_p90`: the window that would recover nine pairs in ten. That last number is how to tune query 8's window.

:::info[Why this way]

Merging visitors by address would have been simpler to query and wrong in the case that matters most: the phones on mobile data, where one address is many people. Keeping the address as a lead, and checking it against the pairs that are certain, measures how often it is right before anyone relies on it.

:::

:::warning[Gotcha]

Until the in-app "open in browser" button ships, query 9 only sees manual walks. Read its numbers as a smoke test, not a statistic, and keep the window at 30 minutes. A switch of browser during the Google step never reaches our site at all: the identity provider refuses the return in the second browser, so neither query can see it.

:::

## Follow a request

1. **Person** · taps the ad inside Instagram on mobile data. The in-app browser opens `/sign-up`.
2. **Middleware** · gives the browser its `esc_vid` cookie: visitor A.
3. **Server page** · writes `page_served` with `ip` read by `clientIp` from the first `x-forwarded-for` value.
4. **Browser** · reports `page_ready` and the later events to `POST /api/signup-event`. The endpoint counts the address against its limit, then writes each row with the same address.
5. **Person** · gets stuck, copies the link and opens it in Chrome on the same phone. Chrome has no cookie of ours: visitor B, with the same address if the phone stayed on the same network.
6. **Server** · B's rows carry the address too. No link of ours joined them, so `handoff_from` is empty.
7. **Team** · runs query 8 with a 30-minute window. A and B appear as a pair, with their device kinds and whether B ended in an account.
8. **Team** · runs query 9 to see how often the address finds the pairs known for certain, and tunes the window from `gap_p90`.

## Where to look

| Role | File |
| --- | --- |
| Reading and validating the address | `features/tracking/signup/client-ip.ts` (+ test) |
| Server-only export of the reader | `features/tracking/server.ts` |
| The endpoint: rate limit and row on one address | `features/tracking/api/signup-event.ts` |
| The writers that store it | `features/tracking/signup/record-signup-event.ts`, `features/tracking/signup/record-account-created.ts` |
| The pages and screens that pass it | `app/(brand)/sign-up/[[...sign-up]]/page.tsx`, `app/registro/[[...registro]]/page.tsx`, `features/onboarding/pages/org-selection-page.tsx`, `features/onboarding/pages/onboarding-page.tsx` |
| Column, index and view | `docs/migrations/043_signup_event_ip.sql`, `docs/db_schemas/postgres/signup_event.sql` |
| The personal-data decision and queries 7, 8 and 9 | `features/tracking/signup/README.md` |
| Vocabulary (address, visitor, hand-off) | `features/tracking/GLOSSARY.md` |
| The two sign-up pages and what each records | [Sign-up: the two pages](./signup-two-pages.md) |

## Terms

- **Address**: the client IP of the request that wrote a row (`ip`), stored as it is on every row of `signup_event`. A join key read with a time window, never a visitor's identity.
- **Visitor**: a browser on the sign-up pages, identified by the `esc_vid` cookie. Never a person, and not derived from the address.
- **Hand-off**: a visit that opened through a link of ours carrying another browser's id, stored as `handoff_from`. The exact pairs of query 7.
- **Address pair**: two visitors from the same address within the window, the leads of query 8. A hypothesis, never a merge.
- **Window**: the longest gap query 8 accepts between two visitors' first events at one address. 30 minutes by default, tuned with query 9.
