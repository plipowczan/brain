---
title: "Impeccable"
date: 2026-05-28
enableToc: true
openToc: true
tags: ["tool", "ai", "design", "skills", "frontend", "claude-code", "open-source", "apache-2.0"]
type: tool
sources: ["_raw/processed/2026-05-28_pbakaus-impeccable.md", "_raw/processed/2026-11-22_How I prompt AI to build good looking demos.md", "_raw/processed/2026-12-02_Nutlopehallmark Anti-AI-slop design skill for Claude Code, Cursor, and Codex.md"]
agent-created: true
summary: "pbakaus/impeccable — a design-language skill (1 skill, 23 commands, 27 anti-pattern rules) that makes any AI coding harness better at frontend design; builds on Anthropic's frontend-design skill, Apache 2.0"
status-checked: 2026-11-13
project-status: active
repo: "https://github.com/pbakaus/impeccable"
---

# Impeccable

> [!success] Status check 2026-11-13 — active
> **Verdict:** Releases nearly every week: skill 4.6.0 (2026-10-15), 4.7.0 (10-19), 4.8.0 (10-26), 4.8.1 (11-08), 4.8.2 (11-09) and 4.9.0 (11-13), plus engine and Loop tags in the same week.
> **Last release:** Skill 4.9.0 (tag skill-v4.9.0) and CLI 4.9.0 (tag cli-v4.9.0), both 2026-11-13. npm 'impeccable' is at 4.9.0. · **last commit:** 2026-11-13 · **licence:** Apache-2.0, with NOTICE.md crediting Anthropic's frontend-design skill as its starting point.
> **Repo:** https://github.com/pbakaus/impeccable
> **Changed since this note:** Two major lines shipped since the note's 3.1.x era, 3.5-3.9 and then 4.0-4.9. Skill 4.0.0 (2026-07-22) was a redesign.

A design-language skill that makes your AI harness better at frontend design — *"the vocabulary you didn't know you needed."* Built by [Paul Bakaus](https://www.paulbakaus.com/) (@pbakaus), it extends [Anthropic's frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design) with deeper reference material, a shared command vocabulary, and a deterministic anti-slop linter.

## Links
### Description
- Repo: [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- Site / ready-to-use bundles: [impeccable.style](https://impeccable.style/)
- Package: [impeccable on npm](https://www.npmjs.com/package/impeccable)

### Download or use
Download the ZIP for your tool at [impeccable.style](https://impeccable.style/) and extract into your project, or copy from the repo's `dist/` per harness. Standalone CLI needs no install: `npx impeccable detect src/`.

## Reasoning for

The problem it solves: every model was trained on the same SaaS templates, so without guidance you get the same AI "tells" on every project — Inter for everything, purple-to-blue gradients, cards nested in cards, gray text on colored backgrounds, the rounded-square icon tile above every heading. Impeccable gives the agent a vocabulary and a set of guardrails to escape that generic aesthetic.

What it adds on top of a base design skill:

- **7 domain reference files**, loaded on every command alongside a brand-vs-product register that shifts the defaults:

  | Reference | Covers |
  |-----------|--------|
  | typography | Type systems, font pairing, modular scales, OpenType |
  | color-and-contrast | OKLCH, tinted neutrals, dark mode, accessibility |
  | spatial-design | Spacing systems, grids, visual hierarchy |
  | motion-design | Easing curves, staggering, reduced motion |
  | interaction-design | Forms, focus states, loading patterns |
  | responsive-design | Mobile-first, fluid design, container queries |
  | ux-writing | Button labels, error messages, empty states |

- **27 deterministic anti-pattern rules** + a 12-rule LLM critique pass. The deterministic rules run with no LLM and no API key (CLI or browser extension); each maps to specific guidance the skill teaches against.

**A second slop list, written into the prompt** (added 2026-11-22). Leon Lin puts a ban list into every demo prompt ([[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]]): eyebrow labels, monospace uppercase text, random serif fonts, beige, 01 / 02 / 03 counters, glowing orbs, shockwave rings popping out of everything, and em dashes. It overlaps with Impeccable on fonts and glows. Eyebrow labels, numbered counters, beige and em dashes are clichés I had not seen named here. The two work at different points: his list stops the model from producing the clichés, Impeccable's detector finds the ones that got through anyway. His [[Cook]] skill ships the list as part of its rules.

**A third list, with tiers** (added 2026-12-02). [[Hallmark]] (Together AI, MIT) names Impeccable as one of its inspirations and lints for its own set of tells in a real browser at eight widths: an eyebrow label above every heading, tracked-capital labels, one coloured word in a headline, a page of empty frames or nothing but photographs, a hero that misses its screen, an email sign-up at the end of every page, a form that says thanks without sending anything. Eyebrow labels and uppercase labels are now on both Leon Lin's list and Hallmark's, though not among the Impeccable rules described in this note. Two things it does that Impeccable doesn't: its rules come in tiers (a **Floor** that never ships, **Reflex** gates a build may overrule if it writes down why, **Finish** checks that never block), and its redesign mode records every link, field and handler before a restyle and fails if one goes missing.

## 🧩 Features

- **23 commands** under `/impeccable`, a shared design vocabulary with the agent. Workflow: `teach` / `document` / `extract` (set up the design system) → `shape` → `craft` → `critique` / `audit` → `polish`. Tone/adjustment verbs: `bolder`, `quieter`, `distill`, `animate`, `colorize`, `typeset`, `layout`, `delight`, `overdrive`, `harden`, `onboard`, `clarify`, `adapt`, `optimize`, `live`. `pin <command>` creates standalone shortcuts (e.g. `/audit`).
- **Standalone CLI** — `npx impeccable detect` scans a directory, HTML file, or URL (Puppeteer); `--fast --json` for regex-only output. Catches 24 issues across AI slop (side-tab borders, purple gradients, bounce easing, dark glows) and general quality (line length, cramped padding, small touch targets, skipped headings).
- **Explicit anti-patterns**: no overused fonts (Arial, Inter, system defaults); no gray text on colored backgrounds; no pure black/gray (always tint); no everything-in-cards or nested cards; no bounce/elastic easing.
- **Broad harness support**: Cursor, [[Claude Code]], OpenCode, Pi, Gemini CLI, Codex CLI, VS Code Copilot, Kiro, Trae, Rovo Dev, Qoder.

## Alternatives considered
- [[Open Design]], [[UX RULER]] — sibling open-source design/UX skills for agents
- [[DESIGN MD Spec]] / [[Awesome Design MD]] — the DESIGN.md persistent design-system approach
- [[UX Pilot]] — generative UI/wireframe platform (different layer: generation vs. design-language guardrails)
- Anthropic's original `frontend-design` skill — Impeccable's starting point
- [[Hallmark]] — a design skill inspired partly by Impeccable: 50 material themes, a browser lint at eight widths, tiered gates, a fresh-context reviewer, and a redesign mode that proves the wiring survived

## Resources
- License: Apache 2.0 — builds on Anthropic's frontend-design skill (see NOTICE.md for attribution)
- Hub note: [[AI UX Design Tools]]
- Skill ecosystem: [[Agent Skills]]
- Follow @pbakaus on Twitter for release notes and lint-rule highlights
- [[Extending Claude Code — Tools for Its Blind Spots]] — compiled article featuring this tool
- [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]] — narrower sibling: Benji Taylor's skill just for animated landing-page product demos
- [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] — a prompt-level slop ban list and reference-first prompting for visual builds

---
Template: [[templates/tool]]
