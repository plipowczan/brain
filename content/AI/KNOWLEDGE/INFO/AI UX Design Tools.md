---
title: "AI UX Design Tools"
date: 2026-05-09
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "ux", "design", "product"]
type: knowledge-note
agent-created: true
sources: ["_raw/processed/2026-11-22_How I prompt AI to build good looking demos.md", "_raw/processed/2026-12-02_Nutlopehallmark Anti-AI-slop design skill for Claude Code, Cursor, and Codex.md", "_raw/processed/2026-12-04_designlang.md", "_raw/processed/2026-12-06_juliobszskills An agent skill that builds award-caliber websites from one line.md", "_raw/processed/2026-12-06_JCodesMoreai-website-cloner-template Clone any website with one command using AI coding agents.md", "_outputs/answers/2026-12-07_skills-for-company-website-design-and-copy.md", "_raw/processed/2026-12-07_2026-12-07-research-website-copywriting-ai-seo.md", "_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
summary: "Hub for AI-driven UX/product design tools — methodology skills (UX RULER) and generative design platforms (UX Pilot)"
agent-reviewed: 2026-12-07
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
- **Google Stitch** (no note yet; [stitch.withgoogle.com](https://stitch.withgoogle.com/)) — Google's output-first design canvas, the home of the [[DESIGN MD Spec|DESIGN.md]] format. Plain language in, interactive hi-fi prototypes out ("vibe design": you describe the business goal, not the screens). It has an infinite canvas, real-time voice critique, an agent manager for exploring several ideas in parallel, DESIGN.md for extracting a design system, and a Stitch MCP server for developer workflows. This is Google's own description, from its July 2026 guide ([[Generative Media Startup Technical Guide (Google Cloud)]]); no note here records using Stitch.

## 🧩 Feature comparison

| | UX RULER | UX Pilot |
|---|---|---|
| Type | Skill / methodology | SaaS platform |
| Input | Brief / repo / idea | Sketch / PRD / prompt |
| Output | Decisions + files in repo (`PRODUCT.md`, `ROADMAP.md`, ADRs) | Wireframe / hi-fi screen / code |
| Phase | Strategy → Need → Plan | Wireframe → Hi-fi → Hand-off |
| Open source | Yes (GitHub) | No (freemium) |
| Integration | Claude Code / Codex / repo | Figma / GitHub sync |

## 🏢 For my own company sites (PLSoft, Qamera AI)

*Added 2026-12-07 from a `/b:qa` answer on which skills to use for my company website.*

**Design.** The chain I actually run is [[UX RULER]] → [[UI UX Pro Max]] → [[Impeccable]] ([[Extending Claude Code — Tools for Its Blind Spots]]): audience and value first, then a design-system base, then the anti-slop guardrail. If I take only one skill, it's Impeccable, because it covers both building and auditing. The brand gets locked in a `DESIGN.md` ([[DESIGN MD Spec]], examples in [[Awesome Design MD]]).

My judgement on the untried options, from their READMEs:

- **[[PLSoft]]** (consulting, trust and conversion over motion): [[Hallmark]] fits better than [[Awwwards Skill]], because it builds the page around its job and ends on that action. For a redesign of a site that works, its wiring check (every link, field and handler recorded before, missing ones fail the run) is the feature I'd want.
- **[[Qamera AI]]** (SaaS product): [[UI UX Pro Max]]'s SaaS patterns plus [[Impeccable]] fit the Next.js + shadcn stack.
- `/jury` from [[Awwwards Skill]] is useful on its own to score the current site, or a competitor's, before and after a redesign.

**Copy is outside these tools.** No note in the vault covers a skill built for website marketing copy (headlines, value proposition, service pages). The pieces I have:

- Microcopy only: Impeccable's `ux-writing` reference (buttons, errors, empty states).
- Guardrails: [[Awwwards Skill]] flags placeholder copy and AI-copy tells and lists anything invented; [[Hallmark]] invents no facts and asks for real material.
- A method, researched for social posts, not web copy: voice rules from my own writing, a five-line brief with one thing only I know, a substitution audit, and formulas such as AIDA kept invisible ([[Writing Social Media Posts with AI — What Actually Drives Virality]]).
- My brand voice files live in [[agentic-ai-private]]; no marketing skill of my own exists yet ([[Marketing Agent Research]]).
- SEO/GEO side: [[Claude SEO]], [[Spec-driven SEO and GEO]].

**Update 2026-12-07: the copy tools now have a map.** The website-copywriting research ([[Writing Website Copy — Research Overview]], item #28; the workflow around it in [[Writing Website Copy with AI — Workflow, Voice, Anti-Slop]]) read the copy skills from their own files. The list above stays as it was; this is what fills the gap:

- **Drafting:** coreyhaines31/marketingskills (MIT, about 64.9k stars; v2.14.47, released 2026-12-06 and read on 2026-12-07). Its copywriting skill (2.3.6) declines unsupported claims, names the evidence that would unlock them and marks gaps as `[NEED: ...]` instead of inventing stats, which is the behaviour to want. Next to it: product-marketing (2.2.3) for the context file, copy-editing (2.2.4) and cro (2.0.6). The vendor runs a conversion agency, so it has a commercial interest.
- **Review:** Anthropic's Marketing plugin (1.2.0), whose `/brand-review` always flags superlatives without evidence, comparative claims, missing disclaimers and unattributed testimonials. It can't tell whether a qualified claim is true. Its draft-content command fills proof with placeholders, which is why the gate below exists. Tribe AI's Brand Voice plugin (1.1.0) enforces a voice guide.
- **De-slop:** pin humanizer at 3.x. Upstream 4.0.0 now tells the model to add "a specific detail you know to be true" where text is generic, which invites invented facts; the installed 3.0.0 forbids it. Claude SEO's `content_humanize.py` only swaps phrases ([[Claude SEO]]).
- **Publish gate:** grep the built HTML for placeholder proof before anything goes live: brackets, `Lorem`, `Jane Doe`, `Client Name`, `Your Company`, `XX%`, `4.9/5`, "industry leaders", and the Polish `Imię Nazwisko`, `Twoja firma`. Every number, client name, logo, quote and result needs a proof ID with permission.

## 📖 Further reading

- [[Agent Skills]] — broader context of agent skills, where UX RULER lives
- [[UI UX Pro Max]] — related tool generating design system + reasoning rules
- [[Awesome Agent Skills]] — curated list where skills like UX RULER are indexed
- [[Spec-driven SEO and GEO]] — related pattern: methodology recorded as files in the repo
- [[Writing Website Copy — Research Overview]] — the 2026-12-07 research on website copy; the copy-tool map is item #28
- [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]] — a narrow design skill: animated product demos with a record-and-check loop
- [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] — reference-first prompting for visual builds, the method behind Cook

---
Template: [[templates/knowledge_note_info]]
