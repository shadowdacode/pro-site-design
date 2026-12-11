---
name: pro-site-design
description: Make a website look intentionally designed instead of AI-generic. Use for /pro-site-design, or when the user wants a landing page, portfolio, product or app site that looks premium or professional, says their site "looks generic", "looks like a template", "looks vibecoded" or "looks AI-made", or asks to redesign or polish a site's look.
---

# Pro site design

AI sites look the same because nobody makes decisions: no real copy, no references, default fonts, default spacing, library defaults. This skill forces those decisions into two files, `content.md` and `design.md`, builds from them, and checks the result.

**Stack.** Written for React + Tailwind CSS v4 + shadcn/ui. On any other stack, still do steps 0-3 and 5-7, skip the component lookup in step 4, and build plain components from `design.md`.

**Roles.** USER steps need the person; CLAUDE steps you do. If a USER output is missing, ask once in one message, then continue without it and say what that costs. Never fake a USER output: no invented copy, testimonials, logos, photos, stats or legal text, and no CSS blob pretending to be an image.

## Pick the mode first

- **New site:** run every step.
- **Redesign:** first screenshot the current site (step 6 commands) and read its existing theme, Tailwind config and components. Keep its stack, content and anything the user likes. Then run steps 0-7, changing only what the brief asks for.
- **Small change** (one section or component): skip steps 0-2 and use the existing `design.md` (or the site's current styles). Build the change, then run steps 6-7 on that page only.

## 0. Brief and copy (CLAUDE asks, USER answers, CLAUDE writes)

Ask in one message for what's missing:
- What the site is, who it's for, and the ONE action a visitor should take.
- Site type: `marketing` (landing, portfolio, business), `app` (dashboard, tool, platform) or `ai-product` (chat or agent UI).
- Real content: logo, photos, product screenshots, copy.
- 3 words for the feel, and 1 thing it must NOT feel like.
- Optional: links to their past sites (used for the sameness check in step 7).

Then write `content.md`: the brief, the page list, and each page's sections with real headlines, body copy and calls to action. Mark anything you had to draft as `[DRAFT]`. Get the user's OK before designing. Copy decides layout, not the other way round.

## 1. References (USER picks, CLAUDE captures)

Ask the user for 1 primary site and up to 2 secondary sites (URLs). Suggest galleries by site type:
- `marketing`: Awwwards (awwwards.com), Land-book (land-book.com), Minimal Gallery (minimal.gallery)
- `app` / `ai-product`: SaaSpo (saaspo.com). Take structure from SaaS sites, not their style; that's where the generic SaaS look comes from.
- Single parts: Navbar Gallery (navbar.gallery), Footer Design (footer.design)

Capture 3 to 5 viewport screenshots into `design-refs/`, named `primary-hero.png`, `primary-mobile.png`, `alt1-footer.png` and so on:
`npx playwright screenshot --viewport-size "1440, 900" <url> design-refs/primary-hero.png`
Take principles (layout, rhythm, type, color), never logos, text, photos or illustrations. Skip award-site problems: scroll-jacking, hidden navigation, slow loading.

## 2. Design rules (CLAUDE proposes, USER picks)

1. Read the screenshots and propose **2 distinct directions** in a few lines each: font pair, palette (hex), layout idea, one signature detail. They must differ from each other and from a straight copy of the primary reference.
2. Once the user picks one, write `design.md` with this skill's `references/design-template.md`.
3. Write the tokens into the theme once: colors, fonts, radius and shadow as CSS variables in the Tailwind v4 `@theme` block of the global CSS. Every component uses these tokens; never hard-code a hex or px value that `design.md` defines.

## 3. Signature visual (optional)

Only for `marketing` sites whose feel words fit, or when the user asks. Follow this skill's `references/3d-visual.md`. Skip it for `app` and `ai-product`.

## 4. Components (CLAUDE)

Load this skill's `references/components.md` now, not before. If there's no `components.json`, run `npx shadcn@latest init` first. For each section: find the need in the table, pick at most one library for that need, read the code with `npx shadcn@latest view`, install it, and make sure it uses the theme tokens. If no row matches, use plain shadcn/ui.

## 5. Build (CLAUDE)

1. Read `content.md`, `design.md` and `design-refs/`. Use the primary reference for overall layout and feel, and the others only for the parts their file names say.
2. Build the hero and navigation, then run step 6 screenshots and step 7 on them before going further.
3. List every remaining page and state, and build each to the same rules: inner pages, forms with validation and error states, empty, loading and success states, mobile navigation, footer, 404.
4. Legal pages: if the site collects any data, add Terms and Privacy links to placeholder pages and tell the user they need real policy text. Never write legal text.
5. Dark mode only if the brief asks for it; then define dark values for every color token.

## 6. Screenshots and quality checks (CLAUDE)

Build for production first: `npm run build`, then serve it (`npm run start` or `npm run preview`). Lighthouse numbers from a dev server are meaningless.
- **Screenshots:** viewport shots, not full-page, at `"375, 812"` and `"1440, 900"` for the home page, one inner page, a form and the 404. The first time, run `npx playwright install chromium`. If content fades in on scroll, it will be blank in screenshots: capture with a short Playwright script using `reducedMotion: 'reduce'`, and make sure the site shows content under reduced motion.
- **Lighthouse:** `npx lighthouse <url> --output html --output-path shots/lighthouse.html`. Targets: 90+ on mobile for performance, accessibility and SEO.
- **Accessibility:** `npx @axe-core/cli <url>` and fix every serious or critical issue. If it won't launch, use Lighthouse's accessibility report instead.
- **Manual:** keyboard-only pass (visible focus, logical order), text contrast over images, tap targets of at least 44 px, nothing overflowing at 375 px. Basics: title, meta description, Open Graph image, favicon.

## 7. Review and fix (CLAUDE, max 2 rounds)

1. Look at the screenshots. Judge them against `design.md`, the feel words and the primary reference's level of quality. Same quality, not a copy: if a page could pass for the reference, change it.
2. Run this skill's `references/ai-tells.md` audit.
3. If the user shared past sites, compare. If the new hero reads as the same template, change the layout or type.
4. Fix the 3 biggest problems, re-shoot, repeat once. Stop after 2 rounds even if targets aren't met.

**Report:** what passed, what's still below target and why, which USER inputs were missing, and any `[DRAFT]` copy or placeholder legal pages the user must replace.
