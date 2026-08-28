# COMPANY Theme & Styling Reference

Apply this brand style to every COMPANY web part and extension UI unless the project's `business-requirements.md` explicitly overrides it (e.g., an internal utility tool prioritizing density over polish — see the note at the end of this file).

## Colors

| Token                   | Hex       | Usage                                                            |
| ----------------------- | --------- | ---------------------------------------------------------------- |
| Primary red             | `#E41513` | Headings, accents, icons, links, primary CTAs                    |
| Deep red                | `#B01917` | Gradients / hero backgrounds only                                |
| Neutral dark            | `#212529` | Secondary buttons, dark sections                                 |
| Body text               | `#161616` | Body copy on white                                               |
| Background — white      | `#FFFFFF` | Default background                                               |
| Background — light gray | `#F4F4F4` | Card / section contrast, toolbar strips, alternating row shading |

Define these as SCSS variables (or CSS custom properties) once in a shared theme partial under `src/shared/` and import it into every web part's `.module.scss` — never hardcode hex values in component styles.

## Typography

- Headings and logo: **Graphik Medium**
- Body: **Graphik Regular**
- Fallback stack: `system-ui, "Segoe UI", Roboto, sans-serif`
- Bold, confident headlines with generous line-height. No italics anywhere.

## Shape & Buttons

- `border-radius: 0` on every UI element — no rounded buttons, cards, inputs, or dropdowns.
- Buttons are either:
  - **Solid fill** — red or near-black background, white text, or
  - **Outlined** — colored border + colored text, transparent background.
- Never use a gradient-filled button (the deep red `#B01917` gradient is for hero/background sections only, never for buttons).

## Iconography

- Thin-line / outline style icons.
- Tinted in primary red (`#E41513`).

## Motif

- A hexagon motif appears throughout the brand: logo mark, carousel dots, decorative background shapes.
- Use it decoratively and sparingly.

## Tone

- Professional, confident, benefit-led.
- Short, direct headlines ("What we do," "What we have built") followed by concise supporting copy.
- This is a Microsoft 365 / enterprise IT consulting brand — keep visuals clean and corporate, not playful.

## SharePoint theme integration

- Always consume the site's SharePoint theme via theme slots / `ThemeProvider` (`this.context.microsoftTeams` is not relevant here; use `this.properties` / `IReadonlyTheme` from `@microsoft/sp-component-base`) so section background variants still work.
- Set `supportsThemeVariants: true` in the web part manifest.
- COMPANY brand colors apply to brand-specific accents (icons, CTAs, links); do not override the site's neutral/background theme slots wholesale, so the web part still looks native to whatever site it's placed on.

## Note: internal / utility tools

Internal productivity web parts (admin tools, dashboards, lookup tools) should prioritize information density over visual polish. When building this kind of tool:

- Use compact row heights and tight cell padding in data-heavy views.
- Use `#F4F4F4` for toolbar strips or alternating row shading to aid scanning.
- The hexagon motif and hero gradients are optional here — skip decorative elements that don't serve a dense, data-first layout. At most, use a single small hexagon accent (e.g., a group-header bullet or empty-state illustration).
- Record this deviation (and why) in the project's README.md under "Quality decisions," per `spfx-instructions.md` Section 11.
