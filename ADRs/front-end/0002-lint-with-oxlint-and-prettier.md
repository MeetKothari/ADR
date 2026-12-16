# 0002 — Lint with oxlint and format with Prettier

**Status:** Accepted
**Date:** 2026-12-15

## Context

The [patternfly-playground](https://github.com/MeetKothari/patternfly-playground) starter needed a linter and a formatter before tests and CI are added, so that every later change is checked the same way.

The project uses **TypeScript 7** (the native compiler). Its npm package ships only the `tsc` binary and has no JavaScript compiler API. typescript-eslint, the parser ESLint needs for TypeScript, is built on that API and supports TypeScript `>=4.8.4 <6.1.0` only.

Options considered:

- **ESLint + typescript-eslint + Prettier**: the usual setup with the largest rule ecosystem. It would need a second TypeScript 5.x install next to 7 just for linting, with a peer-dependency override, and two compilers that can disagree.
- **Biome** (lint + format in one tool): fast, no TypeScript API dependency, but it replaces Prettier's formatting and has a smaller React/a11y rule set.
- **oxlint + Prettier**: oxlint is a Rust linter with its own parser, so it works with any TypeScript version. It ports ESLint's core, TypeScript, React hooks, jsx-a11y and import rules, and it is much faster than ESLint. Prettier stays the formatter.

## Decision

Use **oxlint** for linting and **Prettier** for formatting.

- Config: [`.oxlintrc.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/.oxlintrc.json) and [`.prettierrc.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/.prettierrc.json).
- `correctness` rules are errors and `suspicious` rules are warnings, and `npm run lint` uses `--max-warnings=0`. React hooks, jsx-a11y, import and TypeScript plugins are on.
- PatternFly's recommended patterns are allowed: deep default icon imports (`@patternfly/react-icons/dist/esm/icons/...`) and side-effect CSS imports.
- Prettier: single quotes, semicolons, trailing commas, 120-column lines.
- Scripts: `lint`, `format`, `format:check` (see [`package.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/package.json)).

## Consequences

- **Good:** works with TypeScript 7 without a second compiler; lint runs in milliseconds; one small config file.
- **Bad:** no type-aware rules (for example `no-floating-promises`) and fewer third-party plugins than ESLint. Some rules behave slightly differently from their ESLint originals.
- **Follow-up:** CI runs `lint` and `format:check` alongside test and build. Reconsider ESLint once typescript-eslint supports TypeScript 7, if type-aware rules turn out to be needed.
