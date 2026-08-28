# [PROJECT NAME] — Claude Instructions

This file is the entry point Claude reads at the start of every session in this repository. It is currently **boilerplate** — before real development begins, replace the bracketed placeholders below and fill in `.claude/docs/business-requirements.md` and `.claude/docs/sharepoint-data-model.md` with the specifics of the actual project. Everything else in `.claude/docs/` (SPFx instructions, coding standards, testing standards, theming) is the COMPANY standing standard and should generally be left as-is unless the team deliberately updates the standard itself.

## Project

- **Project name:** [PROJECT NAME]
- **One-line description:** [what this SPFx solution does, for a non-developer]
- **Client:** [client name, or "Internal — COMPANY"]
- **Component type:** [Web part / Application Customizer / Field Customizer / ListView Command Set]

## Standing instructions (imported)

@.claude/docs/spfx-instructions.md
@.claude/docs/react-coding-standards.md
@.claude/docs/testing-standards.md
@.claude/docs/theming.md
@.claude/docs/business-requirements.md
@.claude/docs/sharepoint-data-model.md

## Change tracking

At the start of a session, skim `PROJECT_LOG.md` (repo root) for the most recent entries so you have current context on what's changed recently.

Whenever the user provides a new requirement, changes an existing one, or gives additional context that affects scope, architecture, the data model, or design — append a new dated entry to `PROJECT_LOG.md` before or immediately after acting on it. Do not wait to be asked. See that file's header for the entry format. If the change affects `business-requirements.md` or `sharepoint-data-model.md`, update those files too, in the same turn.

## Available commands

- `/new-webpart <name>` — scaffold a new web part following the standard folder structure in `spfx-instructions.md` Section 5.
- `/new-extension <name>` — scaffold a new extension (Application Customizer / Field Customizer / ListView Command Set).

## Working style reminder

Follow `spfx-instructions.md` Sections 3 and 12: ask clarifying questions before scaffolding, present a brief plan for confirmation, and verify the build (`gulp build`) and tests (`npm test`) pass before presenting work as done.

## Using this boilerplate for a new project

1. Replace the placeholders in the "Project" section above.
2. Fill in `.claude/docs/business-requirements.md` from the project brief (ask the user for one if they haven't provided it — do not invent requirements).
3. Fill in `.claude/docs/sharepoint-data-model.md` with the real lists/columns/relationships.
4. Fill in the root `README.md` and `DEPLOYMENT.md` — each section has an italicized instruction line explaining what goes there; delete the instruction once the real content is written.
5. Clear the "no entries yet" placeholder in `PROJECT_LOG.md` and start logging from the project's actual kickoff date.
6. Leave `spfx-instructions.md`, `react-coding-standards.md`, `testing-standards.md`, and `theming.md` as the standing standard unless this specific project has an approved, documented deviation (record deviations in `business-requirements.md` Section 6, and in the project's own `README.md` "Quality decisions" section per `spfx-instructions.md` Section 11).
