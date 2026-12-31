# 0008 — Hash routing without a router library

**Status:** Accepted
**Date:** 2026-12-30

## Context

The [patternfly-playground](https://github.com/MeetKothari/patternfly-playground) demo app showed one page per component, but the current page was plain `useState`: a reload always went back to the dashboard, a page couldn't be linked to, and Back left the app. `TabsPage` already kept its selected tab in the URL hash (`#runs`), so the app also needed a way for a route and a tab to share the hash. The app is a static Vite build with about a dozen flat pages and no nested layouts or data loading.

Options considered:

- **React Router (data or declarative mode)**: the standard choice, with nested routes, loaders and links. But it is a sizeable dependency for a flat list of pages, `BrowserRouter` needs server rewrite rules on static hosting, and `HashRouter` would still mean adopting its whole API for one `switch`.
- **TanStack Router**: fully typed routes and search params, but heavier still and built around file or code route trees this app doesn't need.
- **wouter**: tiny (a couple of kB) with a hash location hook, a reasonable middle ground; still a dependency, and the app would only use its `useLocation`.
- **History API paths (`/table`) with a hand-written hook**: clean URLs, but a reload on a static host returns 404 without rewrite rules, and dev and preview servers need a fallback.
- **A small hand-written hash router**: the page lives in `#/<page>`, read on load and kept in step through `hashchange` and `popstate`. No dependency, works on any static host, and follows the same pattern as `useHashTab`.

## Decision

Use a **hand-written hash router** in [`src/routing.ts`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/routing.ts):

- `useHashRoute(pages, fallback?)` returns the active page and `navigate(page)`. It starts from the hash, listens to `hashchange` and `popstate`, and writes new pages with `history.pushState`, so Back and Forward step through pages. Unknown pages fall back to the first one.
- Routes look like `#/<page>/<rest>`; `parseRoute` splits them and `routeHref` builds them. Navigating to the page already open leaves any sub-path alone.
- [`AppShell`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/AppShell.tsx) takes an optional `hrefFor` so nav items are real links (open in a new tab works).
- [`TabsPage`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/TabsPage.tsx) takes a `hashPrefix`, so on the demo's Tabs page the hash is `#/tabs/runs`: the route owns the first segment and the tab the rest.

## Consequences

- **Good:** zero new dependencies (about 50 lines plus tests); every demo page is linkable and survives a reload; static hosting needs no rewrite rules; the router is plain React state, so tests just set `window.location.hash` and render ([0003](0003-test-with-vitest.md)).
- **Bad:** URLs carry a `#`; no nested routes, route params, typed links, lazy loading or scroll restoration; components that own part of the hash must be told their prefix by hand.
- **Follow-up:** move to React Router (likely its `createHashRouter` first, to keep URLs stable) or wouter if the app gains nested layouts, route params such as `#/pipelines/:id`, or per-route data loading.
