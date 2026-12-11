# Signature visual (optional)

One image built from the site's own palette gives a flat page depth. Tie it to the brand: an abstract version of the product (a sauce swirl for a pizzeria, a wave for a beach hotel, a vinyl groove for music) beats generic silk or chrome, which is quickly becoming the new purple blob.

**CLAUDE** writes the prompt to `assets/visual-prompt.txt`:

> Abstract 3D render of [brand-related shape or material] in [60% color name + hex], soft studio light, [30% color + hex] in the shadows, one small highlight of [10% color + hex]. No text, no logos, no people. [16:9 desktop / 9:16 mobile]. Calm empty space on the [left] for a headline.

**USER** generates a few options with any image generator (or builds it in Spline or Blender), picks one, and saves it as `assets/hero-visual.avif` plus a mobile crop. If an image-generation tool is connected in this session, offer to run it after the user approves the prompt.

**CLAUDE** then:
- Reads the image and compares its colors with `design.md`. If it drifts but the user likes it, update the color tokens to match the image. Never leave two slightly different shades of one color.
- Places it in the hero and the Open Graph image only, with a scrim behind any text over it, and re-checks contrast.
- Ships it as AVIF/WebP, about 300 KB or less, with width and height set and `fetchpriority="high"`. A short muted loop (WebM + MP4, about 2 MB or less, with a poster) only if the brief calls for motion. Live 3D only via the React Three Fiber row in components.md.

If no image arrives, ship without it.
