# Layer & Naming Hygiene Audit

**Name:** Layer & Naming Hygiene Audit
**Description:** Audits layer names and page/file organization against the file's own established convention — or, if the file has no consistent convention to derive, against the naming grammar below — and proposes a rename map. Never applies renames without confirmation. Run this whenever a file or selection needs a naming/organization cleanup pass.

## When to invoke
Trigger when asked to clean up or audit layer names, page structure, or file organization.

## Steps
1. Study the file's existing naming convention from 3–4 well-organized frames/components as the reference pattern (e.g. `Section/Element-role`).
2. Check that convention against the naming grammar below — confirm it's an internally consistent case style and modifier order (camelCase vs kebab-case, element+modifier vs modifier+element), not just three names that happened to repeat.
3. Walk the target selection and flag layers with default names (`Rectangle 47`, `Frame 12`, `Group 3`) or names that don't follow the reference convention.
4. Check page-level organization: are related frames grouped/ordered the way the rest of the file organizes similar content? Cross-check variant/state ordering against the grammar's alphabetical/sequential/hierarchical options.
5. Propose renamed values matching the convention — do not apply them without confirmation on a first pass.

## Guardrails — do not bend
- Never rename a layer referenced by a component property, variant, or an existing dev handoff note without flagging that dependency first.
- Don't invent a new naming convention when the file already has one — derive it from what's already there.
- **Exception**: if the file genuinely has no consistent convention (most layers are default-named, or existing names actively contradict each other), don't leave the audit empty-handed — propose the grammar below as the baseline convention and say so explicitly.

## Output
- Rename map: `Current name → Suggested name`.
- A note on any layers with cross-references that need extra care before renaming.
- If the grammar below was used as a fallback baseline (no existing convention found), say so.

## Reference: Naming Grammar
Source: Marta Conde, "Naming Components." Use this to judge whether a derived convention is internally consistent, or as the fallback baseline when a file has none.

**Four pillars:**
1. **Identifies elements** — what's being named: Component (`component` → `base component`) / Objects (`container` → `element`) / Property (size, state, direction, amount...) / Value (`variant` → `boolean`).
2. **Define structure** — modifier type (icon / punctuation / word-acronym) and position (element+modifier vs. modifier+element — pick one, hold it file-wide).
3. **Unify grammar** — one grammatical form per collection (verb past-participle `collapsed` / verb present `collapse` / adjective `collapsible` / noun), singular vs. plural (pick one), and a **case style**: camelCase (`iconBefore`), PascalCase (`IconBefore`), kebab-case (`icon-before`), snake_case (`icon_before`).
4. **Organize elements** — variant/state list order: alphabetical (a–z) / sequential (0–10, or default→hover→active) / hierarchical (primary→secondary; error→warning→info).

**Worked example** — `icon-button`: Type>Component / Word+Modifier+Element / Noun+Singular+lowercase+Hyphen / Alphabetical (sorts as button, close-button, **icon-button**).

**Component property vocabulary** (for naming variant properties, not just layers): Size, State (default/hover/active/focus/disabled/error/success), Feedback (info/warning/success/error), Axis (vertical/horizontal), Position, Theme (light/dark), Type (primary/secondary/tertiary/link/danger), Content, Compact, Amount. Check this list before inventing a property name — e.g. `Axis` is the conventional term for a horizontal/vertical switch, not a one-off `Layout` or `Direction`.
