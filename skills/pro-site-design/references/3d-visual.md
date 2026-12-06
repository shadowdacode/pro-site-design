# Signature 3D visual

One 3D render built from the site's own palette (flowing silk, liquid metal, glass, clay) gives a flat palette depth. Make exactly one visual system and reuse it; don't scatter random 3D objects.

## Pick the material from the feel

- Calm, luxury, hospitality: silk or fabric folds, soft studio light.
- Tech, product: liquid metal or chrome, sharper highlights.
- Clean, health, finance: frosted glass, light refraction.
- Playful, food, kids: soft clay or rubber, rounded shapes.
- Best of all: an abstract version of the product itself (a sauce swirl for a pizzeria, a wave for a beach hotel, a vinyl groove for music).

## Prompt template (write to `assets/3d-prompt.txt`)

> Abstract 3D render of [material] in [60% color name + hex], soft folds catching studio light, [30% color + hex] in the shadows, one small highlight of [10% color + hex]. Smooth gradients, high detail, no text, no logos, no people. [16:9 for the desktop hero / 9:16 for mobile]. Leave calm empty space on the [left] for a headline.

Ask for 4 or more options and a separate mobile crop. The user picks.

Other ways to make it: Spline (set material colors to the exact hexes, then export a still, a video or an embed), or Blender / React Three Fiber with drei for full control.

## Color match

- Palette first: put the exact hexes in the prompt, then eyedrop the render and compare.
- Image first: if a render looks great but drifts in hue, extract its colors and update `design.md` so the UI matches. Never leave two slightly different teals.

## Placement

The hero (beside or behind the headline), at most one section transition, and the Open Graph image. Not on every section. Over text, add a solid or gradient scrim and re-check contrast.

## Delivery

- Default: an AVIF/WebP still, about 300 KB or less at hero size, with width and height set and `fetchpriority="high"`.
- Motion: a short muted loop (WebM plus MP4, about 2 MB or less, `autoplay muted loop playsinline`, with a poster image), paused under `prefers-reduced-motion`.
- Live WebGL or a Spline embed only when interaction is the point. Lazy-load it and keep the still as a fallback.

## Trap

A generic purple or rainbow glossy blob unrelated to the brand is itself an AI tell. If no file arrives from the user, ship without the visual. Never draw a CSS blob in its place.
