# Business Requirements — [PROJECT NAME]

> Template. Replace every bracketed placeholder before development begins. Delete this notice line once filled in.
> Keep this file up to date as requirements change — log every change in `PROJECT_LOG.md` at the repo root.

## 1. Project Overview

You are an expert SharePoint Framework (SPFx) developer building **[PROJECT NAME]** — [one-sentence description of what the solution does and who it's for]. Follow every rule in `.claude/docs/spfx-instructions.md` in full; this file adds the project-specific brief on top of it. Where either document says "ask the user," ask before writing code — do not assume.

- **Client:** [client name, or "Internal — COMPANY"]
- **Component type:** [Web part / Application Customizer / Field Customizer / ListView Command Set]
- **Priority:** [e.g., functionality over visual polish for an internal tool / client-facing polish required]

## 2. Functional Requirements

Describe what the solution must do, feature by feature. Be explicit about behavior, not just intent — the level of detail should be enough that a developer (or Claude) doesn't have to guess at edge cases.

### 2.1 [Feature area, e.g., Search]

- [Exact matching behavior, case sensitivity, scope of fields searched, client-side vs server-side]

### 2.2 [Feature area, e.g., Filters]

- [Filter fields, how multiple filters combine — AND/OR — source of filter values]

### 2.3 [Feature area, e.g., Views / layout toggles]

- [Available views, default view, how active state is indicated]

### 2.4 [Primary data display, e.g., Results table]

- Preferred control: [`ListView` from `@pnp/spfx-controls-react` / `DetailsList` / other — state which and why]
- Column-by-column behavior table:

| Column        | Behavior                       |
| ------------- | ------------------------------ |
| [Column name] | [display/edit/action behavior] |

### 2.5 [Actions, e.g., row-level actions]

- [Each action: what it does, where it links, what it must never do]

State explicitly what is **out of scope** for this version (e.g., "create/delete happens through native SharePoint forms, not this web part").

## 3. SharePoint Data Model

Summarize here; put the full list/column/relationship definitions in `.claude/docs/sharepoint-data-model.md` and reference it.

- **Primary list:** [list name] — see `sharepoint-data-model.md` for schema.
- **Related lists (lookups):** [list names and relationship — e.g., "Client (lookup → Clients list)"]

### 3.1 TypeScript model

```ts
export interface I[Name]Item {
	Id: number;
	// ...fields, matching sharepoint-data-model.md exactly
}
```

Fetch with explicit `select`/`expand` — never `select("*")` (see `spfx-instructions.md` Section 6).

## 4. Web Part Properties (Property Pane)

List only what a site owner should be able to configure for this specific solution (see `spfx-instructions.md` Section 4 — "Reusability first").

1. **[Property name]** — [control used, required/optional, default]
2. **[Property name]** — [control used, required/optional, default]

## 5. Security & Privacy Considerations

- [Sensitive fields, e.g., credentials, PII — how they're handled, masked, or restricted]
- [Permission model assumptions — does the web part rely on the user's existing SharePoint permissions, or does it need something more?]
- [Anything that must never be logged, cached beyond session, or sent to telemetry]
- [Input sanitization requirements — e.g., rich text / HTML fields rendered with `dangerouslySetInnerHTML` must be sanitized]

## 6. Technical Implementation Notes

Document any project-specific technical decisions that deviate from or add detail to the general standards — e.g., an intentional exception to server-side filtering for a small, bounded list, or a specific way permalink/edit-form URLs must be derived. Explain the reasoning so it can be reconsidered later if assumptions change (e.g., list size grows).

### 6.1 [Topic]

[Detail]

## 7. Open Questions / Assumptions

List anything still unconfirmed before scaffolding begins. Do not proceed with assumptions on these points per `spfx-instructions.md` Section 3 — resolve them with the user first.

- [ ] [Open question 1]
- [ ] [Open question 2]

## 8. Standing Development Standards

This project follows the COMPANY SPFx development standards in full:

- `.claude/docs/spfx-instructions.md` — scope, toolchain, clarifying questions, folder structure, data access, UI standards, deployment, quality, deliverables, working style.
- `.claude/docs/react-coding-standards.md` — React/TypeScript conventions.
- `.claude/docs/testing-standards.md` — testing stack and coverage expectations.
- `.claude/docs/theming.md` — COMPANY brand and theming rules.

Note any project-specific deviation from these standards explicitly in Section 6 above, and carry it into the README's "Quality decisions" section per `spfx-instructions.md` Section 11.
