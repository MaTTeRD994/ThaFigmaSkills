# i18n / Localization Stress Test

**Name:** i18n / Localization Stress Test
**Description:** Stress tests a design against text expansion and RTL mirroring using realistic per-language expansion patterns, flagging containers and elements that would break — does not resize containers to "fix" it silently. Run this whenever a design needs a localization readiness check.

## When to invoke
Trigger when asked to check how a design holds up under translation — text expansion or right-to-left layouts.

## Steps
1. Classify each text node by role (label, button, heading, body).
2. Apply a realistic length-expansion factor per role (labels/buttons commonly expand 30–50% for languages like German or Finnish; headings less so) and substitute plausible expanded copy, not generic longer filler.
3. Flag any container that would truncate, wrap awkwardly, or break its layout under the expanded copy.
4. If RTL is in scope: mirror the layout (icon/text order, alignment, directional icons like arrows) and flag any element that wouldn't auto-mirror correctly (a logo, a chart, a directional icon baked into an image).

## Guardrails — do not bend
- Use plausible real-world expansion patterns, not arbitrary longer Lorem Ipsum — same "real extremes" principle as the copy stress-test skill.
- Don't silently resize containers to make expanded text fit — flag the overflow as a finding first.

## Output
- Findings table: `Element | Language/direction scenario | Issue | Suggested fix`.
