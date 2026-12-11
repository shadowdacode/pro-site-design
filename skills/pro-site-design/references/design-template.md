# design.md template

Fill every line with concrete values from the chosen direction and the reference screenshots. No vague words ("modern", "clean") without numbers behind them.

```md
# Design rules

## Feel
3 words + what it must not feel like.

## Color (60/30/10)
- 60% base: background and surfaces. Match the reference's base; don't default to cream or pure white.
- 30% secondary: text, section bands, cards (hex + where used).
- 10% accent: ONLY primary buttons, links and key highlights (hex + hover shade).
- Semantic: success / warning / error (hex).
- Dark mode values, only if the brief asks for dark mode.
- Every text/background pair passes WCAG AA: 4.5:1 body text, 3:1 large text and UI parts.

## Type
- Display font + body font (max 2 families) and why they fit the feel. Look beyond the defaults: Google Fonts and Fontshare are free. Marketing sites need a display font with personality; apps may use a neutral sans on purpose.
- Scale in px for h1 / h2 / h3 / body / small, with weights and line-heights.
- Body text `max-width: 65ch`.

## Spacing & layout
- Base unit 4 or 8 px. Allowed steps (e.g. 4 8 12 16 24 32 48 64 96 128).
- Container max width. Section vertical padding (desktop / mobile).

## Shape & depth
- Border radius per element type (one system).
- Borders or shadows: one main approach, at most one shadow style.

## Motion
- UI transitions 150-250 ms, one easing curve.
- What animates on scroll (if anything) and what never moves. Content must be visible with reduced motion.

## Icons & imagery
- One icon set, one stroke width and size.
- Photo style (real, cropping, tone).

## Signature visual (only if step 3 runs)
Material, colors (hex), where it appears.

## Don'ts
- Items from ai-tells.md that apply to this site.
```

## Color checks

- 60/30/10 is about visual weight, not exact pixel counts.
- The accent means "act here". If everything is accent, nothing is.
- Grayscale test (optional): screenshot the page with `html { filter: grayscale(1) }` added. The hierarchy should still read; with color back, the accent should point at the primary action.
