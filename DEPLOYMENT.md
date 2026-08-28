# Deployment Guide — [Solution Name]

> **Template — replace before shipping.** This file is the mandatory deployment deliverable described in `.claude/docs/spfx-instructions.md` Section 11. Each section below has an instruction line (in italics) explaining what belongs there — delete the instruction line once you've written the real content.

## 1. Build the Production Package

*The exact commands to produce a shippable `.sppkg` — never document a debug package as the deliverable (`.claude/docs/spfx-instructions.md` Section 8).*

```bash
gulp bundle --ship
gulp package-solution --ship
```

The packaged solution will be at `sharepoint/solution/[solution-name].sppkg`.

## 2. Site Collection App Catalog Setup

*Assumes the site collection app catalog deployment model. If this project uses a different model, say so here and update `.claude/docs/spfx-instructions.md` Section 1/8 to reflect the deviation.*

1. [Steps to enable a site collection app catalog, if not already enabled — e.g., via PnP PowerShell or the SharePoint admin center.]
2. [Any tenant-level prerequisites.]

## 3. Upload, Deploy, and Install

*Step-by-step for a site owner or admin who has never deployed this package before. Add screenshots or `[screenshot: ...]` placeholders where a step is easy to get wrong.*

1. Navigate to the site collection's app catalog ([Site Contents] → [Apps for SharePoint]).
2. Upload `[solution-name].sppkg`.
3. [Trust/deploy prompt — what to expect, what to click.]
4. Add the app to the target site via [Site Contents] → [New] → [App].
5. [Any post-upload verification step.]

## 4. API Permission Approval

*Only include this section if the solution uses Microsoft Graph or another AAD-secured API. Otherwise, state explicitly that no API permissions are required.*

[If applicable:] This solution requests the following API permissions: [list them]. **Even with a site collection app catalog, API permission requests still require tenant-level admin approval** (`.claude/docs/spfx-instructions.md` Section 8). Steps:

1. After the app is added to a site, a tenant admin approves the pending request in the SharePoint admin center → Advanced → API access.
2. [Any additional detail specific to this solution's permissions.]

[If not applicable:] No API permission requests are required for this solution.

## 5. Post-Deployment Configuration

*What a site owner needs to do after the app is installed but before it's usable — this is where the property pane reference in `README.md` Section 3 gets used.*

1. Add the web part/extension to a page.
2. Open the property pane and configure: [list the required properties, e.g., the target list].
3. [Any other one-time setup — permission scoping on a list, a required list column, etc.]

## 6. Rollback / Update Procedure

*How to roll back a bad deployment, and how routine updates are pushed.*

- **Update:** Upload a new version of the `.sppkg` to the app catalog; SharePoint will prompt connected sites to update, or [describe your update/versioning policy].
- **Rollback:** [Steps to revert to a previous package version, or to remove the app entirely if needed.]

## 7. Known Limitations

*State anything the solution intentionally does not handle, so it isn't mistaken for a bug later — cross-reference any documented exception in `.claude/docs/business-requirements.md` Section 6.*

- [Limitation 1]
- [Limitation 2]
