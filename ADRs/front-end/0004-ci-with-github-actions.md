# 0004 — Run checks in CI with GitHub Actions

**Status:** Accepted
**Date:** 2026-12-15

## Context

[patternfly-playground](https://github.com/MeetKothari/patternfly-playground) has a typecheck, linting, a format check, tests and a build ([0002](0002-lint-with-oxlint-and-prettier.md)). A pre-commit hook catches most problems locally, but it can be skipped, and it only sees staged files. Something has to run every check on every change, on a clean machine.

Options considered:

- **Local hooks only**: no setup, but easy to skip and not visible to anyone reading the repo.
- **A hosted CI service (CircleCI, Buildkite, etc.)**: capable, but another account and config format for a small personal repo.
- **GitHub Actions**: built into the host, free for public repos, with first-party `setup-node` npm caching and a status badge.

## Decision

Use **GitHub Actions**, with one workflow: [`.github/workflows/ci.yml`](https://github.com/MeetKothari/patternfly-playground/blob/main/.github/workflows/ci.yml).

- Runs on pushes to `main` and on pull requests.
- Node version comes from `.nvmrc` (the same file local tools use), with `npm ci` and the npm cache.
- Typecheck, lint, format check, tests and build are separate steps, so a failure names the check that broke.
- Read-only `contents` permission; runs for the same branch cancel the previous one; a 10-minute timeout.
- Git hooks are skipped in CI (`SKIP_SIMPLE_GIT_HOOKS=1`); they're only for local commits.
- A CI badge in the README shows the state of `main`.

## Consequences

- **Good:** every push is checked the same way; a broken `main` is visible right away; nothing to host or pay for.
- **Bad:** tied to GitHub; changing workflow files needs a token with the `workflow` scope.
- **Follow-up:** protect `main` with a required status check once work moves to pull requests. Add a dependency update bot (Dependabot or Renovate) so pinned tools such as Prettier get bumped on purpose.
