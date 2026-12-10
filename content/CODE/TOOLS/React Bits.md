---
title: "React Bits"
date: 2026-12-06
enableToc: true
openToc: true
tags: ["tool", "frontend", "react", "components", "animation", "ui", "tailwind", "mcp", "source-available"]
type: tool
sources: ["_raw/processed/2026-12-06_DavidHDevreact-bits The largest open-source library of animated, interactive, and customizable React & Next.js components.md", "_raw/processed/2026-12-06_React Bits — Free Animated React Components.md", "https://github.com/DavidHDev/react-bits/blob/main/LICENSE.md (licence, read 2026-12-06)"]
agent-created: true
summary: "DavidHDev/react-bits (MIT + Commons Clause) — 215+ free animated React components and backgrounds in JS/TS × CSS/Tailwind, installed as source through the shadcn CLI or MCP so agents can add them; five free asset tools and a paid Pro tier"
repo: "https://github.com/DavidHDev/react-bits"
homepage: "https://reactbits.dev/"
---

# React Bits

🗒️ [React Bits](https://reactbits.dev/) by David Haz is a library of **animated, interactive [[React]] components and backgrounds**: text effects, cursor and hover effects, cards, carousels, galleries, buttons, toggles and full-section shader backgrounds. Every component has a live demo with controls and comes in four versions: JavaScript or TypeScript, styled with CSS or [[Tailwind CSS]]. Like [[shadcn-ui]], it gives you the source, not a package: the CLI copies the component into your project and nothing else is installed.

The site showed **53.6K GitHub stars** on 2026-12-06 and calls itself React's fastest-growing component library on GitHub (its own claim). There are official ports for Vue (Vue Bits), Svelte and Solid.

## Links

### Description

🧩 **What's in the free library** (README table, 2026-12-06):

| Category | Count | What's in it |
|---|---:|---|
| Text Animations | 33 | split text, typewriters, rotating words, scroll reveals |
| Animations | 38 | cursor effects, hover interactions, borders, image effects |
| Components | 48 | cards, navigation, carousels, galleries |
| Micro | 34 | buttons, toggles, indicators |
| Backgrounds | 63 | gradients, particles, grids, shader effects for whole sections |

The README says "215+" (its table adds up to 216) and the landing page says "220+". I keep both: the count moves as components are added.

**Agent use.** React Bits is a registry for the shadcn CLI, so any agent with the shadcn MCP server ([[Claude Code]], [[Grok Build|Cursor]], Codex, VS Code, Antigravity) can find and add components. Add the registry to `components.json`:

```json
{
  "registries": {
    "@react-bits": "https://reactbits.dev/r/{name}.json"
  }
}
```

then connect the client, e.g. `npx shadcn@latest mcp init --client claude`, and ask for what you need. The docs also give ready-made prompts per component.

**Five free browser tools** ([reactbits.dev/tools](https://reactbits.dev/tools)):

- **Background Studio** — tune any animated background from a preset; export code, a high-resolution image or a looping MP4/WebM
- **Center Stage** — turn a screenshot or recording into a product shot on phones, laptops and browsers (3D tilt, depth of field, shadows); exports 4K image, 4K video, GIF or a link
- **Shape Magic** — design a logo mark and give it a 3D material (chrome, glass, neon); exports SVG, PNG, favicons, video or React
- **Texture Lab** — 160 one-click styles and 75+ stackable effects (ASCII, halftone, glass, glitch) on photos, video or the camera
- **Sound Lab** — 200 interface and video sounds, tunable, installed with one command or downloaded as WAV, MP3 or OGG

Some Texture Lab effects and Shape Magic materials are adapted from Paper Shaders (Apache 2.0) and Shaders.com (MIT), with third-party notices in the repo.

**React Bits Pro** (paid once, lifetime updates, delivered as source): 255 animated components, 400 page sections (heroes, pricing, FAQs, footers), 300 app UI blocks (dashboards, tables, AI chat, auth), 18 multi-page [[Next.js]] templates and an "Agent Kit" of 35 agent skills that promise to give Claude Code, Cursor and Copilot "real design taste". A free template and agent skill are available without checkout. Prices are not in either source.

**Licence: MIT + Commons Clause** (LICENSE.md, read 2026-12-06; the README doesn't state it). You may use the components in commercial products, but not sell, sublicense or redistribute the components themselves. The tools and sounds may not be resold or offered as a hosted service. Exports (code, images) can go into a commercial product, not be sold on their own. That makes it **source-available, not open source** in the OSI sense.

### Download or use

```bash
# shadcn CLI: suffix picks the flavour (JS|TS, then CSS|TW)
npx shadcn@latest add @react-bits/SplitText-TS-TW

# or jsrepo
npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW
```

The CLI writes the file into a Vite, Next.js, Astro or Remix project (`components/Aurora.tsx` for the Aurora background). No wrapper library, no runtime dependency. You can also copy the files by hand from a component's Code tab.

## Reasoning for

My frontends are [[Next.js]] + [[shadcn-ui]] + [[Tailwind CSS]] ([[Qamera AI]], the [[Value Builders]] MVP track), so React Bits drops into the stack I already use with no new dependency. Where it helps:

- **One signature moment on a landing page** — an animated hero background or a text reveal is exactly what an agent builds badly from scratch and React Bits has ready.
- **Agents pick components themselves** through the shadcn MCP, the same registry mechanism shadcn uses for its own components, so there is nothing React Bits-specific to configure in the agent.
- **Launch assets** — Center Stage and Background Studio cover product shots and looping hero videos for a post or a demo without a design tool.

What I would check before shipping: the Commons Clause rules out repackaging the components as a kit of my own (fine for client sites and products). I'd also look at each animated background's weight and its reduced-motion behaviour on a phone; that is my own caution, the sources don't discuss performance.

## Alternatives considered

- [[21st MCP]] — 12,000+ React/Tailwind components behind a hosted MCP, with paid AI generation of new ones; React Bits is smaller, animation-focused and works through the free shadcn MCP
- [[shadcn-ui]] — the plain, accessible base layer; React Bits adds the motion on top through the same CLI
- [[Awwwards Skill]] — builds custom motion with GSAP, Lenis and WebGL per site instead of picking ready components
- [[v0]] / [[Lovable]] — generate the whole UI from a prompt rather than adding hand-made effects

## Resources

- 🔗 Site and docs: https://reactbits.dev/ · installation: https://reactbits.dev/get-started/installation · MCP guide: https://reactbits.dev/get-started/mcp
- 🔗 Repo: https://github.com/DavidHDev/react-bits · licence: https://github.com/DavidHDev/react-bits/blob/main/LICENSE.md
- 🔗 Pro: https://pro.reactbits.dev/
- 📖 Related: [[AI UX Design Tools]] · [[React]] · [[Tailwind CSS]]

---
Template: [[templates/tool]]
