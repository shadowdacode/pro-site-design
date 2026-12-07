# Components lookup

Last checked: 2026-12-06. Assumes the current shadcn stack: Tailwind CSS v4 (theme as CSS variables), React 19, and the `motion` package (formerly `framer-motion`). If the project uses Tailwind v3 or `framer-motion`, adapt the installed code before re-theming.

## Rules

1. **Need picks the component, not the catalog.** Look up the section's need below. If no row matches, use plain shadcn/ui.
2. **At most one library per need**, and at most ONE showpiece effect per page.
3. **One animation engine per project.** Default: `motion`. Use Anime.js only for something Motion can't do well (SVG morphing, text splitting, complex timelines). Use GSAP only for heavy scroll pinning. Never install two or three of them.
4. **One primitive base.** New shadcn projects use Base UI; some third-party components import Radix. Check imports with `view` before adding, and keep the project on one base where possible.
5. **Read before installing.** Run `npx shadcn@latest view @registry/item` and read the code. 21st.dev is community-uploaded, so this check is mandatory there.
6. **Free only by default.** Don't use Pro or paid components unless the user says they have a license.
7. **Re-theme everything** to `design.md`. Shipping library defaults is an AI tell.
8. **Never browse these websites to shop.** Search through the CLI instead: `npx shadcn@latest search @magicui -q "marquee"`. The CLI adds known registries to `components.json` automatically.

## Lookup table

| Need | Library | Install | Don't use for | Free? |
|---|---|---|---|---|
| Base UI: buttons, inputs, forms, dialogs, menus, tabs, tables | shadcn/ui | `npx shadcn@latest add button card dialog` | — | Yes |
| Subtle motion: text reveal, fade in on scroll, animated numbers, animated tabs | Motion Primitives | `npx shadcn@latest add @motion-primitives/<item>` | Big hero effects | Free core; Pro is paid |
| AI chat or agent screens: prompt input, model picker, tool calls, citations, loading | KokonutUI | `npx shadcn@latest add @kokonutui/<item>` | Marketing heroes; quirky buttons on serious sites | 121 free; Pro is paid |
| Charts and data: area, bar, line, funnel, sankey, gauge, heatmap | Bklit | `npx shadcn@latest add @bklit/<item>` | Decorative fake charts | Yes (MIT) |
| Dashboard layouts, page sections, templates to start from | Watermelon UI | `npx shadcn@latest add @watermelon/<item>` | Final design without re-theming | Yes |
| One showpiece effect on a marketing page: marquee, number ticker, subtle border beam | Magic UI | `npx shadcn@latest add @magicui/<item>` | Apps; more than one effect per page | Free core; Pro is paid |
| Anything not above, searched in one place | 21st.dev | `npx shadcn@latest add https://21st.dev/r/<author>/<item>` | Installing without reading the code | Mostly free |
| Live, interactive 3D: a product you can rotate, a scene that reacts to scroll | React Three Fiber + drei | `npm i three @react-three/fiber @react-three/drei` (fiber v9+ for React 19, v8 for React 18; match the major) | Decorative heroes (use a still image from 3d-visual.md); pages that must load fast on mobile | Yes (MIT) |
| Timelines, SVG morph, text splitting, scroll sequences (only if Motion can't) | Anime.js v4 | `npm i animejs`, then import only the modules you need | Simple hover or fade effects | Yes |
| Glow, beams, sparkles, spotlight effects | Aceternity UI (`@aceternity`) | Only if the user explicitly asks | Default use; these effects are now AI tells | Free core; Pro is paid |
| Apps that need a full styled kit instead of shadcn | Mantine or MUI | Follow the library docs | Mixing with shadcn in one project | Yes |

**3D note:** use React Three Fiber only when interaction is the point. Read the official R3F and drei docs only for the feature being built, never the whole repo. Lazy-load the `<Canvas>`, keep a still image as the fallback, and pause animation under `prefers-reduced-motion`.

## After installing

- Replace hard-coded colors, radii, shadows and fonts with the `design.md` tokens.
- Delete demo text and placeholder data.
- Check the component at 375 px and with keyboard only.
- Respect `prefers-reduced-motion`, and animate only `transform` and `opacity`.
