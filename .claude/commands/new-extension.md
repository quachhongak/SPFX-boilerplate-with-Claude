---
description: Scaffold a new SPFx extension (Application Customizer, Field Customizer, or ListView Command Set)
---

Scaffold a new SPFx extension. The argument is the extension name: $ARGUMENTS

Follow this procedure in order — do not skip steps or write code before step 4:

1. **Normalize the name.** Convert `$ARGUMENTS` to PascalCase for the folder/class name.

2. **Ask which extension type** if it isn't already clear from `business-requirements.md` or the conversation:
   - **Application Customizer** — page placeholders (header/footer), applies site- or tenant-wide.
   - **Field Customizer** — custom rendering of a single list field/column.
   - **ListView Command Set** — custom commands/buttons on a list view or selected items.

3. **Read context.** Re-read `.claude/docs/spfx-instructions.md` (especially Sections 3–7) and `.claude/docs/business-requirements.md`. If `business-requirements.md` is still the unfilled template, stop and tell the user — an extension should not be scaffolded against placeholder requirements. Ask the Section 3 clarifying questions not already answered (data access strategy, elevated/cross-site access, quality items).

4. **Present a brief plan** before scaffolding: what the extension does, where it attaches (which placeholder / field / list command), services needed, and properties exposed via the SharePoint list/tenant-level custom action. Wait for confirmation.

5. **Scaffold** under `src/extensions/<name>/`, following the same internal shape as web parts where it applies (`.claude/docs/spfx-instructions.md` Section 5): a `components/` folder for any rendered React UI, `models/`, `services/` with interface + mock, `utils/`, `config/config.ts`, `loc/`. The entry point (`<Name>ApplicationCustomizer.ts` / `<Name>FieldCustomizer.ts` / `<Name>CommandSet.ts`) stays thin — lifecycle/registration only, no business logic.

6. **Apply standards** from `.claude/docs/react-coding-standards.md` and `.claude/docs/theming.md` to any rendered UI, exactly as for a web part.

7. **Verify** the solution builds (`gulp build`) and `npm test` passes before presenting the result as done. Note in the plan/README how the custom action is deployed and scoped (site vs. tenant), consistent with the site collection app catalog deployment model in `spfx-instructions.md` Section 8.

8. **Log it.** Append an entry to `PROJECT_LOG.md` noting the new extension, its type, the plan agreed in step 4, and any open questions that remain unresolved.
