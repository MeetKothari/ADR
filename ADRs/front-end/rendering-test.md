# Rendering tests

Every front-end component gets at least one rendering test: it mounts, shows the right content for its props, and reacts to the main user interaction.

## Tooling

- **Vitest** as the runner, with a `jsdom` environment (see [0003](0003-test-with-vitest.md) for why not Jest)
- **React Testing Library** for rendering and queries
- **@testing-library/user-event** for interactions
- **@testing-library/jest-dom** for readable assertions (`toBeInTheDocument()` and friends; it works with Vitest despite the name)

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/user-event @testing-library/jest-dom
```

## Rules

1. Query the way a user finds things: `getByRole`, `getByLabelText`, `getByText`. Avoid test IDs and CSS class selectors, since PatternFly class names change between major versions.
2. Test behavior, not markup. No snapshot tests of whole pages; they break on every library upgrade and nobody reads the diff.
3. One test file per component, next to it: `ItemListPage.tsx` → `ItemListPage.test.tsx`.
4. A test should need no network. Pass data in through props.

## Example: the interface sample

Tests for [`ItemListPage`](patternfly-interface-sample.md):

```tsx
// ItemListPage.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { ItemListPage, type Item } from './ItemListPage';

const items: Item[] = [
  { id: '1', name: 'nightly-sync', owner: 'data-team', status: 'Active' },
  { id: '2', name: 'backfill-2026', owner: 'data-team', status: 'Paused' },
];

describe('ItemListPage', () => {
  it('renders the title and every item', () => {
    render(<ItemListPage title="Pipelines" items={items} />);

    expect(screen.getByRole('heading', { level: 1, name: 'Pipelines' })).toBeInTheDocument();
    expect(screen.getByRole('table', { name: 'Pipelines table' })).toBeInTheDocument();
    expect(screen.getByText('nightly-sync')).toBeInTheDocument();
    expect(screen.getByText('backfill-2026')).toBeInTheDocument();
  });

  it('filters rows by search text', async () => {
    const user = userEvent.setup();
    render(<ItemListPage title="Pipelines" items={items} />);

    await user.type(screen.getByRole('textbox', { name: 'Search by name' }), 'nightly');

    expect(screen.getByText('nightly-sync')).toBeInTheDocument();
    expect(screen.queryByText('backfill-2026')).not.toBeInTheDocument();
  });

  it('shows the empty state when nothing matches', async () => {
    const user = userEvent.setup();
    render(<ItemListPage title="Pipelines" items={items} />);

    await user.type(screen.getByRole('textbox', { name: 'Search by name' }), 'zzz');

    expect(screen.getByRole('heading', { name: 'No results found' })).toBeInTheDocument();
    expect(screen.queryByRole('table')).not.toBeInTheDocument();
  });

  it('only shows the create button when a handler is passed', async () => {
    const user = userEvent.setup();
    const onCreate = vi.fn<() => void>();
    const { rerender } = render(<ItemListPage title="Pipelines" items={items} />);

    expect(screen.queryByRole('button', { name: 'Create item' })).not.toBeInTheDocument();

    rerender(<ItemListPage title="Pipelines" items={items} onCreate={onCreate} />);
    await user.click(screen.getByRole('button', { name: 'Create item' }));

    expect(onCreate).toHaveBeenCalledTimes(1);
  });
});
```

## Vitest config

Tests run through the app's own Vite config, so PatternFly's ES modules and CSS imports need no special handling:

```ts
// vite.config.ts
/// <reference types="vitest/config" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.test.{ts,tsx}'],
    css: false,
    restoreMocks: true,
  },
});
```

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach } from 'vitest';

afterEach(() => {
  cleanup();
});
```

Working setup: [patternfly-playground](https://github.com/MeetKothari/patternfly-playground) (`npm test`).
