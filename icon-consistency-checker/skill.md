# Icon Consistency Checker

**Name:** Icon Consistency Checker
**Description:** Audits icon usage across a frame or set of frames — flags detached, freehand, or mismatched-size icons and suggests the correct library instance. Run this whenever icons need a consistency pass.

## When to invoke
Trigger when asked to audit or clean up icon usage across a frame or set of frames.

## Steps
1. Identify every icon instance in the selection; classify as: library component instance, detached/overridden instance, or raw vector/freehand shape.
2. For library instances: confirm size and stroke-weight match the variant used elsewhere in the same context (e.g. all nav icons should share size and weight).
3. For detached or freehand icons: flag them, and where a clear library equivalent exists, suggest swapping to the real component instance.
4. Check icon-to-text alignment and spacing against the spacing scale rather than eyeballed values.

## Guardrails — do not bend
- Don't auto-swap a detached icon for a library one without confirming — a detachment is sometimes intentional (a custom one-off mark).
- Don't flag genuinely custom/brand icons that were never meant to be in the shared library.

## Output
- Findings table: `Location | Current state | Issue | Suggested fix`.
