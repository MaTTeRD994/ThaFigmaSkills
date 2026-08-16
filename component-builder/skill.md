# Component Builder

**Name:** Component Builder
**Description:** Builds a new component, or a new variant of an existing one, by first studying sibling components' naming, auto-layout, and variable-binding conventions so the result matches the design system instead of inventing its own pattern. Run this whenever a net-new component or component variant is requested.

## When to invoke
Trigger when asked to build a new component, or a new variant of an existing component, inside the connected design system file.

## Steps
1. Before creating anything, find 2–3 existing components from the same grouping (e.g. other form elements, other nav elements) and study: naming convention, layer structure, auto-layout settings, variant/boolean/instance-swap property structure, and which variables are bound where.
2. Propose the new component's variant matrix (states × sizes × emphases) and confirm it before building — do not guess a matrix that doesn't match the file's existing pattern.
3. Check whether a close match already exists. If one does, propose extending/reusing it instead of creating a duplicate.
4. Build using auto-layout with spacing/padding tokens matching sibling components — never a raw pixel value where a token exists.
5. Bind every fill, stroke, and text style to the matching token/style — never a raw hex, raw px, or freehand text style.
6. Name the component and its layers per the file's existing naming convention (e.g. `Component/Variant=Primary, Size=Small, State=Default`).
7. Register properties (variant, boolean, instance-swap) matching how sibling components expose theirs.

## Guardrails — do not bend
- Never hardcode a color, radius, spacing, or type value where a bound token exists for it.
- Never create a second component that duplicates an existing one under a new name.
- If a required state (hover, focus, disabled, error, loading) is missing from the request, ask before skipping it rather than silently omitting it.
- Do not invent a new naming convention — match what's already there.

## Output
- The new component with its full variant set.
- A short property → token mapping table so the binding can be spot-checked.
- A one-line note on which existing component(s) were used as the naming/structure reference.
