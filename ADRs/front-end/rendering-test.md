# Rendering tests

Every front-end component gets at least one rendering test: it mounts, shows the right content for its props, and reacts to the main user interaction.

## Tooling

- **Jest** (or Vitest) as the runner, with a `jsdom` environment
- **React Testing Library** for rendering and queries
- **@testing-library/user-event** for interactions
- **@testing-library/jest-dom** for readable assertions

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom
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
import React from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import '@testing-library/jest-dom';
import { ItemListPage, Item } from './ItemListPage';

const items: Item[] = [
  { id: '1', name: 'nightly-sync', owner: 'meet', status: 'Active' },
  { id: '2', name: 'backfill-2026', owner: 'meet', status: 'Paused' },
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
    const onCreate = jest.fn();
    const { rerender } = render(<ItemListPage title="Pipelines" items={items} />);

    expect(screen.queryByRole('button', { name: 'Create item' })).not.toBeInTheDocument();

    rerender(<ItemListPage title="Pipelines" items={items} onCreate={onCreate} />);
    await user.click(screen.getByRole('button', { name: 'Create item' }));

    expect(onCreate).toHaveBeenCalledTimes(1);
  });
});
```

## Jest config

```js
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  transform: { '^.+\\.(t|j)sx?$': 'ts-jest' },
  moduleNameMapper: { '\\.(css|less|scss)$': 'identity-obj-proxy' },
  transformIgnorePatterns: ['node_modules/(?!@patternfly)'],
};
```

`transformIgnorePatterns` matters: PatternFly ships ES modules (`dist/esm`), so Jest has to transform them or imports fail.
