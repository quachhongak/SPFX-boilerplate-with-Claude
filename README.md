# [Solution Name]

> **Template — replace before shipping.** This file is the mandatory README deliverable described in `.claude/docs/spfx-instructions.md` Section 11. Each section below has an instruction line (in italics) explaining what belongs there and why — delete the instruction line once you've written the real content. Keep this file in sync with the solution as it evolves; if a section stops being true, fix it in the same change, not later.

## 1. Overview

_One paragraph, written so a non-developer (a site owner, a client stakeholder) understands what this solution does and why it exists. Avoid implementation detail here — that goes in Architecture._

[What this solution is, who uses it, and what problem it solves.]

## 2. Architecture Summary

_List the components (web parts/extensions), the services each depends on, and where data comes from. Add a diagram if the data flow or component relationships aren't obvious from a short list — a simple text/ASCII diagram is fine._

- **Components:** [e.g., `MyWebPart` — renders the main UI]
- **Services:** [e.g., `MyService` (implements `IMyService`) — talks to SharePoint via PnPjs; `MockMyService` — used in the workbench and in tests]
- **Data sources:** [SharePoint lists/libraries used — cross-reference `.claude/docs/sharepoint-data-model.md` rather than repeating the schema here]

## 3. Web Part Properties Reference

_One row per property exposed in the property pane. This is the reference a site owner uses to configure the web part without reading code — see `.claude/docs/spfx-instructions.md` Section 4 ("Reusability first")._

| Property        | Type             | Default         | Effect                  |
| --------------- | ---------------- | --------------- | ----------------------- |
| [Property name] | [type / control] | [default value] | [what changing it does] |

## 4. Prerequisites

_Concrete versions and permissions someone needs before they can build or run this — not general SPFx knowledge._

- **Node.js:** [version, per the SPFx 1.22 compatibility matrix — see `.claude/docs/spfx-instructions.md` Section 2]
- **SPFx:** 1.22
- **Permissions needed:** [tenant admin approval for API permissions, if any; site collection app catalog access; etc. — see Section 5 below and `.claude/docs/spfx-instructions.md` Section 8]

## 5. Local Development

_Steps to get a contributor from a fresh clone to a running workbench. Keep this copy-pasteable._

```bash
npm install
gulp serve
```

[Add any project-specific setup — e.g., a local `.env`/config value, a specific site to test against, workbench URL.]

## 6. Testing

_How to run the test suite locally and in CI — see `.claude/docs/testing-standards.md` for what must be covered._

```bash
npm test
```

[Note any additional test commands — e.g., coverage report, lint.]

## 7. Quality Decisions

_Per `.claude/docs/spfx-instructions.md` Section 9, state which requirement-driven quality items were applied or explicitly excluded, and why. This is not optional — an empty or missing section here means the decision was never made deliberately._

| Item                                     | Applied? | Notes                               |
| ---------------------------------------- | -------- | ----------------------------------- |
| Accessibility target (e.g., WCAG 2.1 AA) | [Yes/No] | [reasoning]                         |
| Multilingual support                     | [Yes/No] | [reasoning]                         |
| Caching strategy                         | [Yes/No] | [strategy and duration, if applied] |
| Telemetry / Application Insights         | [Yes/No] | [reasoning]                         |

[Note any other intentional deviation from the standing standards in `.claude/docs/` here — e.g., an exception to server-side filtering for a small, bounded list.]
