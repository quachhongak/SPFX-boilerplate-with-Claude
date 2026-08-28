# React & TypeScript Coding Standards (COMPANY SPFx)

These standards apply on top of `.claude/docs/spfx-instructions.md` (Sections 4–7, which set the modularity/folder rules). This file focuses specifically on React/TypeScript conventions inside `components/`, `hooks/`, `models/`, and `utils/`.

## Components

- **Functional components only.** No class components, except where SPFx itself requires a class (the web part / extension entry point).
- Do not type components as `React.FC` — it implicitly adds a `children` prop that's rarely wanted and hides prop-typing mistakes. Type props explicitly:
  ```tsx
  export function MyComponent(props: IMyComponentProps): JSX.Element { ... }
  ```
- One component per file. File name matches the exported component name (`MyComponent.tsx` exports `MyComponent`).
- Presentational components (in `components/`) render only — no data fetching, no direct PnPjs/Graph calls. They receive data and callbacks via props or hooks.
- Complex child components live in their own subfolder under `components/subcomponents/` with their own `.tsx` + `.module.scss` pair.
- Prefer composition over prop-drilling more than 2–3 levels deep — extract a hook or lift state instead.

## Props & typing

- Every component has a corresponding `IXxxProps` interface in `models/` (or colocated if trivial and component-specific), not inline.
- Interfaces are prefixed with `I` (matches SPFx/PnPjs convention): `IPassItem`, `IPassWebPartProps`.
- No `any`. If a third-party type is genuinely unknown, use `unknown` and narrow it, or add a typed interface for the shape you actually use. Any unavoidable `any` must have an inline comment explaining why.
- Avoid optional props (`?`) as a substitute for proper default values — use default parameters or a `defaultProps`-equivalent pattern instead.

## State & hooks

- Custom hooks live in `hooks/`, named `useXxx`, one hook per file (`useDebouncedSearch.ts` exports `useDebouncedSearch`).
- Data-fetching hooks return `{ data, isLoading, error, refetch }`-shaped results consistently across the codebase.
- Use `useMemo`/`useCallback` deliberately — only when profiling or a real re-render cost justifies it, not reflexively on every value/function. Don't optimize prematurely at the cost of readability.
- Never call hooks conditionally or inside loops (standard Rules of Hooks — enforced by ESLint `react-hooks` plugin, do not suppress).
- Local component state (`useState`) for UI-only concerns (toggle state, form input); lifted/shared state via props or a small context provider — do not reach for a global state library unless the solution's complexity genuinely warrants it (ask the user first).

## Lists & keys

- Never use array index as `key` for a list that can reorder, filter, or have items added/removed. Use a stable id (e.g., SharePoint item `Id`).

## Styling

- SCSS Modules (`.module.scss`), one per component, colocated with the component.
- Import brand tokens from the shared theme partial (see `.claude/docs/theming.md`) — never hardcode brand hex values in component SCSS.
- No inline `style={{ ... }}` props except for truly dynamic, computed-at-runtime values (e.g., a progress bar width) — static styling always goes in the `.module.scss` file.
- Class names in SCSS modules use camelCase (`.searchBox`, not `.search-box`) to match how they're consumed in TS (`styles.searchBox`).

## Error handling

- Every component that renders based on async data handles three explicit states: loading, error, empty (see `spfx-instructions.md` Section 7) — never assume data is present.
- Wrap top-level web part / extension render trees in an error boundary (a single shared `ErrorBoundary` component in `src/shared/components/`, reused across web parts).

## Imports & exports

- Named exports for components, hooks, utils, and services (no default exports) — improves refactor safety and IDE auto-import accuracy.
- No barrel (`index.ts`) files that re-export an entire folder unless the folder is a genuinely public shared API surface (e.g., `src/shared/`); avoid them inside a single web part's folders, where they mostly add indirection.

## Formatting & linting

- ESLint passes with the SPFx default ruleset (`fix, don't suppress` — see `spfx-instructions.md` Section 9). Do not add `eslint-disable` comments without a one-line justification.
- Prettier (or the SPFx-scaffolded formatter config) governs formatting — do not hand-format against it.

## Testing hook for this file

- See `.claude/docs/testing-standards.md` for how components, hooks, and utils described here are expected to be tested.
