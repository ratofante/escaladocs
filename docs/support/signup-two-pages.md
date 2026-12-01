---
title: "Sign-up tracking: the two pages"
sidebar_label: "Sign-up: the two pages"
sidebar_position: 2
description: "What the change signup-registro-parity-visibility records on the classic sign-up page, how a seen load is told from an unseen one on both pages, and how the onboarding tracking reads once an ad splits its traffic between /sign-up and /registro."
---

# Sign-up tracking: the two pages

*After this page you can say which events each sign-up page records and from where, why a load that nobody saw no longer counts as a visit, and which query compares the two pages once the ad splits its traffic.*

<small>~9 min · Built on: change `signup-registro-parity-visibility` (branch `signup-issues`, commits `045a5b527` and `1dd546e32`, the second one after the staging walk of 2026-12-01), `features/tracking/signup/README.md`, ESC-854, ESC-872</small>

:::tip[In simple terms]

Two sign-up pages run side by side. The new one is the flow the team built in October. The classic one shows the identity provider's own form, exactly as it was before the redesign. Customer Support is about to run one ad that sends half of the people to each page, to learn whether the new page itself is what loses them.

Until now that comparison could not be made. The new page recorded every moment of a visit: the page loading, the tap on Google or on email, the page really leaving for Google, the return, each screen after it, each error. The classic page recorded only that it loaded. Everything between the load and the account was dark.

This change gives the classic page the same moments, with the same names, without touching the form. A small companion sits next to the form, listens to the taps as they happen, reads the sign-up the identity provider keeps in the browser, and reports what it sees. The form itself does not know the companion is there, so the comparison still measures the form as it ships today.

The change also fixes a blind spot that affected both pages. A page can load without anyone seeing it: a browser or an app fetches it ahead of a tap, or it loads in a background tab. Those loads counted as visits, which made every rate look worse than it was, most of all inside Instagram. Now each load says whether it was on screen, and a page that loaded hidden says when it was finally shown. The server, in turn, notes when a request was a prefetch rather than a person.

With that, the funnel query counts people who saw the page, on both pages, and each row of one page has its counterpart on the other. Nothing changes for the person signing up.

:::

## 1. A companion next to the form, never inside it

The classic page is the control arm of the test, so the rule is that nothing of ours is passed to the identity provider's form and nothing changes it. The companion is a component rendered next to the form that draws nothing, registers only listeners that read, never calls a method of the identity provider and never changes the page. It replaces the one-line component that used to send "the page loaded".

In the code, the page `app/registro/[[...registro]]/page.tsx` renders Clerk's prebuilt `<SignUp>` and, right after it, `ClassicSignUpObserver`. The `<SignUp>` block is byte-for-byte what it was; the only change on the page is the line below it and one more header the server reads (section 4).

```tsx title="app/registro/[[...registro]]/page.tsx · L82–L90"
      <SignUp
        path="/registro"
        routing="path"
        signInUrl="/sign-in"
        fallbackRedirectUrl="/"
        unsafeMetadata={unsafeMetadata}
        appearance={classicAuthAppearance}
      />
      <ClassicSignUpObserver page="registro" lead={lead} segment={segment} />
```

:::info[Why this way]

Wrapping the form, or passing it a callback, would have been simpler, but any prop added to the form is a difference between the two arms of the test, and the test exists to measure the form as it is. A sibling that only reads keeps the control arm clean.

:::

## 2. Taps from the page, steps from the shared sign-up

The companion needs two kinds of facts. The tap on Google or on the submit button has to be caught at the moment it happens, before the bot check runs, because the time between the tap and the page leaving is one of the things the ticket wants to compare. The screens after it (phone code, email code, missing data) and their errors come from somewhere else: the identity provider keeps one object in the browser for the sign-up in progress, the form writes to it, and anyone can read it.

In the code, a `click` listener on the document, registered in the capture phase and passive, classifies the tapped button by the classes Clerk gives its elements (`classifyClerkTap`, `features/tracking/signup/clerk-tap.ts`): a Google button gives `method_chosen` google and `google_redirect` and arms the Google watch of section 3; the submit while the first screen is on gives `method_chosen` email. "The first screen is on" means the password field is on the page, not "there is no sign-up yet": the staging walk showed that a sign-up left by an earlier attempt in the same browser keeps a status while the form shows its first screen again.

