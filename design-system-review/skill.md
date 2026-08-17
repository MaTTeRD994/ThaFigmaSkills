# Design System Review

**Name:** Design System Review
**Description:** Audits a selected frame or set of frames against the design system in one pass — token usage, component usage, spacing consistency, and basic accessibility — and returns a severity-ranked findings table without changing anything. Run this before handoff or after a section is "done" to catch drift.

## When to invoke
Trigger when asked to review/QA a frame or selection against the design system as a whole — a combined pass covering token usage, component usage, spacing consistency, and accessibility, rather than just one of those in isolation.

## Steps
1. Walk every layer in the selection; classify each as component instance, raw shape, or text.
2. For raw shapes/text: verify fill, stroke, and text style are bound to a variable/style — flag any raw value.
3. For component instances: verify the variant/props used actually fit the use case (e.g. a "Link" used where the rules call for a "Button").
4. Check spacing and padding values against the spacing/layout scale — flag anything that isn't one of the defined steps.
5. Check accessibility basics: presence of alt-text markers on images, sufficient contrast on text/background pairs, and tab order if the frame has been annotated for it.
6. If a design-system-rules-and-debt skill exists in this file, cross-check findings against it first — do not re-flag something that's documented as known, accepted technical debt.
7. Check token *category* naming against the Primitives → Semantic → Mode model and the synonym vocabulary below — flag a category or token name that drifts from its established convention (e.g. mixing `surface` and `fill` for the same background role, or an ungrouped `Mode 1`/`Mode 2` that was never renamed to its actual theme name) without a documented reason.
8. Check *full token names* (not just category names) against the Namespace → Object → Base → Modifier grammar below — flag a name missing a segment the file's own convention otherwise always includes (e.g. no state segment on an interactive-state token, or a mix of "big case" and "habitual case" assembly within the same collection without a documented reason).
9. For each component instance, check its **resizing constraints** (horizontal/vertical) actually match how it's meant to behave in context — e.g. a card meant to fill a responsive column left on fixed width, or a fixed-size icon accidentally set to scale.
10. Check whether layers that define a component's public API (its structural layers, not throwaway internal ones) are **locked** — an unlocked API-surface layer invites accidental edits by designers placing instances. Flag components missing this, don't assume it's required if the file has no locking convention anywhere.
11. Assign each finding a severity: blocker / high / medium / low.

## Guardrails — do not bend
- Audit first. Do not auto-fix anything on the first pass — report findings, then only apply fixes after they're confirmed.
- Do not flag documented technical debt as a new issue.
- Do not invent contrast numbers, spacing values, or token names — read them from the file.
- Don't force a file's existing naming onto the vocabulary below — the reference exists to catch genuinely inconsistent or accidental naming, not to override an intentional, consistently-applied convention that just picks a different synonym.
- Don't flag missing layer-locking as a blocker on a file that has no locking convention anywhere — note it as a low-severity suggestion instead.

## Output
- Inline verdict table: `Area | Verdict (pass/fail) | Note`.
- A saved audit note (markdown) so results can be compared across runs over time.

## Reference: Token Naming Vocabulary
Source: Marta Conde's [Tokens Glossary](https://continuous-daughter-04a.notion.site/) — cross-design-system naming reference. Use this to judge whether a category/token name is a recognized convention (pass) vs. an ad-hoc one-off (flag).

**Structuring model:**

| Layer | Synonyms | Meaning |
|---|---|---|
| Primitives | global, core tokens, options, basics, fundamentals, base | Raw values — the building blocks (e.g. `blue-500`, `space-16`) |
| Semantic | decisions, functional, alias (component/pattern-specific) | Meaning + context (e.g. `bg-elevated`, `text-primary`) |
| Mode | theme, mapped, style, configuration (brand, collection, identity) | The applied configuration/theme (e.g. Light/Dark) |

**Compound tokens** — a token made of several others: Typography (font size + line height + letter spacing + weight), Shadow (offset-x/y + blur + spread + colour), Border (width + style + radius + colour), Gradient (colour + direction + stops).

**Common per-category synonyms** (non-exhaustive — flag names that match none of these families and aren't explained elsewhere in the file):
- **Background/fill roles**: `surface` (bg for high-prominence elements — card, banner) vs. `fill` (bg for small elements — button, badge) vs. `background` (page-level) — these are distinct roles, not interchangeable.
- **Hierarchy**: primary/principal, secondary/accented/supporting/dimmed, tertiary, brand/customer, decorative/utils.
- **State**: neutral, info, warning/alert/caution, success/valid/positive, error/invalid/danger/destructive.
- **Size scale**: T-shirt (`2xs…2xl`) or numeric (`50…950`) or descriptive (`xsmall…xlarge`) — pick one family per collection, don't mix within it.
- **Border type**: solid, dashed, dotted, double, groove, inline/outline.
- **Position/alignment**: start/end (not left/right, for RTL-safety) — flag literal `left`/`right` tokens in a file that otherwise uses logical properties.
- **Motion duration/easing**: short/medium/long (+ numbered variants), linear/ease-in/ease-out/ease-in-out, entrance/standard/exit.

## Reference: Naming Grammar (Namespace → Object → Base → Modifier)
Source: Nathan Curtis, "Naming Tokens in Design Systems" (Eightshapes), via Marta Conde's Figma Community moodboard. The vocabulary above is *what words exist*; this is *what order to assemble them in* for a full token name string.

- **Namespace** — system/theme/domain prefix. System: short name or acronym (`sds`, `mds`). Theme: brand styles or context-driven color themes — orthogonal to light/dark mode, not a substitute for it. Domain: retail, consumer vs business, public vs partner vs internal.
- **Object** — what the token styles: group (`forms`) → component (`button`, `input`) → element (`left-icon`). Lifecycle when a local token turns out to be shared: add it to global tokens → replace local refs with the global one → remove the now-duplicate local token → apply the global token to sibling components.
- **Base** — nests deeper than a flat category: Category (`colour`) → Concept (`feedback`) → Sub-concept (`correlation`) → Property (`background`). Feedback concept pairs with success/warning/error variants; Commerce concept pairs with sales/clearance/inventory variants.
- **Modifier** — variant (primary/secondary/tertiary, success/error/warning), state (default/hover/press-active/disabled/focus/visited), scale (enumerated `1,2,3` / t-shirt `s,m,l` / proportion `2x,half-x` / ordered `50…900` / bounded `min-42,max-90`), mode (on-dark/on-light).
- **Assembly**: "big case" includes every segment (`$color-action-background-secondary-hover-on-light`); "habitual case" is the shortened everyday form (`$color-accent-hover-on-dark`) — either is valid, but don't silently mix both within one collection.
- **Worked example**: `$sds-color-feedback-background-error` = system(`sds`) + category(`color`) + concept(`feedback`) + property(`background`) + variant(`error`).

## Reference: Component API & Constraint Review
Source: Craft's component-review template. Use this for steps 9–10 above and for judging whether a component is documented well enough to hand off.

**Document a component as an API** (before or while reviewing): Requirements (what it must do), Layers (real semantic names, e.g. `Button` > `iconBefore`/`label`/`iconAfter`), Properties (`Property | Type | Value` table — Type is the real Figma property type: Variant, Text, Boolean, Instance swap).

**Full review sequence this reference assumes**: constraints reviewed → component/variant naming reviewed → layer naming reviewed → property naming reviewed → values in alphabetical order → API-surface layers locked → tokens applied (borders/padding/margin/typography/colour/shadow) → tested by creating an instance and varying text/icons/size.
