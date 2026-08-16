# Dev Handoff Spec Generator

**Name:** Dev Handoff Spec Generator
**Description:** Produces a literal redline/spec sheet for a frame — spacing, sizing, radius, typography, and the token name behind each value, plus component/variant usage — for developers without Figma Inspect access. Run this whenever a frame is ready to hand off.

## When to invoke
Trigger when asked to produce a spec or redline document for a frame going to developers, or as a supplement to Figma's own Inspect panel.

## Steps
1. For the selected frame, extract every spacing, sizing, radius, and typography value along with the token name it's bound to — not just the raw resolved number.
2. Lay out redline-style callouts (spacing between key elements, padding within containers, component sizing) directly on or around a copy of the frame.
3. List every component instance used with its variant/state and the props applied.
4. Cross-reference any raw (unbound) values found during extraction — these should already have been caught by a Design System Review pass, but flag them here too since this document may be the developer's only fixed source of truth.

## Guardrails — do not bend
- Always show the token name alongside the resolved value — a raw number with no token is exactly what gets hardcoded in code and drifts later.
- Don't generate a spec for a frame that failed a Design System Review audit without noting the outstanding issues at the top of the document.

## Output
- A duplicate, annotated frame with redline callouts.
- Companion table: `Element | Property | Value | Token`.
