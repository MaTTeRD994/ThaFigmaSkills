# Social Media Post Creator

**Name:** Social Media Post Creator
**Description:** Builds on-brand social media post, story, or ad frames (Instagram, LinkedIn, X/Twitter) using our existing color tokens, type styles, and components — sized correctly per platform with safe margins applied. Run this whenever a social post or ad frame is needed instead of building one from scratch.

## When to invoke
Trigger when asked to build a social post, story, or ad frame for a platform (Instagram, LinkedIn, X/Twitter, etc.) using the connected brand/design system.

## Inputs it expects
- Target platform(s). If not specified, ask before proceeding — do not guess.
- Headline / message the post needs to communicate.
- Any required imagery, logo lockup, or CTA.

## Platform dimensions (use unless told otherwise)
- Instagram post: 1080x1080
- Instagram story: 1080x1920
- LinkedIn post: 1200x627
- X/Twitter post: 1600x900

## Steps
1. Pull primary/secondary color tokens, text styles, and logo/lockup components from the connected library — do not use raw hex values or freehand text styles.
2. Reuse existing components (buttons, badges, tags, logo lockups) wherever the post needs one instead of drawing new shapes.
3. Compose a headline (aim for 8 words or fewer), a supporting line, and a CTA if one was requested.
4. Apply the platform's safe-margin/padding token — do not eyeball spacing.
5. Produce 2–3 layout variants (image-led, text-led, quote-style) so there's a choice, not a single take.
6. Check legibility at thumbnail scale: flag any text that would be unreadable at small size instead of shipping it silently.

## Guardrails — do not bend
- Never introduce a color outside the bound token set.
- Never stretch, recolor, or reposition the logo outside its documented lockup rules.
- Do not fabricate stats, testimonials, or claims in placeholder copy — mark placeholder text clearly as placeholder.
- If referencing outside inspiration (e.g. via Mobbin), adapt the treatment — do not copy a layout one-to-one.

## Output
- New frame(s) named `Social/{Platform}/{Variant}`.
- Every fill, stroke, and text style bound to a token or existing style — no raw values.
- A short note listing which tokens/components were used, so it can be spot-checked quickly.
