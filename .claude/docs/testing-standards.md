# Testing & Unit Testing Standards (COMPANY SPFx)

Jest unit tests are mandatory for every solution (`spfx-instructions.md` Section 10). This file defines the stack, structure, and conventions.

## Stack

- **Test runner:** Jest, as scaffolded by the SPFx Yeoman generator (`@microsoft/sp-build-web` / `jest-config` preset). Do not replace it with another runner.
- **Component testing:** React Testing Library (RTL) — `@testing-library/react` + `@testing-library/jest-dom` + `@testing-library/user-event`. Do not use Enzyme (deprecated, no React 18+ support path).
- **Mocking:** Manual mock service classes (see `spfx-instructions.md` Section 5) implementing the same interface as the real service — no live network calls, no live SharePoint/Graph calls, ever, in a test run.

## File structure & naming

- Tests live under `tests/`, mirroring the `src/` structure (`spfx-instructions.md` Section 5):
  ```
  tests/
  ├── services/
  │   └── PassService.test.ts
  └── components/
      └── Pass.test.tsx
  ```
- Test files are named `<SubjectUnderTest>.test.ts` or `.test.tsx`. One test file per subject.

## What must be tested

1. **Service classes** — every method, using the interface + a mock HTTP/PnPjs layer (not the `MockXxxService`, which is for the UI/workbench — test the real service's logic against mocked PnPjs calls).
2. **Utils** — all non-trivial pure functions (sanitizers, formatters, clipboard helpers, filter/search/sort/group logic).
3. **Hooks** — custom hooks via `@testing-library/react`'s `renderHook`, covering loading/success/error paths.
4. **Components** — critical component logic and interaction: what renders in loading/error/empty states, and user-driven behavior (typing in search, clicking a toggle, submitting a form) via `user-event`. Not every presentational detail needs a test — prioritize logic and states a regression would actually break.

## Conventions

- Arrange–Act–Assert structure in every test body; one logical behavior per `it`/`test` block.
- Prefer explicit assertions (`expect(result).toEqual(...)`) over snapshot tests. Snapshots are allowed only for stable, low-churn markup (e.g., an error boundary's fallback UI) — a snapshot that changes on every unrelated edit is a maintenance cost, not a safety net.
- Use `screen.getByRole` / `getByLabelText` queries over `getByTestId` where possible — this keeps tests aligned with accessibility (see `react-coding-standards.md` and the WCAG target in `spfx-instructions.md` Section 9).
- Async data fetching in tests: use `waitFor` / `findBy*` queries rather than arbitrary `setTimeout`/sleep.
- Each test suite must be independent and order-independent — no shared mutable state between tests (reset mocks in `beforeEach`).

## Coverage expectations

- No solution ships without: all service classes covered, all non-trivial utils/hooks covered, and the primary data-driven component's three UI states (loading/error/empty) covered.
- A numeric coverage threshold (e.g., 80% statements) may be added to `jest.config.js` per project if the client requires it — confirm with the user rather than assuming a percentage target.

## CI

- `npm test` must run headlessly and exit non-zero on any failure — this is the script CI invokes. Do not require a browser, live tenant, or manual step to pass.

## Accessibility testing (when WCAG 2.1 AA applies)

- When the project's quality decisions (`spfx-instructions.md` Section 9) call for WCAG 2.1 AA, add `jest-axe` checks on top-level rendered components as a smoke test — this supplements, not replaces, manual keyboard/screen-reader verification called out in the README's quality decisions section.
