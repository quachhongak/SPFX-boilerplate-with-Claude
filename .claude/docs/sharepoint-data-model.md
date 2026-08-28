# SharePoint Data Model — [PROJECT NAME]

> Template. Replace every bracketed placeholder before development begins. Delete this notice line once filled in.
> Keep this in sync with the actual SharePoint lists — if a column is added/changed/removed in the tenant, update this file and log the change in `PROJECT_LOG.md`.

## Conventions
- Document every list the solution reads or writes, including lookup/reference lists — not just the "primary" one.
- For every list, capture: internal field names (not just display names — SPFx code uses internal names), field types, and whether a field is required, and whether it's a lookup and if so its target list.
- Never let code reference a field by a display name that could be renamed by a site owner — use internal names, and expose the list/field choice as a web part property where feasible (see `spfx-instructions.md` Section 4).

## Lists

### [List name] (primary)

| Column (internal name) | Type | Required | Notes |
|---|---|---|---|
| Title | Single line of text | Yes | |
| [Column] | [type] | [Y/N] | [lookup target, choice values, formatting notes, etc.] |
| *(standard)* | ID, Created, Modified, Author, Editor | | Always available; reference explicitly if used |

### [Related list name] (lookup source)

| Column (internal name) | Type | Required | Notes |
|---|---|---|---|
| Title | Single line of text | Yes | Used as the lookup's shown value |
| [Column] | [type] | [Y/N] | |

## Relationships

Describe how lists relate — this becomes the basis for `select`/`expand` calls and the TypeScript model.

```
[Primary list] --(lookup: [Field name])--> [Related list A]
[Primary list] --(lookup: [Field name])--> [Related list B]
```

## TypeScript Model

Mirror this exactly in `src/webparts/<name>/models/I[Name]Item.ts` (or `src/shared/models/` if used by more than one web part):

```ts
export interface I[Name]Item {
	Id: number;
	Title: string;
	// One field per column above, typed appropriately.
	// Lookups: expose both the Id and the resolved display value, e.g.:
	// ClientId: number | null;
	// ClientTitle: string;
}
```

## Fetch Pattern

Always use explicit `select`/`expand`, never `select("*")` (`spfx-instructions.md` Section 6):

```ts
const items = await sp.web.lists
	.getByTitle("[List name]")
	.items.select("Id", "Title" /* , "Lookup/Title", "Lookup/Id", ... */)
	.expand("Lookup" /* internal name of the lookup field */)
	.top(500)(); // or getPaged() for datasets that may exceed the page size
```

## Notes on scale
- State the expected item count and growth rate for the primary list here (e.g., "a few hundred rows, low growth"). This determines whether client-side filtering (see `spfx-instructions.md` Section 6 and any documented exception in `business-requirements.md` Section 6) is appropriate, or whether server-side search/filtering is required from the start.
