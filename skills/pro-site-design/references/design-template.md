# design.md template

Fill every line with concrete values taken from the reference screenshots. No vague words ("modern", "clean") without numbers behind them.

```md
# Design rules

## Feel
3 words + what it must not feel like.

## Color (60/30/10)
- 60% base: background and surfaces. Usually a tinted neutral (e.g. #F6F3EE), not pure #FFF unless the reference is stark white.
- 30% secondary: text, section bands, cards (hex + where used).
- 10% accent: ONLY primary buttons, links and key highlights (hex + hover shade).
- Semantic: success / warning / error (hex).
- Every text/background pair passes WCAG AA: 4.5:1 for body text, 3:1 for large text and UI parts.

## Signature visual (if step 3 runs)
Material, colors (hex), where it appears.

## Type
- Display font + body font (max 2 families), and why they fit the feel.
- Scale in px for h1 / h2 / h3 / body / small, with weights and line-heights.
- Body line length 60-75 characters.

## Spacing & layout
- Base unit 4 or 8 px. Allowed steps (e.g. 4 8 12 16 24 32 48 64 96 128).
- Container max width. Section vertical padding (desktop / mobile).

## Shape & depth
- Border radius per element type (one system, not random).
- Borders or shadows: pick one main approach, and at most one shadow style.

## Motion
- UI transitions 150-250 ms, one easing curve.
- What animates on scroll (if anything) and what never moves.

## Icons & imagery
- One icon set, one stroke width and size.
- Photo style (real, cropping, tone).

## Don'ts
- Items from ai-tells.md that apply to this site.
```

## Color checks

- 60/30/10 is about visual weight, not exact pixel counts.
- The accent means "act here". If everything is accent, nothing is.
- Grayscale test: in a grayscale screenshot the hierarchy should still read. With color back, the accent should point at the primary action.
