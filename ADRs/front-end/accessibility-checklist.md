# Accessibility checklist

PatternFly components are accessible by default, but the way they're put together can still break that. Run through this for every new screen before merging.

## Structure

- [ ] Exactly one `h1` per page; heading levels don't skip (h1 → h2 → h3).
- [ ] Every table has an `aria-label` (or a caption) that says what it lists.
- [ ] Landmarks are in place: the PatternFly `Page` provides `main`, masthead and nav.

## Keyboard

- [ ] Every action can be reached and triggered with Tab, Enter and Space.
- [ ] Focus is visible on every interactive element (don't override the focus ring).
- [ ] Modals trap focus while open and return it to the trigger when closed.

## Labels and text

- [ ] Every input has a visible label or an `aria-label` (search fields included).
- [ ] Icon-only buttons have an `aria-label`.
- [ ] Empty states and errors say what happened and what to do next.

## Color and theme

- [ ] Status isn't shown by color alone; pair it with text or an icon.
- [ ] Custom colors come from PatternFly tokens, so contrast holds in both light and dark themes.

## Automated checks

- [ ] Rendering tests query by role and label (see [rendering-test.md](rendering-test.md)); if a test can't find an element by role, a screen reader probably can't either.
- [ ] Run an axe check (`jest-axe` or the axe browser extension) on the page and fix anything it reports.
