# 0006 — Toast notifications held in React context

**Status:** Accepted
**Date:** 2026-12-17

## Context

[patternfly-playground](https://github.com/MeetKothari/patternfly-playground) needs a way for any component to show a short "saved" or "failed" message without each page managing its own inline `Alert`. PatternFly 6 ([0001](0001-adopt-patternfly.md)) supplies the visuals: an `AlertGroup` with `isToast` pins alerts to the top-right corner, `isLiveRegion` makes screen readers announce them, and `Alert` has a `timeout` that pauses while the pointer or focus is on it. What PatternFly does not supply is the state: the list of open toasts and a way to add to it from anywhere.

Options considered:

- **Local state on each page** (what the demo did): a `notice` string and an inline `Alert`. Simple, but every page repeats it, only one message shows at a time, and it isn't a toast.
- **A toast library (react-hot-toast, react-toastify, notistack)**: ready-made queueing and timers, but brings its own markup and styles that would fight PatternFly's, or needs a custom renderer that ends up reimplementing `AlertGroup`.
- **A global store (Zustand, Redux)**: works from outside React too, but adds a dependency and a pattern the project doesn't otherwise use for one small list.
- **A module-level event emitter**: callable from anywhere, but state lives outside React, so tests have to reset a singleton between runs.
- **React context with a `ToastProvider` and a `useToast()` hook**: no new dependency, state is owned by React, each test gets a fresh provider, and rendering stays pure PatternFly.

## Decision

Use **React context**: [`src/components/ToastProvider.tsx`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/ToastProvider.tsx).

- `ToastProvider` holds the toast list in `useState` and renders it in a PatternFly `AlertGroup isToast isLiveRegion`.
- `useToast()` returns `addToast`, `removeToast` and `clearToasts`; the object is memoized so calling components don't re-render when toasts change. It throws if there is no provider, so a missing wrapper fails loudly.
- Auto-close uses PatternFly's own `Alert` `timeout` (default 8 s, `false` for sticky toasts). Only the newest `maxVisible` (default 4) are shown; an overflow link dismisses the rest.
- Visuals and colors come entirely from PatternFly variants; no custom CSS.

## Consequences

- **Good:** zero new dependencies; toasts look and behave like the rest of PatternFly, including dark theme ([0005](0005-dark-theme-via-patternfly-class.md)) and accessibility; tests render a provider and need no global reset ([0003](0003-test-with-vitest.md)).
- **Bad:** toasts can only be raised from inside the React tree. Code outside it (a plain `fetch` wrapper, a service worker) has to pass results back to a component first. Every app needs the provider near its root.
- **Follow-up:** if non-React code needs to raise toasts, add a small `toast()` function that the provider registers itself with on mount, rather than switching to a store. Revisit a library only if we need features like grouping or undo actions that `AlertGroup` can't do.
