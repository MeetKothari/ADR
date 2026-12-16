# 0003 — Run component tests with Vitest

**Status:** Accepted
**Date:** 2026-12-15

## Context

[rendering-test.md](rendering-test.md) requires a rendering test for every component, using React Testing Library. It named Jest as the runner (with Vitest as an alternative) and included a Jest config. Setting up [patternfly-playground](https://github.com/MeetKothari/patternfly-playground) forced the choice.

The project builds with Vite 8 on TypeScript 7. Its npm package has no JavaScript compiler API ([0002](0002-lint-with-oxlint-and-prettier.md)).

Options considered:

- **Jest + ts-jest**: the most widely used runner. ts-jest compiles through the TypeScript JS API, which TypeScript 7 doesn't ship. Jest also has to be told to transform PatternFly's ES modules (`transformIgnorePatterns`) and needs a CSS mock. That means a second transform pipeline next to Vite's.
- **Jest + babel-jest or @swc/jest**: avoids the TypeScript API, but it is still a separate pipeline with its own ESM and CSS setup.
- **Vitest**: runs tests through the app's own Vite config, so TypeScript, JSX, ESM and CSS imports work as they do in the app. Its API matches Jest's (`describe`, `it`, `expect`, `vi.fn`), and jest-dom has a Vitest entry point.

## Decision

Use **Vitest** with **jsdom**, **React Testing Library**, **user-event** and **jest-dom**.

- Config lives in [`vite.config.ts`](https://github.com/MeetKothari/patternfly-playground/blob/main/vite.config.ts) under `test`: jsdom, CSS off, mocks restored between tests.
- [`src/test/setup.ts`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/test/setup.ts) registers the jest-dom matchers and runs `cleanup()` after each test.
- No globals: test files import `describe` / `it` / `expect` / `vi` from `vitest`, so they type-check like any other file.
- Scripts: `npm test` (run once) and `npm run test:watch`. Tests run in `npm run check` and in CI ([0004](0004-ci-with-github-actions.md)).

[rendering-test.md](rendering-test.md) is updated to use Vitest.

## Consequences

- **Good:** one transform pipeline for app and tests; no ESM/CSS workarounds for PatternFly; fast watch mode; Jest-style API, so existing knowledge and docs carry over.
- **Bad:** Jest-specific tooling and examples need small edits (`jest.fn` → `vi.fn`). Vitest majors move faster than Jest's.
- **Follow-up:** add coverage (`@vitest/coverage-v8`) once more components have tests.
