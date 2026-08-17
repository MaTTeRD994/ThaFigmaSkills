# Tha Figma Skills

![12 Figma AI Skills](social-preview.png)

Twelve reusable [Figma agent skills](https://www.figma.com/community/skill) for design-system work — audits, generators, and dev-handoff helpers. These are **Figma-canvas skills** (reusable commands uploaded via *Skills → Add skill*), not Claude context files: run them against a real selection and let the agent do the check or the build.

Each folder contains the exact `skill.md` uploaded to Figma Community plus its thumbnail.

## Build

Skills that create or convert content.

| Skill | Category | Tags | Community |
|---|---|---|---|
| [Component Builder](component-builder/) | — | `components` `variants` `auto-layout` `design-tokens` `figma-skill` `naming-conventions` `design-system` | [Listing](https://www.figma.com/community/skill/76648) |
| [Empty / Loading / Error State Generator](empty-loading-error-state-generator/) | Generation | `states` `empty-state` `error-state` `loading-state` `component-states` `figma-skill` | [Listing](https://www.figma.com/community/skill/76655) |
| [Responsive / Breakpoint Adapter](responsive-breakpoint-adapter/) | Generation | `responsive` `breakpoints` `layout-variables` `mobile` `design-tokens` `figma-skill` | [Listing](https://www.figma.com/community/skill/76659) |
| [Dark Mode Converter](dark-mode-converter/) | Design systems | `dark-mode` `theming` `color` `design-tokens` `figma-skill` `design-system` | [Listing](https://www.figma.com/community/skill/76651) |
| [Dev Handoff Spec Generator](dev-handoff-spec-generator/) | Workflows | `dev-handoff` `redlines` `spec` `design-tokens` `documentation` `figma-skill` | [Listing](https://www.figma.com/community/skill/76654) |
| [Social Media Post Creator](social-media-post-creator/) | Brand | `social-media` `marketing` `brand` `templates` `design-tokens` `figma-skill` | [Listing](https://www.figma.com/community/skill/76660) |

## Audit

Skills that review and report — no auto-fix without confirmation.

| Skill | Category | Tags | Community |
|---|---|---|---|
| [Accessibility Annotator](accessibility-annotator/) | — | `accessibility` `a11y` `figma-skill` `reading-order` `landmarks` `alt-text` `developer-handoff` `design-system` | [Listing](https://www.figma.com/community/skill/76650) |
| [Color & Typography Scale Expert](color-typography-scale-expert/) | — | `color` `typography` `type-scale` `contrast` `accessibility` `figma-skill` `design-tokens` `design-system` | [Listing](https://www.figma.com/community/skill/76649) |
| [Design System Review](design-system-review/) | Design systems | `design-system` `audit` `tokens` `naming-conventions` `components` `accessibility` `figma-skill` | [Listing](https://www.figma.com/community/skill/76653) |
| [Icon Consistency Checker](icon-consistency-checker/) | Design systems | `icons` `consistency` `components` `audit` `figma-skill` `design-system` | [Listing](https://www.figma.com/community/skill/76657) |
| [Layer & Naming Hygiene Audit](layer-naming-hygiene-audit/) | Workflows | `naming` `layer-hygiene` `file-organization` `conventions` `figma-skill` `design-system` | [Listing](https://www.figma.com/community/skill/76658) |
| [i18n / Localization Stress Test](i18n-localization-stress-test/) | Critique | `i18n` `localization` `rtl` `text-expansion` `stress-test` `figma-skill` | [Listing](https://www.figma.com/community/skill/76656) |

## Format

Every `skill.md` follows the same structure:

- **Name / Description** — the metadata Figma's Add-skill dialog asks for
- **When to invoke** — the trigger condition
- **Steps** — what the agent actually does, in order
- **Guardrails** — what it must never do (e.g. auto-fix without confirmation, invent a token value, hardcode a raw color)
- **Output** — the expected result shape (findings table, new frame, annotated copy, etc.)

First drafts rarely nail it — run each once against a real file and let the Figma agent refine it before trusting the output.
