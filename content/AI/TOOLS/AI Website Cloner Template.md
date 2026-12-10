---
title: "AI Website Cloner Template"
date: 2026-12-06
enableToc: true
openToc: true
tags: ["tool", "ai", "agent-skills", "claude-code", "coding-agents", "frontend", "nextjs", "web-scraping", "migration", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-06_JCodesMoreai-website-cloner-template Clone any website with one command using AI coding agents.md", "https://github.com/JCodesMore/ai-website-cloner-template (stars, read 2026-12-06)"]
agent-created: true
summary: "JCodesMore/ai-website-cloner-template (MIT) — a Next.js 16 + shadcn/ui + Tailwind v4 starter whose /clone-website skill maps, inspects, rebuilds and screenshot-compares a live site into an editable app; for migrations and lost source code"
repo: "https://github.com/JCodesMore/ai-website-cloner-template"
---

# AI Website Cloner Template

🗒️ [ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) is a [[Next.js]] project template with one agent skill, `/clone-website`. Give your coding agent a URL and it recreates the site as a clean, editable Next.js app: real assets and fonts, working interactions, routes mapped from the source. The README recommends [[Claude Code]] with Opus 5.5 and also supports Codex, [[Grok Build|Cursor]] and [[OpenCode]]. MIT licence, 40.8k stars on 2026-12-06.

## Links

### Description

🧩 **How `/clone-website` works** — four steps:

1. **Map** — map source URLs to local routes, and keep any work already in the project.
2. **Observe** — inspect desktop and mobile pages, extract real assets and fonts, and exercise alternate states.
3. **Build** — implement editable components and working interactions, handing independent sections to subagents when useful.
4. **Compare** — screenshot source and local pages at matched sizes and states, fix visible differences, run the production check.

Framer pages and animated sites get their own inspection guidance (responsive variants, media, sticky scenes, scroll- and time-driven motion). Direct HTTP or asset tools do the extraction where they can; browser comparisons judge appearance and behaviour. The deliverables are the route mapping, run instructions, comparison screenshots and a list of remaining gaps.

**Stack:** Next.js 16 (App Router, React 19, strict TypeScript), [[shadcn-ui]] on **Base UI** primitives, [[Tailwind CSS]] v4 with oklch design tokens, Lucide icons (replaced by the site's own SVGs during cloning).

**Layout:** per-site code in `src/components/sites/<site>/`, assets in `public/sites/<site>/`, and the evidence in `docs/research/<site>/` (page brief, asset map, inspection notes) and `docs/design-references/` (screenshots).

**One skill for every agent.** The canonical skill lives in `.agents/skills/clone-website/`, which Codex, Cursor and OpenCode read directly. Claude Code gets a thin command bridge, `.claude/commands/clone-website.md`, so `/clone-website` works without a duplicate skill. `AGENTS.md` is the single source of instructions and `CLAUDE.md` imports it, the same arrangement as this vault.

**Use cases it names:** moving a site you own off WordPress, Webflow or Squarespace; recovering a live site whose repo or developer is gone; learning how production sites build their layouts and motion.

**Not for:** phishing or impersonation, passing off someone's design, logos or copy as your own, or sites whose terms forbid scraping or reproduction. The README carries a sponsor banner for a residential-proxy service.

### Download or use

Node.js 24+ and a coding agent with browser access. The README suggests letting the agent do the setup:

```text
Set up https://github.com/JCodesMore/ai-website-cloner-template
as a standalone project in a new folder on my computer.
Ask me where to put it. Clone the repository, remove its origin remote,
install dependencies, and run npm run check.
```

Then, in Claude Code or Cursor:

```text
/clone-website https://example.com
```

`npm run check` runs lint, typecheck and build; `docker compose up app --build` or `up dev` (port 3001) runs it in Docker.

## Reasoning for

The use case that matters to me is **client migrations** at [[PLSoft]]: a small business on WordPress or Webflow that wants a Next.js site it owns. A faithful rebuild as editable components is the expensive first step, and this template turns it into a supervised agent run with screenshots as proof. It fits my stack exactly ([[Next.js]] + [[shadcn-ui]] + [[Tailwind CSS]]).

- **Pair it with a design source.** Clone the structure, then point the agent at a `DESIGN.md` ([[Awesome Design MD]], [[DESIGN MD Spec]]) or the tokens [[designlang]] reads from the same site, to restyle without losing the wiring.
- **The compare step is the valuable part.** Matched-size screenshots of source and rebuild are the same "show me, don't tell me" check that [[Hallmark]] and the [[Awwwards Skill]] run on new designs.
- **Only for sites the client owns, or for learning.** The README says so, and so would any contract I sign.

Not tried yet; I don't know how far the rebuild gets on a heavily animated site.

## Alternatives considered

- [[designlang]] — extracts a site's design tokens and checks AI-made UI against them; no rebuild
- [[Awesome Design MD]] — ready `DESIGN.md` files of real brands; you build the pages yourself
- [[Firecrawl]] — scrapes content and pages for agents; no code reconstruction
- [[v0]] / [[Lovable]] — generate a new app from a prompt rather than from an existing site
- [[AI-Driven Design System Migration (PushBased)]] — the large-scale, in-house version of an AI-run migration

## Resources

- 🔗 Repo: https://github.com/JCodesMore/ai-website-cloner-template
- 🎥 Demo: https://youtu.be/O669pVZ_qr0
- 📖 Related: [[AI UX Design Tools]] · [[AI Tools Map]] · [[Agent Skills]]

---
Template: [[templates/tool]]
