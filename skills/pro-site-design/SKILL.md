---
name: pro-site-design
description: Build or redesign a website so it looks intentionally designed, not AI-generic. Runs a fixed process (brief, references, design.md rules, optional palette-matched 3D visual, need-based components, AI-tells audit, quality checks). Use when the user runs /pro-site-design or asks to make a site look premium, professional, "Awwwards level" or "less vibecoded".
---

# Pro site design

AI sites look the same because nobody makes decisions: no real content, no references, default fonts, default spacing, library defaults. This skill forces those decisions into files, then builds from them and checks the result.

**Ownership.** This skill owns the process. If a separate taste skill (such as design-taste-frontend) is installed, use it for judgment calls inside steps 2 and 6. When anything conflicts, the user-approved `design.md` wins.

**Roles.** Every step is tagged USER (needs the person) or CLAUDE (you do it). When a USER step's output is missing, ask once in one message, then continue without it and say what that costs. Never fake a USER output: no invented screenshots, testimonials, logos, photos, or a CSS blob pretending to be a 3D render.

**Terms.** An *AI tell* is a design choice that makes a site look like default AI output (purple gradients, glow orbs, sparkle icons, filler bento grids). *Re-theme* means replacing a component's colors, radius, font and spacing with the values in `design.md`.

## 0. Brief (CLAUDE asks, USER answers)

Ask for anything missing, in one message:
- What the site is, who it's for, and the ONE action a visitor should take.
- Site type: `marketing` (landing, portfolio, business), `app` (dashboard, tool, platform) or `ai-product` (chat or agent UI). The type decides which component rows apply and whether step 3 runs.
- Real content: logo, photos, product screenshots, copy. Real content beats decoration.
- 3 words for the feel, and 1 thing it must NOT feel like.

## 1. References (USER provides, CLAUDE can suggest)

Folder: `design-refs/` in the project. One primary reference that sets the feel, plus at most 2 secondary ones for specific parts. 8 to 12 screenshots named by role, e.g. `01-primary-hero.png`, `02-primary-mobile.png`, `05-footer-from-B.png`.

Where to look:
- Whole sites: Awwwards (Sites of the Day, Nominees), Minimal Gallery, Scrolltide (a gallery of animated site designs that come with ready prompts).
- Single parts: Navbar Gallery (menus), Footer Design (footers), The 404s (error pages).

Pick references from the same category as the site. If you can browse, propose 3 to 5 candidates and let the user choose; taste is theirs. Take principles (layout, rhythm, type, color), never logos, text, photos or illustrations. Skip award-site problems: scroll-jacking, hidden navigation, slow loading.

## 2. Rules file `design.md` (CLAUDE drafts, USER approves)

Read every screenshot and write measurable rules using this skill's `references/design-template.md`. Show it to the user and let them delete what isn't their taste before any code is written.

## 3. Signature visual (optional)

Run only when the site type is `marketing` and the feel words fit (calm, luxury, bold, playful...). Skip it for `app` and `ai-product` unless the user asks. A 3D hero on every site becomes the next AI tell.

CLAUDE: follow this skill's `references/3d-visual.md` and write the prompt to `assets/3d-prompt.txt`.
USER: generates the image and saves it as `assets/hero-3d.avif` (or `.webp`). If an image-generation tool is connected in this session, offer to run it after the user approves the prompt.

## 4. Components (CLAUDE)

Load this skill's `references/components.md` now, not before. For each section, look up the need, pick at most one library, read the code with `npx shadcn@latest view`, install it, then re-theme it to `design.md`. Never browse the catalog websites to shop for components. If no row matches the need, use plain shadcn/ui.

## 5. Build (CLAUDE)

Keep the build prompt short and point at files:

> Read `design.md` and everything in `design-refs/`. Build [page] for [purpose and audience]. Use `01-primary-*` for overall layout and feel, the other files only for the parts their names say, and `assets/hero-3d.*` if it exists. Use only the colors, fonts, radii and shadows in `design.md`. Content is in `content.md`.

Order: hero and nav first, then check (step 8). Then list EVERY remaining screen and state and build each one to the same rules: inner pages, forms with validation and error states, empty, loading and success states, mobile nav, footer, 404. A polished hero with generic inner pages still reads as AI.

## 6. AI-tells audit (CLAUDE)

Run this skill's `references/ai-tells.md` against the build: remove, make intentional, and add.

## 7. Quality floor (CLAUDE, with real commands)

With the dev server running (adjust the URL):
- Screenshots: `npx playwright screenshot --full-page --viewport-size "375, 812" http://localhost:3000 shots/mobile.png`, then the same at `"768, 1024"` and `"1440, 900"`. The first time, run `npx playwright install chromium`.
- Performance, accessibility and SEO: `npx lighthouse http://localhost:3000 --output html --output-path shots/lighthouse.html`. Targets: 90+ on mobile for performance, accessibility and SEO.
- Accessibility details: `npx @axe-core/cli http://localhost:3000`, and fix every serious or critical issue. If it won't launch, use Lighthouse's accessibility report instead.
- Manual: keyboard-only pass (visible focus, logical order), contrast of text over images and over the 3D visual, tap targets at least 44 px, nothing overflowing at 375 px.
- Basics: title, meta description, Open Graph image, favicon, Terms and Privacy links if any data is collected.

## 8. Visual check (CLAUDE, max 2 rounds)

1. Look at the screenshots from step 7.
2. Judge against `design.md`, the brief's feel words, and the overall feel of the primary reference. Don't chase pixel matches: the goal is the same quality, not a copy.
3. Fix the 3 biggest problems, then re-shoot. Stop after 2 rounds.
4. If the user shared their past sites, put the new hero next to them. If it reads as the same template, change the layout or type before finishing.

**Done** when: it follows `design.md`, matches the brief's feel, has nothing from the Remove list, passes the step 7 checks, and every screen from step 5 has been built. Report what passed, what's left, and which USER inputs were missing.
