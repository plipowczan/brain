---
title: "AI UX Design Tools"
date: 2026-05-09
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "ux", "design", "product"]
type: knowledge-note
agent-created: true
sources: ["_raw/processed/2026-11-22_How I prompt AI to build good looking demos.md", "_raw/processed/2026-12-02_Nutlopehallmark Anti-AI-slop design skill for Claude Code, Cursor, and Codex.md", "_raw/processed/2026-12-04_designlang.md", "_raw/processed/2026-12-06_juliobszskills An agent skill that builds award-caliber websites from one line.md", "_raw/processed/2026-12-06_JCodesMoreai-website-cloner-template Clone any website with one command using AI coding agents.md"]
summary: "Hub for AI-driven UX/product design tools — methodology skills (UX RULER) and generative design platforms (UX Pilot)"
---

# AI UX Design Tools

## 🗒️ Description

A landscape of AI tools that support product design — from **methodology** (skills that teach the agent how to drive the product process from mission to measurable value) to **generative platforms** (which generate wireframes and hi-fi UI in seconds).

Two different paradigms, complementary:
- **Process-first**: the agent walks you through decisions (audience → need → metric → validation) before you touch Figma. Example: [[UX RULER]].
- **Output-first**: the agent generates ready screens from a prompt / PRD / sketch. Example: [[UX Pilot]].

In practice the sensible stack is: **UX RULER** for decisions and product memory (`PRODUCT.md`, `ROADMAP.md`) + **UX Pilot** for quick visualization of selected hypotheses.

## 🔗 Links

- [[UX RULER]] — open-source UX skill for agents (Claude Code, Codex), process from mission to metric, decisions recorded in the repo
- [[UX Pilot]] — AI wireframe and hi-fi UI generator, Figma and code export
- [[Open Design]] — local-first OSS alternative to Claude Design: 31 design skills, 72+ design systems, 16 CLI agents, HTML/PDF/PPTX/MP4 export, BYOK
- [[UI UX Pro Max]] — Claude Code design system skill (v2.0 Design System Generator)
- [[Impeccable]] — design-language skill (1 skill, 23 commands, anti-slop linter) that hardens any AI harness against generic AI design; extends Anthropic's frontend-design
- [[Hallmark]] — Together AI's design skill (MIT): deals 3 of 50 material themes, builds the page around its job, lints it in a real browser against named AI tells, and lets a fresh-context reviewer decide; tiered gates (Floor, Reflex, Finish) and a redesign mode that keeps the wiring
- [[Cook]] — Leon Lin's skill for visual builds that must match reference images (3D worlds in code, films, launch videos): a numeric bar, a time floor, zero-context critics, stills before the final render
- [[designlang]] — reads a live site's design system into tokens and verifies AI-made UI against a brand file (MIT CLI)
- [[Awwwards Skill]] — juliobsz's `/awwwards` (MIT): one line in, a concept-led site out (three scored concepts, `DESIGN.md`, GSAP/Lenis/WebGL), looped on real-browser screenshots and a blind critic until every rubric category reaches 8/10; `/jury` scores any site like an Awwwards jury
- [[AI Website Cloner Template]] — starting from an existing site instead of a prompt: a Next.js + shadcn template whose `/clone-website` skill rebuilds a live site as editable code and proves it with matched screenshots (migrations, lost source code)

## 🧩 Feature comparison

| | UX RULER | UX Pilot |
|---|---|---|
| Type | Skill / methodology | SaaS platform |
| Input | Brief / repo / idea | Sketch / PRD / prompt |
| Output | Decisions + files in repo (`PRODUCT.md`, `ROADMAP.md`, ADRs) | Wireframe / hi-fi screen / code |
| Phase | Strategy → Need → Plan | Wireframe → Hi-fi → Hand-off |
| Open source | Yes (GitHub) | No (freemium) |
| Integration | Claude Code / Codex / repo | Figma / GitHub sync |

## 📖 Further reading

- [[Agent Skills]] — broader context of agent skills, where UX RULER lives
- [[UI UX Pro Max]] — related tool generating design system + reasoning rules
- [[Awesome Agent Skills]] — curated list where skills like UX RULER are indexed
- [[Spec-driven SEO and GEO]] — related pattern: methodology recorded as files in the repo
- [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]] — a narrow design skill: animated product demos with a record-and-check loop
- [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] — reference-first prompting for visual builds, the method behind Cook

---
Template: [[templates/knowledge_note_info]]