```tsx title="components/auth/classic/classic-signup-observer.tsx · L124–L138"
    const onClick = (event: MouseEvent) => {
      // Read only: no preventDefault, no stopPropagation, Clerk's handler runs as before.
      const tap = classifyClerkTap(event.target);
      if (tap === 'google') {
        if (disarmGoogle.current) return;
        sendSignupEvent({ page, event: 'method_chosen', method: 'google', lead });
        sendSignupEvent({ page, event: 'google_redirect', lead });
        disarmGoogle.current = watchGoogleTap({ page, lead, captchaVisible });
      } else if (tap === 'email-submit' && firstScreenOn()) {
        // The screen, not the sign-up's status: a sign-up left by an earlier attempt in this
        // browser keeps a status while the form shows its first screen again.
        sendSignupEvent({ page, event: 'method_chosen', method: 'email', lead });
      }
    };
    const options = { capture: true, passive: true } as const;
```

The steps come from the shared sign-up object, read with the same function the new page uses to decide its own screens, `nextSignUpStep`, so `verify-phone` means the same on both pages, with one exception learned on the walk: while a Google tap is pending the provider creates the sign-up before leaving, which moves the object without showing any screen, so no step is reported then. One trap was found while building this: the hook that hands out that object, `useSignUp()`, only re-renders when the provider replaces its whole client object, and the provider updates it in place. The companion therefore also subscribes to the provider's own listener, which fires on every response of its API, and re-reads the sign-up each time.

```tsx title="components/auth/classic/classic-signup-observer.tsx · L60–L71"
  const clerk = useClerk();
  const { isLoaded, signUp: contextSignUp } = useSignUp();
  // clerk-react hands the sign-up out through a context that changes only when the client object
  // itself is replaced (`useMemo(() => ({ value: state.client }), [state.client])`), and clerk-js
  // updates that object in place: a change of the sign-up alone may never re-render this component.
  // Clerk's listener fires on every response of its API, so each one re-reads the sign-up here.
  const [, bump] = useReducer((n: number) => n + 1, 0);
  useEffect(() => {
    if (!isLoaded) return;
    return clerk.addListener(() => bump());
  }, [clerk, isLoaded]);
  const signUp = clerk.client?.signUp ?? contextSignUp;
```

Errors are read from the page, not from the sign-up object. The walk showed that a wrong SMS code never lands on the object's verification error: the provider's call fails and the object stays as it was. So the companion watches the page for the provider's error elements and reports one `error` per appearance, with the screen that was running and the code `unknown`. The one error the object does carry is a failed Google step, reported with the provider's code; a grace of three seconds keeps the page reader from sending that one twice.

```tsx title="components/auth/classic/classic-signup-observer.tsx · L188–L207"
    const observer = new MutationObserver(() => {
      const shown = document.querySelector(ERROR_SELECTOR) != null;
      if (shown === errorOnScreen.current) return;
      errorOnScreen.current = shown;
      if (!shown) return;
      // The sign-up object already reported this one, with its code.
      if (Date.now() - resourceErrorAt.current < RESOURCE_ERROR_GRACE_MS) return;
      const google = disarmGoogle.current != null;
      if (google) disarm();
      const kind = stepKindRef.current;
      const step = google
        ? 'google'
        : firstScreenOn()
          ? 'create'
          : kind === 'verify-phone' || kind === 'verify-email'
            ? kind
            : kind === 'missing-fields'
              ? 'update'
              : 'create';
      sendSignupEvent({ page, event: 'error', step, error_code: 'unknown', lead });
    });
```

:::info[Why this way]

Reading the tap from the sign-up object instead of the DOM would have been cleaner, but the object only changes after the bot check and the create call: the stall the ticket is about would be invisible. Clerk's element classes are a styling contract rather than an API, so a unit test builds those classes and fails if an upgrade renames them, instead of the classic page's funnel silently losing its taps.

:::

:::warning[Gotcha]

What the classic page cannot report, written in the feature doc as its limits. It never sends `step_shown` `details`, because its first screen holds email, phone and password together. Its errors carry the code `unknown`, except a failed Google step: the errors query compares the two pages on counts, not on codes. Its `google_result` can be `continue`, `complete`, `transfer`, `failed` or `timeout` but never `second-factor` or `thrown`, which happen inside the provider's own callback. And the server never sees its screens: the provider moves between them with `history.pushState` (`@clerk/nextjs`, `useAwaitablePush`), so only the return from Google renders on the server; for the phone and email code screens the companion's `step_shown` is the only record.

:::

## 3. The Google tap's two silent exits, one ruler for both pages

A tap on Google can end in two ways nobody reports: the page really leaves for Google, or it hangs on the bot check and the person sits in front of a spinner. The new page already measured both with a 10-second clock and an unload listener, but that code lived inside its own hook with the page name hard-coded. A second copy for the classic page would drift the first time one of them was touched.

In the code, the block moved to `watchGoogleTap` in `features/tracking/signup/google-tap.ts`, exported from the tracking feature's client-safe barrel. The new page's hook calls it; the companion arms it from the Google tap and disarms it when the sign-up reports an error on the Google step.

