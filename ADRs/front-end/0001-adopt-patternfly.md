# 0001 — Adopt PatternFly as the UI component library

**Status:** Accepted
**Date:** 2026-12-14

## Context

My side projects (dashboards, small internal-style tools, data views) keep rebuilding the same pieces: page shell, navigation, tables, toolbars, empty states and forms. Each project ended up with its own look and its own half-finished components, and accessibility was handled inconsistently.

Options considered:

- **Hand-rolled components + CSS** — full control, but slow and every project drifts.
- **Material UI** — mature, but its visual language is consumer-app oriented.
- **PatternFly (React)** — open source design system built for enterprise and data-heavy UIs; ships layouts, tables, toolbars and empty states out of the box, with accessibility baked into the components.

## Decision

Use **PatternFly React** (`@patternfly/react-core`, `@patternfly/react-table`, `@patternfly/react-icons`) as the default component library for new front-end work.

- Start new apps from the [interface sample](patternfly-interface-sample.md).
- Prefer PatternFly components and layout primitives over custom CSS.
- Custom styling goes through PatternFly design tokens (CSS variables), not hard-coded colors or spacing.

## Consequences

- **Good:** consistent layout across projects, less UI code to maintain, accessible defaults, built-in dark theme support.
- **Bad:** larger bundle than a minimal library; major-version upgrades need a migration pass (codemods help).
- **Follow-up:** every component gets a rendering test ([rendering-test.md](rendering-test.md)) and every screen goes through the [accessibility checklist](accessibility-checklist.md).
