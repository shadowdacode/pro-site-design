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

It picks a mode (new site, redesign, or small change), then for a new site:

1. **Brief and copy:** Claude asks for the goal, site type and your real content, then writes `content.md` with the actual page copy for you to approve.
2. **References:** you pick 1-3 sites you like (it suggests galleries for your site type); Claude screenshots them.
3. **Design rules:** Claude proposes 2 different directions, you pick one, and it becomes `design.md` plus theme tokens in your CSS.
4. **Components:** picked by need from a short, tested lookup table and installed with the shadcn CLI.
5. **Build:** hero first, checked, then every page and state (forms, empty and loading states, mobile nav, 404).
6. **Checks:** production build, Playwright screenshots, Lighthouse and axe.
7. **Review:** an "AI tells" audit and up to 2 fix rounds, then a report of what passed and what's left.

## What's inside

| File | What it does |
|---|---|
| `skills/pro-site-design/SKILL.md` | The process, with every step marked as yours or Claude's |
| `references/design-template.md` | Template for the `design.md` rules file |
| `references/components.md` | Need-to-library lookup (shadcn/ui, Motion Primitives, KokonutUI, Bklit, Watermelon UI, Magic UI, 21st.dev, React Three Fiber, Anime.js), each confirmed to install via the shadcn CLI |
| `references/3d-visual.md` | Optional brand image in your palette (marketing sites only) |
| `references/ai-tells.md` | What to remove, what to make intentional, and what to add |

Each reference file loads only at the step that needs it, so the skill stays light on tokens.

## Principles

- **Decisions beat components.** Real copy, references and a rules file matter more than any UI library.
- **The need picks the component, not the catalog.** Claude never browses component sites to shop for effects.
- **Nothing fake.** No invented copy, testimonials, logos, screenshots or legal text.
- **Same quality, not a copy.** References give principles; if a page could pass for the reference, it gets changed.

## Requirements

Works best with a React + Tailwind CSS v4 + shadcn/ui project. The quality checks use Node.js (`npx playwright`, `npx lighthouse`, `npx @axe-core/cli`).

## Contributing

Issues and pull requests are welcome, especially new rows for `references/components.md` (with the install command and what *not* to use the library for) and new AI tells you keep seeing.

## License

[MIT](LICENSE)
