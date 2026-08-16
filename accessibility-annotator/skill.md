# Accessibility Annotator (Reading Order, Landmarks, Alt Text)

**Name:** Accessibility Annotator
**Description:** Annotates a frame with screen-reader reading order, landmark regions, and alt-text suggestions — the accessibility items beyond tab order. Run this whenever a frame needs a full accessibility handoff pass, or to cross-check reading order against an existing tab-order annotation.

## When to invoke
Trigger when asked to prep a frame for accessibility handoff covering reading order, landmarks, or alt text.

## Steps
1. **Reading order:** walk the frame in the order a screen reader would announce it (typically top-to-bottom, left-to-right within the visual hierarchy) and add small numbered badges labeled "Reading Order," placed outside the frame content itself — matching the tab-order skill's badge style.
2. **Landmarks:** identify the structural regions (header/nav, main, aside, footer) and annotate each region's boundary with its landmark role.
3. **Alt text:** for every image/icon that conveys meaning, add an annotation with a suggested alt text string. For purely decorative images, annotate as "decorative — no alt text needed" so it reads as an intentional choice, not a miss.
4. If a tab-order annotation already exists on this frame, cross-check reading order against it and flag any mismatch — the two should usually agree.

## Guardrails — do not bend
- Never guess alt text for content-bearing images without enough context to be accurate — flag it "needs input" rather than inventing a plausible-sounding but wrong description.
- Keep every annotation outside the actual design content so it can't be mistaken for real UI.

## Output
- Annotated frame with reading-order badges, landmark boundaries, and alt-text notes.
- A flat list of open items that need designer input (uncertain alt text, reading-order/tab-order mismatches).
