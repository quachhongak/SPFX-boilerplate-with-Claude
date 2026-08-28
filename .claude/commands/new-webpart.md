---
description: Scaffold a new SPFx web part following the COMPANY standard folder structure
---

Scaffold a new SPFx web part. The argument is the web part name: $ARGUMENTS

Follow this procedure in order — do not skip steps or write code before step 4:

1. **Normalize the name.** Convert `$ARGUMENTS` to PascalCase for the folder/class name (e.g., `pass tracker` → `PassTracker`) and confirm it with the user if it's ambiguous.

2. **Read context.** Re-read `.claude/docs/spfx-instructions.md` (especially Sections 3–7) and `.claude/docs/business-requirements.md`. If `business-requirements.md` is still the unfilled template, stop and tell the user — a web part should not be scaffolded against placeholder requirements.

3. **Ask the Section 3 clarifying questions** from `spfx-instructions.md` that aren't already answered by `business-requirements.md`:
   - UI framework preference (default Fluent UI 8 if unanswered).
   - Data access strategy (PnPjs / Graph / mix), and flag tenant-admin approval if Graph is needed.
   - Elevated / cross-site access needs.
   - Which requirement-driven quality items apply (accessibility target, multilingual, caching, telemetry).

4. **Present a brief plan** before scaffolding: component tree, services (with interfaces), web part properties, `@pnp/spfx-controls-react` controls to be used, and how the plan maps to the Section 5 folder structure. Wait for confirmation.

5. **Scaffold** using the exact structure from `spfx-instructions.md` Section 5, under `src/webparts/<name>/`:
   - `<Name>WebPart.ts` — property pane + render only, no business logic.
   - `components/<Name>.tsx` + `.module.scss`, with `subcomponents/` for any complex child component.
   - `models/I<Name>WebPartProps.ts` and any item/data models (cross-check against `.claude/docs/sharepoint-data-model.md`).
   - `services/I<Name>Service.ts`, `<Name>Service.ts`, `Mock<Name>Service.ts`.
   - `hooks/`, `utils/`, `config/config.ts`, `loc/en-us.js` + `mystrings.d.ts`.
   - Mirror the test structure under `tests/services/` and `tests/components/` per `.claude/docs/testing-standards.md`.

6. **Apply standards** from `.claude/docs/react-coding-standards.md` (functional components, named exports, no `any`, error boundary, three explicit UI states) and `.claude/docs/theming.md` (brand tokens, no rounded corners, theme-aware via `ThemeProvider`, `supportsThemeVariants: true`).

7. **Verify** the solution builds (`gulp build`) and `npm test` passes before presenting the result as done.

8. **Log it.** Append an entry to `PROJECT_LOG.md` noting the new web part, the plan agreed in step 4, and any open questions from step 3 that remain unresolved.
