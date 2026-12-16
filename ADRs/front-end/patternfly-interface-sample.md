# PatternFly interface sample

A reusable starting point for a list-style page: title, toolbar with search, a table of items, and an empty state when nothing matches. Copy it into a new project and swap in real data.

## Install

```bash
npm install @patternfly/react-core @patternfly/react-table @patternfly/react-icons
```

Import the base styles once, at the app entry point:

```tsx
import '@patternfly/react-core/dist/styles/base.css';
```

## Component

```tsx
// ItemListPage.tsx
import React, { useMemo, useState } from 'react';
import {
  Button,
  EmptyState,
  EmptyStateBody,
  PageSection,
  SearchInput,
  Title,
  Toolbar,
  ToolbarContent,
  ToolbarItem,
} from '@patternfly/react-core';
import { Table, Thead, Tr, Th, Tbody, Td } from '@patternfly/react-table';
import SearchIcon from '@patternfly/react-icons/dist/esm/icons/search-icon';

export interface Item {
  id: string;
  name: string;
  owner: string;
  status: 'Active' | 'Paused' | 'Archived';
}

interface ItemListPageProps {
  title: string;
  items: Item[];
  onCreate?: () => void;
}

export const ItemListPage: React.FC<ItemListPageProps> = ({ title, items, onCreate }) => {
  const [query, setQuery] = useState('');

  const visible = useMemo(() => {
    const q = query.trim().toLowerCase();
    return q ? items.filter((i) => i.name.toLowerCase().includes(q)) : items;
  }, [items, query]);

  return (
    <>
      <PageSection>
        <Title headingLevel="h1">{title}</Title>
      </PageSection>

      <PageSection>
        <Toolbar>
          <ToolbarContent>
            <ToolbarItem>
              <SearchInput
                aria-label="Search by name"
                placeholder="Search by name"
                value={query}
                onChange={(_event, value) => setQuery(value)}
                onClear={() => setQuery('')}
              />
            </ToolbarItem>
            {onCreate && (
              <ToolbarItem>
                <Button variant="primary" onClick={onCreate}>
                  Create item
                </Button>
              </ToolbarItem>
            )}
          </ToolbarContent>
        </Toolbar>

        {visible.length === 0 ? (
          <EmptyState titleText="No results found" headingLevel="h2" icon={SearchIcon}>
            <EmptyStateBody>No items match “{query}”. Try a different search.</EmptyStateBody>
          </EmptyState>
        ) : (
          <Table aria-label={`${title} table`} variant="compact">
            <Thead>
              <Tr>
                <Th>Name</Th>
                <Th>Owner</Th>
                <Th>Status</Th>
              </Tr>
            </Thead>
            <Tbody>
              {visible.map((item) => (
                <Tr key={item.id}>
                  <Td dataLabel="Name">{item.name}</Td>
                  <Td dataLabel="Owner">{item.owner}</Td>
                  <Td dataLabel="Status">{item.status}</Td>
                </Tr>
              ))}
            </Tbody>
          </Table>
        )}
      </PageSection>
    </>
  );
};
```

## Usage

```tsx
<ItemListPage
  title="Pipelines"
  items={[
    { id: '1', name: 'nightly-sync', owner: 'data-team', status: 'Active' },
    { id: '2', name: 'backfill-2026', owner: 'data-team', status: 'Paused' },
  ]}
  onCreate={() => console.log('create')}
/>
```

## Notes

- Written against PatternFly 6. On PatternFly 5, `EmptyState` takes an `EmptyStateHeader` child instead of `titleText`/`icon` props.
- `dataLabel` on each `Td` is what lets the table collapse into a readable stacked layout on small screens.
- Keep the page component presentational; fetch data in a parent and pass `items` in, so the [rendering test](rendering-test.md) needs no mocks.
