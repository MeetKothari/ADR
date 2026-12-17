# 0005 — Dark theme via PatternFly's theme class

**Status:** Accepted
**Date:** 2026-12-16

## Context

[patternfly-playground](https://github.com/MeetKothari/patternfly-playground) needs a light/dark switch. PatternFly 6 ([0001](0001-adopt-patternfly.md)) already ships dark values for every design token; they apply when `<html>` has the `pf-v6-theme-dark` class. The questions were how to turn it on, where to keep the state, and what the default should be.

Options considered:

- **Follow the OS only (CSS `prefers-color-scheme`)**: no JavaScript, but users can't override it, and PatternFly's dark tokens are keyed to the class, not the media query.
- **Custom CSS variables / our own dark palette**: full control, but duplicates PatternFly's tokens and drifts from them on every upgrade.
- **A React context `ThemeProvider` wrapping the app**: lets any component read the theme, but nothing in the app needs that yet.
- **Toggle PatternFly's `pf-v6-theme-dark` class from a small hook**: uses PatternFly's own dark theme, no provider, one place that touches the DOM.

## Decision

Toggle **`pf-v6-theme-dark` on `<html>`** from a `useTheme()` hook, with a `ThemeToggle` switch in the masthead: [`src/components/ThemeToggle.tsx`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/ThemeToggle.tsx).

- The user's choice is saved in `localStorage` (`pf-playground-theme`); storage errors are ignored.
- With nothing saved, the first render follows the OS `prefers-color-scheme`.
- No custom colors anywhere; components keep using PatternFly tokens only.

## Consequences

- **Good:** every PatternFly component and token goes dark with no extra CSS; upgrades bring dark-theme fixes for free; the choice survives reloads.
- **Bad:** the class is added after React mounts, so a saved dark choice can flash light on first paint. Two `useTheme()` callers would each hold their own state, since there's no shared context.
- **Follow-up:** if the flash is noticeable, set the class from a tiny inline script in `index.html` before the bundle loads. Move the hook into a context provider if more than one component needs to read or change the theme.
