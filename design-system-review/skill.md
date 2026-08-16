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
7. Assign each finding a severity: blocker / high / medium / low.

## Guardrails — do not bend
- Audit first. Do not auto-fix anything on the first pass — report findings, then only apply fixes after they're confirmed.
- Do not flag documented technical debt as a new issue.
- Do not invent contrast numbers, spacing values, or token names — read them from the file.

## Output
- Inline verdict table: `Area | Verdict (pass/fail) | Note`.
- A saved audit note (markdown) so results can be compared across runs over time.
