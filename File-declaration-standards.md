## Pages (routes)
**Named URL that renders a page with meta data**
Routes are created in a named file in the `src/routes` folder

- The component is defined by the `component: ` parameter
- There are many other components that can be implemented as needed, see [TanStack Router Docs](https://tanstack.com/router/latest/docs/framework/react/overview)

#### Rules

- Create the page component in the same file, do not export it.
- Use a function declaration
- Only return a `PageContainer` with title, description, and children (for meta data)
- Import and render child components defined in `src/features`


#### Example
```tsx
export const Route = createFileRoute("<URL>")({})
```
```tsx
function RouteNameComponent() {
  return(
  <PageContainer title="Title" description="Description">
    <SomePageComponent(s) />
  </PageContainer>
```

## Utilities
**Helper functions, utility classes, integration**

#### Rules
- Create the utility in a file that has similar utilities.
- Name each export with the task that it does
-- eg `dateUtils.ts` could export `formatDate`, `formatDay`, `formatTime`
- export functions inline

#### Example
```tsx
export async function sleep(ms: number) {
    return new Promise((resolve) => setTimeout(resolve, ms))
  }
```

## Components

#### Rules
- Use const and arrow functions for anything that returns TSX or is exported
- Can use functions for internally scoped methods that don't return TSX
- Each file should only have one export
-- Exception is atoms, which can export multiple components
- Export should be done inline

#### Examples
```tsx
export const = () => { return(<SomeContent />)}
```

#### Atoms
**Individual ui components**

- buttons, badge, fields, icons, shadcn/ui

#### Molecules
**Combinations of atoms to form another component**

- search bar, dropdown menu

#### Organisms
**Sections that combine molecules and atoms**

- headers, tiles, forms, dateable