```ts title="features/tracking/signup/google-tap.ts · L36–L51"
  const timer = window.setTimeout(() => {
    sendSignupEvent({
      page,
      event: 'error',
      step: 'google',
      error_code: captchaVisible() ? 'stalled_captcha' : 'stalled',
      lead,
    });
    onStalled?.();
  }, GOOGLE_STALL_MS);
  const onPageHide = () => {
    window.removeEventListener('pagehide', onPageHide);
    window.clearTimeout(timer);
    sendSignupEvent({ page, event: 'google_left', lead });
  };
  window.addEventListener('pagehide', onPageHide);
```

:::info[Why this way]

One clock and one rule mean the Google trips query reads both pages without a caveat. The alternative, twenty duplicated lines with a different page name, is two rulers the moment someone changes a threshold.

:::

## 4. Seen or unseen: the browser's visibility and the request's purpose

A page can run its JavaScript without anyone seeing it. An app or a browser fetches the landing ahead of the tap, or the person opens it in a background tab. Those loads sent "the page loaded" like any other and counted as visits. On the new page, 94 % of the Instagram visitors who loaded the page never chose a method, and nothing said how many of them had ever seen it. The server had the same blind spot: the application's router fetches a page ahead of a tap whenever a link to it is on screen, and the server recorded that fetch as a page view.

In the code, both pages read the document's visibility when they report `page_ready` (`readVisibility`, `features/tracking/signup/visibility.ts`), and a page that loaded hidden reports `page_visible` once, the first time it is shown. On the server, both pages pass the request's declared purpose to the writer (`requestPurpose`, `features/tracking/signup/request-purpose.ts`): `rsc-prefetch` for the router's fetch, otherwise the browser's own purpose header, otherwise null for a person's request. The row is still written; the queries exclude it.

```ts title="features/tracking/signup/visibility.ts · L14–L20"
export function readVisibility(): SignupVisibility {
  if (typeof document === 'undefined') return 'visible';
  const doc = document as PrerenderingDocument;
  // `visibilityState: 'prerender'` is the older spelling of `document.prerendering`.
  if (doc.prerendering || (doc.visibilityState as string) === 'prerender') return 'prerender';
  return doc.visibilityState === 'hidden' ? 'hidden' : 'visible';
}
```

```ts title="features/tracking/signup/request-purpose.ts · L19–L26"
export function requestPurpose(headers: { get(name: string): string | null }): string | null {
  if (headers.get('next-router-prefetch') != null) return 'rsc-prefetch';
  for (const name of PURPOSE_HEADERS) {
    const value = headers.get(name)?.trim();
    if (value) return value.toLowerCase().slice(0, MAX_PURPOSE);
  }
  return null;
}
```

:::info[Why this way]

Delaying "the page loaded" until the page is visible would have changed the meaning of a column every query and the CRM already read, and lost the count of hidden loads. Skipping the server row on a prefetch would have hidden how many prefetches there are. Adding a field to each, and keeping every row, keeps the old numbers identical and makes the share of unseen loads a number of its own.

:::

## 5. The view, the migration and the two queries that compare the pages

The visits view gained three columns, appended last so the dependent funnel view keeps working: the first load's visibility, the first moment the page was on screen, and whether any of the visitor's renders was a prefetch. A row written before the migration, or by production code until this change ships there, has neither visibility nor purpose, and reads as seen and not prefetched: every number computed before keeps its value.

In the code, migration `docs/migrations/044_signup_event_visibility.sql` widens the event list with `page_visible`, adds `visibility` and `purpose` to `signup_event`, and replaces `signup_visit`. It ran on the shared database on 2026-12-01, before the first staging deploy of the branch.

```sql title="docs/migrations/044_signup_event_visibility.sql · L91–L97"
         (array_agg(e.visibility ORDER BY e.created_at, e.id)
            FILTER (WHERE e.event = 'page_ready'))[1]                 AS visibility,
         MIN(e.created_at) FILTER (WHERE
             (e.event = 'page_ready' AND COALESCE(e.visibility, 'visible') = 'visible')
             OR e.event = 'page_visible')                             AS visible_at,
         COALESCE(bool_or(e.event = 'page_served' AND e.purpose IS NOT NULL), false)
                                                                      AS prefetched
```

One part of this stayed unproven on the walk: no server render with purpose `rsc-prefetch` appeared when `/sign-in` was open on a desktop. Either the page was not left on screen long enough, or Next's default prefetch of a dynamic route without a loading boundary never runs the page segment, in which case that value never fires and the desktop loads that never ran their JavaScript have another cause (an ad blocker on the beacon endpoint is the next suspect). The browser's own purpose headers are stored either way.

