# 0002 — Lint with oxlint and format with Prettier

**Status:** Accepted
**Date:** 2026-12-15 (rules tightened the same day)

## Context

The [patternfly-playground](https://github.com/MeetKothari/patternfly-playground) starter needed a linter and a formatter before tests and CI are added, so that every later change is checked the same way.

The project uses **TypeScript 7** (the native compiler). Its npm package ships only the `tsc` binary and has no JavaScript compiler API. typescript-eslint, the parser ESLint needs for TypeScript, is built on that API and supports TypeScript `>=4.8.4 <6.1.0` only.

Options considered:

- **ESLint + typescript-eslint + Prettier**: the usual setup with the largest rule ecosystem. It would need a second TypeScript 5.x install next to 7 just for linting, with a peer-dependency override, and two compilers that can disagree.
- **Biome** (lint + format in one tool): fast, no TypeScript API dependency, but it replaces Prettier's formatting and has a smaller React/a11y rule set.
- **oxlint + Prettier**: oxlint is a Rust linter with its own parser, so it works with any TypeScript version. It ports ESLint's core, TypeScript, React hooks, jsx-a11y and import rules, and it is much faster than ESLint. Prettier stays the formatter.

## Decision

Use **oxlint** for linting and **Prettier** for formatting, set up to be strict: anything flagged fails the build, with no warning tier that gets ignored.

**Lint** ([`.oxlintrc.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/.oxlintrc.json)):

- `correctness`, `suspicious` and `perf` categories are errors, and `npm run lint` uses `--max-warnings=0`.
- JS: `eqeqeq`, `curly: all`, `prefer-const`, `prefer-template`, `no-else-return`, `no-nested-ternary`, `no-param-reassign`, `object-shorthand`, `no-console` (warn/error allowed), unused vars (a `_` prefix opts out).
- TypeScript: inline `type` imports, interfaces for object types, no `any`, no non-null assertions, no `@ts-` comment escapes.
- React: hooks rules and exhaustive deps as errors, keys (no array-index keys), self-closing tags, no useless fragments or braces, no `dangerouslySetInnerHTML`. jsx-a11y rules on.
- Imports: no duplicates, no cycles, imports first. PatternFly's recommended patterns are allowed: deep default icon imports and side-effect CSS imports.
- Test files also get oxlint's Vitest rules: no `.only` / `.skip`, every test asserts, typed mocks.

**Types** ([`tsconfig.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/tsconfig.json)): because oxlint has no type-aware rules, the compiler does that part: `strict` plus `noUncheckedIndexedAccess`, `noImplicitReturns`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noUnusedLocals`, `noUnusedParameters` and `verbatimModuleSyntax`.

**Format** ([`.prettierrc.json`](https://github.com/MeetKothari/patternfly-playground/blob/main/.prettierrc.json)): every option written out (single quotes, semicolons, trailing commas, 120 columns, LF line endings) so a Prettier default change can't silently reformat the repo. Prettier is pinned to an exact version. `.editorconfig` and `.gitattributes` match it.

**Enforcement:** `npm run check` runs typecheck, lint, format check and tests. A pre-commit hook (simple-git-hooks + lint-staged) runs oxlint and Prettier on staged files, and CI runs every check on each push ([0004](0004-ci-with-github-actions.md)).

## Consequences

- **Good:** works with TypeScript 7 without a second compiler; lint runs in milliseconds; one small config file.
- **Bad:** no type-aware lint rules (for example `no-floating-promises`); the stricter compiler options cover part of that gap. Fewer third-party plugins than ESLint, and some rules behave slightly differently from their ESLint originals. Strict rules mean the occasional justified `oxlint-disable-next-line` with a comment saying why.
- **Follow-up:** reconsider ESLint once typescript-eslint supports TypeScript 7, if type-aware rules turn out to be needed.
