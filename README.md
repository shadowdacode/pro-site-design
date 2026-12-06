# pro-site-design

**A Claude agent skill that makes AI-built websites look designed, not vibecoded.**

Most AI-made sites look the same because nobody makes design decisions: no real references, default fonts, default spacing, library defaults, purple gradients. This skill turns "make it look premium" into a fixed process. You decide the taste, Claude writes it down as rules, builds from those rules, and checks the result.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for Claude Code:

```bash
npx skills add shadowdacode/pro-site-design -g -a claude-code
```

Or copy it by hand:

```bash
git clone https://github.com/shadowdacode/pro-site-design
cp -r pro-site-design/skills/pro-site-design ~/.claude/skills/
```

On Windows (PowerShell), use `Copy-Item -Recurse pro-site-design\skills\pro-site-design $HOME\.claude\skills\` for the second line.

For the Claude app, zip the `skills/pro-site-design` folder and upload it as a skill.

## Quickstart

In Claude Code, inside your project:

```text
/pro-site-design landing page for a small beach hotel. Feel: calm, warm, editorial. Not: corporate.
```

What happens next:

1. Claude asks for anything missing from the brief: the one action visitors should take, the site type, and your real content.
2. You drop 8-12 reference screenshots into `design-refs/` (Awwwards, Minimal Gallery and the others the skill names). Claude can suggest candidates.
3. Claude writes `design.md`: colors (60/30/10 with contrast checks), type scale, spacing, radius, motion. You delete what isn't your taste.
4. For marketing sites only, Claude writes a prompt for one 3D image in your palette. You generate it.
5. Claude picks components by need from a lookup table, installs them with the shadcn CLI, and re-themes them to `design.md`.
6. Claude builds the hero first, then every other page and state: forms, empty and loading states, mobile nav, 404.
7. It runs an "AI tells" audit, then Playwright screenshots, Lighthouse and axe checks, and fixes the top issues (max 2 rounds).

## What's inside

| File | What it does |
|---|---|
| `skills/pro-site-design/SKILL.md` | The step-by-step process, with every step marked as yours or Claude's |
| `references/design-template.md` | Template for the `design.md` rules file |
| `references/components.md` | Need-to-library lookup: shadcn/ui, Motion Primitives, KokonutUI, Bklit, Watermelon UI, Magic UI, 21st.dev, Anime.js. Includes install commands, "don't use for" notes and free/paid info |
| `references/3d-visual.md` | How to make one palette-matched 3D visual (prompt template, color matching, delivery) |
| `references/ai-tells.md` | What to remove, what to make intentional, and what to add |

Each reference file is loaded only at the step that needs it, so the skill stays light on tokens.

## Principles

- **Decisions beat components.** Real content, references and a rules file matter more than any UI library.
- **The need picks the component, not the catalog.** Claude never browses component sites to shop for effects.
- **Nothing fake.** No invented testimonials, logos, screenshots, or CSS blobs pretending to be a 3D render.
- **Same quality, not a copy.** References give principles; the site is judged against your rules and your brief, not pixel-matched to someone else's.

## Requirements

Works best with a React + Tailwind CSS v4 + shadcn/ui project. The quality checks use Node.js (`npx playwright`, `npx lighthouse`, `npx @axe-core/cli`).

## Contributing

Issues and pull requests are welcome, especially new rows for `references/components.md` (with the install command and what *not* to use the library for) and new AI tells you keep seeing.

## License

[MIT](LICENSE)
