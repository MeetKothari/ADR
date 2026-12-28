# 0007 — Config-driven forms without a form library

**Status:** Accepted
**Date:** 2026-12-27

## Context

[patternfly-playground](https://github.com/MeetKothari/patternfly-playground) had one hand-written form, `SimpleForm`: three PatternFly `FormGroup`s with their own `useState`, touched flags and error checks. A second form would have copied all of that. The roadmap asked for a form that is described by a list of fields instead, so new forms are mostly data. PatternFly 6 ([0001](0001-adopt-patternfly.md)) supplies the inputs, `FormGroup` labels and `HelperText` for errors, but no form state or validation.

Options considered:

- **Keep hand-writing each form**: no abstraction to learn, but the touched/error/submit logic is repeated per form and drifts.
- **React Hook Form**: small, fast (uncontrolled inputs), good TypeScript support. But PatternFly inputs call `onChange(event, value)`, so each one needs a `Controller` wrapper, which gives back most of the speed and adds boilerplate; and it is a dependency for forms that are a handful of fields.
- **Formik**: familiar, but larger, slower to update and less actively maintained; the same `onChange` adapter problem.
- **A schema library (Zod, Yup) for validation**: strong typing and reusable schemas, but pulls in a dependency to check "required" and "is an email"; worth it only once rules get complex or are shared with an API.
- **A small `FieldForm` component with plain `useState`, driven by a field config**: no new dependency, fits PatternFly's `onChange` signature directly, and each field's rules live next to its label.

## Decision

Use a **config-driven `FieldForm` with no form library**: [`src/components/FieldForm.tsx`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/FieldForm.tsx).

- A form is a list of `FieldConfig`s: `name`, `label`, `type` (`text`, `email`, `textarea`, `select`), `isRequired`, `options`, `defaultValue`, `placeholder`, `helperText` and an optional `validate(value, values)` that returns an error message.
- Values are a `Record<name, string>` held in `useState`; the field names are a string-literal type, so `onSubmit` gets a typed object.
- Required and email checks are built in; `validate` handles anything else and can read other fields. Errors show in PatternFly `HelperText` once a field is blurred, and for every field on submit.
- [`SimpleForm`](https://github.com/MeetKothari/patternfly-playground/blob/main/src/components/SimpleForm.tsx) is now a fixed field list on top of `FieldForm`; its tests passed unchanged.

## Consequences

- **Good:** zero new dependencies; a new form is a typed array plus an `onSubmit`; every form gets the same labels, error display and accessibility (`aria-invalid` via `validated`, labels via `fieldId`); tests use plain React Testing Library ([0003](0003-test-with-vitest.md)).
- **Bad:** every value is a string, so numbers and booleans need converting by the caller until those field types are added; every keystroke re-renders the whole form, which is fine for short forms but not for very large ones; no async validation, field arrays or conditional fields yet.
- **Follow-up:** add checkbox and number field types next (on the playground roadmap). Revisit React Hook Form if forms grow past a few dozen fields or need field arrays, and a schema library like Zod if validation rules need to be shared with an API.
