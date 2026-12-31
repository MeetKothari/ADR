# Front-end ADRs

Architecture decision records and reference material for the front end of my personal projects.

| File | What it is |
| --- | --- |
| [0001-adopt-patternfly.md](0001-adopt-patternfly.md) | Decision: use PatternFly as the UI component library |
| [0002-lint-with-oxlint-and-prettier.md](0002-lint-with-oxlint-and-prettier.md) | Decision: lint with oxlint and format with Prettier |
| [0003-test-with-vitest.md](0003-test-with-vitest.md) | Decision: run component tests with Vitest |
| [0004-ci-with-github-actions.md](0004-ci-with-github-actions.md) | Decision: run checks in CI with GitHub Actions |
| [0005-dark-theme-via-patternfly-class.md](0005-dark-theme-via-patternfly-class.md) | Decision: switch to dark theme with PatternFly's theme class |
| [0006-toast-state-in-react-context.md](0006-toast-state-in-react-context.md) | Decision: hold toast notifications in React context with a `useToast()` hook |
| [0007-config-driven-forms-without-a-form-library.md](0007-config-driven-forms-without-a-form-library.md) | Decision: build forms from a field config with plain React state, no form library |
| [0008-hash-routing-without-a-router-library.md](0008-hash-routing-without-a-router-library.md) | Decision: route the demo app through the URL hash with a small hook, no router library |
| [patternfly-interface-sample.md](patternfly-interface-sample.md) | A reusable PatternFly page layout to copy into new projects |
| [rendering-test.md](rendering-test.md) | How components get rendering tests (Vitest + React Testing Library) |
| [accessibility-checklist.md](accessibility-checklist.md) | Checks every new screen goes through before merge |

## ADR format

Each ADR uses the same sections: **Status**, **Context**, **Decision**, **Consequences**.
Number new ADRs in order (`0002-…`, `0003-…`) and never renumber old ones; if a decision changes, write a new ADR that supersedes it.
