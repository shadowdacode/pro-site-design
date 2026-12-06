# AI-tells audit

Some "tells" are real, some are normal conventions that only look generic as defaults, and some are things that are missing. Treat each group differently. Never remove a convention that helps users just because it appears on a list.

## Remove (almost always reads as AI)

- Purple-on-black default palette, harsh or rainbow gradients, neon or random pastel palettes.
- Radial glow orbs, dot-grid filler backgrounds, glassmorphism everywhere.
- Sparkle icons, emojis used as icons or bullets, bouncing animated arrows.
- Colored left-border stripe on cards, fake terminal windows (unless it's a developer tool).
- Copy tics: em dashes everywhere, "It's not X, it's Y", "Unlock / Elevate / Seamless / Supercharge".
- Fake testimonials, fake client logos, fake stats. Never ship these: they're deceptive and can be illegal. Use real ones or none.

## Make intentional (fine when chosen, generic as defaults)

- Inter / Geist / Space Grotesk: fine for body text. Pair with a display font that has personality, or choose them on purpose.
- Lucide icons: fine. Keep one size and stroke, or use a set that matches the feel.
- Drop shadows and soft radius: use the single shadow and radius system from `design.md`.
- 3 feature cards in a row, bento grids: only when the content really is 3 equal items. Otherwise vary the layout.
- Checkmark bullets, 3 pricing tiers: fine if there really are 3 plans. Highlight one.
- Hover animations: keep hover and focus states (they show what's clickable), but make them subtle and fast.
- Pure white background: prefer a tinted neutral unless the reference is stark.
- 3D renders: only in the site's palette and tied to the brand.

## Add (the absence is the tell)

- Real product screenshots or a short demo video instead of abstract illustrations.
- Loading states and skeleton loaders for anything that fetches data.
- Empty states and error states with helpful copy.
- Terms and Privacy pages (required if any data is collected, including email).
- A designed 404 page that matches the site and links back home.
