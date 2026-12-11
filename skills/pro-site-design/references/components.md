# Components lookup

Last checked: 2026-12-11. Every registry below was confirmed to resolve with `npx shadcn@latest search`. Assumes Tailwind CSS v4 (theme as CSS variables), React 19 and the `motion` package (formerly `framer-motion`). On Tailwind v3 or `framer-motion`, adapt the installed code before using it.

## Rules

1. **The need picks the component, not the catalog.** Find the section's need below. If no row matches, use plain shadcn/ui.
2. **One library per need**, and at most ONE showpiece effect per page.
3. **One animation engine per project.** Default: `motion`. Anime.js only for what Motion does badly (SVG morphing, text splitting, long timelines). Never install two.
4. **One primitive base.** New shadcn projects use Base UI; some third-party components import Radix. Check imports with `view` before adding.
5. **Read before installing:** `npx shadcn@latest view @registry/item`. Mandatory for 21st.dev, which is community-uploaded.
6. **Free only**, unless the user says they have a license.
7. **Use the theme tokens.** Replace hard-coded colors, radii, shadows and fonts with the `@theme` variables. Shipping library defaults is an AI tell.
8. **Search with the CLI, never by browsing the websites:** `npx shadcn@latest search @magicui -q "marquee"`. If a namespace isn't found, install from the item's registry URL shown in its docs.

## Lookup table

| Need | Site type | Library | Install | Don't use for |
|---|---|---|---|---|
| Core UI: buttons, inputs, forms, dialogs, menus, tabs, tables | all | shadcn/ui | `npx shadcn@latest add button dialog` | — |
| Subtle motion: text reveal, fade in, animated numbers, tabs | all | Motion Primitives | `npx shadcn@latest add @motion-primitives/<item>` | Big hero effects |
| AI chat or agent UI: prompt input, model picker, tool calls, citations | ai-product | KokonutUI | `npx shadcn@latest add @kokonutui/<item>` | Marketing heroes |
| Charts and data: area, bar, line, funnel, sankey, gauge, heatmap | app, ai-product | Bklit | `npx shadcn@latest add @bklit/<item>` | Decorative fake charts |
| Dashboard layouts, page sections, starting templates | app | Watermelon UI | `npx shadcn@latest add @watermelon/<item>` | Shipping without the theme tokens |
| One showpiece effect: marquee, number ticker, subtle border beam | marketing | Magic UI | `npx shadcn@latest add @magicui/<item>` | Apps; more than one effect per page |
| Anything not above | all | 21st.dev | `npx shadcn@latest add https://21st.dev/r/<author>/<item>` | Installing without reading the code |
| Live, interactive 3D: a product you rotate, a scene that reacts to scroll | marketing | React Three Fiber + drei | `npm i three @react-three/fiber @react-three/drei` (fiber v9+ for React 19, v8 for React 18) | Decorative heroes; use a still image |
| SVG morph, text splitting, long timelines (only if Motion can't) | all | Anime.js v4 | `npm i animejs`, import only the modules you need | Simple hover or fade |

## After installing

- Delete demo text and placeholder data.
- Check the component at 375 px and with keyboard only.
- Respect `prefers-reduced-motion`. Animate only `transform` and `opacity`.
- 3D: lazy-load the `<Canvas>`, keep a still image as fallback, and read only the R3F/drei docs for the feature being built.