The feature doc's funnel query (query 1) gained a `seen` column, and the doc says how to read the two pages side by side: filter the ad and keep only the visitors whose load was seen, so each row of `/sign-up` has its counterpart of `/registro` with the same device kind, and the steps in between read the same way on both (queries 2, 3, 4 and 6). A new query 10 gives, per page and device kind, how many loads were never seen against how many were, so the Instagram question can finally be answered.

```sql title="features/tracking/signup/README.md · L111–L117"
SELECT (COALESCE(v.served_at, v.ready_at) AT TIME ZONE 'America/Argentina/Buenos_Aires')::date AS day,
       v.page,
       COALESCE('in-app ' || v.in_app, v.device_type) AS device_kind,
       count(v.served_at)  AS served,
       count(v.ready_at)   AS ready,
       count(v.visible_at) AS seen,
       count(v.created_at) AS created
```

:::info[Why this way]

Three appended columns and one `WHERE` instead of a second "seen" view: two views over one table are two places to keep in step. The funnel view that joins visits to accounts and organizations (`onboarding_funnel`) depends on `signup_visit` and is untouched: the rest of the onboarding tracking, from the account to the first data, reads exactly as before, and now with a `page` that can be compared on people.

:::

## Follow a request

1. **Person** · taps the ad inside Instagram; the in-app browser opens `/registro?ad_id=…`.
2. **Middleware** · sets the visitor cookie and the ad attribution cookie, as before.
3. **Server page** · renders `/registro` and writes `page_served` with the device, the attribution and `purpose` null; the `<SignUp>` props are the same as before.
4. **Companion** · mounts and sends `page_ready` with `visibility: 'visible'`. Had the view been hidden, it would wait and send `page_visible` on the first show.
5. **Person** · taps "Continuar con Google" inside the form. The capture-phase listener sends `method_chosen` and `google_redirect` and arms the 10-second watch; the provider's own handler runs unchanged.
6. **Browser** · unloads for Google and `pagehide` sends `google_left`. Or, ten seconds later with no unload, an `error` `stalled` or `stalled_captcha`.
7. **Provider** · brings the person back to `/registro/sso-callback`; the companion sends `google_return`, reads the sign-up until it settles and sends `google_result` (`continue` when the phone is missing), then `step_shown` `missing-fields`.
8. **Person** · types the SMS code; a wrong one makes the form show its error element and the companion sends `error` `verify-phone` with code `unknown` (the sign-up object never learns of it).
9. **Server** · the first authenticated screen writes `account_created` with `page: 'registro'`, as before, and the organization's record follows: the onboarding tracking after the account is shared by both pages.

## Where to look

| Role | File |
| --- | --- |
| The companion (taps, steps, errors, the return) | `components/auth/classic/classic-signup-observer.tsx` (+ test) |
| The classic page: the form, untouched, and the companion | `app/registro/[[...registro]]/page.tsx` |
| Tap classifier and its guard test | `features/tracking/signup/clerk-tap.ts`, `clerk-tap.test.tsx` |
| Step derivation shared by both pages | `components/auth/flows/sign-up-steps.ts` |
| The Google tap's clock and unload rule | `features/tracking/signup/google-tap.ts`, used by `components/auth/flows/use-sign-up-flow.ts` |
| Visibility and `page_visible` | `features/tracking/signup/visibility.ts`, `components/auth/sign-up-client.tsx` |
| The request's purpose | `features/tracking/signup/request-purpose.ts`, `app/(brand)/sign-up/[[...sign-up]]/page.tsx` |
| Event vocabulary, endpoint, writer | `features/tracking/signup/signup-event.schema.ts`, `features/tracking/api/signup-event.ts`, `features/tracking/signup/record-signup-event.ts` |
| Migration and schema mirror | `docs/migrations/044_signup_event_visibility.sql`, `docs/db_schemas/postgres/signup_event.sql` |
| The ten queries and the two pages' limits | `features/tracking/signup/README.md` |
| Vocabulary (seen load, prefetch, observer) | `features/tracking/GLOSSARY.md` |
| The onboarding tracking after the account | [Onboarding tracking](./onboarding-tracking.md) |
| The address on every row and the browser-switch queries | [Sign-up: the address](./signup-address.md) |

## Terms

- **Observer** (the companion): the component next to Clerk's prebuilt form that reports the classic page's events without touching the form.
- **Seen load**: a `page_ready` reported `visible`, or with no visibility recorded, or followed by a `page_visible`; the view's `visible_at`.
- **Prefetch**: a server render with a declared purpose (`rsc-prefetch`, or a browser's purpose header); recorded, never counted as a visit.
- **Control arm**: the classic page `/registro`, kept exactly as it was so the ad's split measures the new page against it.
- **Page kind**: which sign-up page a visit is on, `sign-up` or `registro`; the `page` column on every row and in `onboarding_funnel`.
