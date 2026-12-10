---
title: "Hallmark"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "design", "frontend", "skills", "agent-skills", "claude-code", "codex", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-02_Nutlopehallmark Anti-AI-slop design skill for Claude Code, Cursor, and Codex.md", "_raw/processed/2026-12-06_juliobszskills An agent skill that builds award-caliber websites from one line.md"]
agent-created: true
summary: "Nutlope/hallmark (Together AI, MIT) — a design skill for Claude Code, Codex, Cursor and OpenCode: deals 3 of 50 'material' themes, builds the page around its job, lints it in a real browser at 8 widths against named AI tells, a fresh-context reviewer has the last word; gates in three tiers (Floor, Reflex, Finish)"
repo: "https://github.com/Nutlope/hallmark"
homepage: "https://www.usehallmark.com/"
---

# Hallmark

🗒️ [Nutlope/hallmark](https://github.com/Nutlope/hallmark) is a design skill for [[Claude Code]], Codex, [[Grok Build|Cursor]] and OpenCode whose tagline is that it "refuses to look AI-generated". It is made by Together AI and licensed MIT. It holds a hard floor of rules, picks a visual theme, builds the page around what the visitor came to do, then checks the result in a real browser against the tells that make a page read as machine-made. A reviewer with a fresh context gets the last word.

It names [[Impeccable]], Anthropic's frontend-design skill, [[Open Design]], Kami, taste-skill, huashu-design, [[UI UX Pro Max]], Emil Kowalski's skills and Vercel's Web Interface Guidelines as its inspirations.

## Links

### Description

🧩 **The tells it lints for** (from the README):

- an eyebrow label above every heading
- tracked-capital labels
- one coloured word in a headline
- a page of empty frames, or nothing but photographs
- a hero that misses its screen
- an email sign-up at the end of every page
- a form that says thanks without sending anything

**Three tiers of gates:**

| Tier | What it covers | Can it be overruled? |
|---|---|---|
| **Floor** | contrast, focus states, reduced motion, invented facts, a broken phone layout | never ships |
| **Reflex** | the defaults a model falls into | yes, if the build gives a reason on the record |
| **Finish** | craft details | never blocks a ship |

**How a build runs:**

1. Pre-flight reads the project (fonts, palette, framework, a locked `design.md`) and asks once for real material: photos, screenshots, real numbers. Nothing is invented.
2. `scripts/theme.mjs deal` offers three themes that fit the prompt; `draw` deals the page's anatomy from its job (a booking page books, a shop sells, a newsletter subscribes, and the page ends on that action).
3. The hero is built alone, rendered and reviewed cold before the rest of the page exists.
4. `scripts/sloplint.mjs --render` checks the page at eight widths, then a subagent reviews it with fresh eyes.

Each page is self-contained HTML and CSS, with the decisions it took stamped in its first CSS comment.

**Themes.** Fifty of them, each a "material" (paper, type, colour, surfaces, its own components and texture) in one file of at most 8 KB, with a picture of a finished page. A theme never says what a page contains or in what order, so two prompts in one theme give two different pages. Saying **custom** drops the themes and keeps only the floor, the gates and a short direction file.

**Redesign and audit.** Hallmark never touches an existing design unless you name it:

```
/hallmark redesign ./src/app
/hallmark audit ./index.html
```

A redesign keeps the content and the wiring. `sloplint --before` records every link, field, handler and heading first, `sloplint --kept` fails the redesign if one went missing, and the handoff is a side-by-side before and after. "Keep the layout" gives a restyle, "polish" fixes only the tells.

**Photos.** A library of 755 openly licensed photos from Wikimedia Commons (CC0, public domain, CC BY, CC BY-SA), each credited on the page. It deliberately avoids Unsplash, Pexels and Pixabay, whose terms, the README says, bar AI tools from picking their images. It can also capture screenshots of your own product from a URL, dev server or app.

### Download or use

```bash
npx skills add nutlope/hallmark -g
```

`-g` installs for every project ([[Vercel Skills]]); add `--agent claude-code` (or `codex`, `opencode`, `cursor`, `github-copilot`) for one harness only. As a Claude Code plugin: `/plugin marketplace add nutlope/hallmark`, then `/plugin install hallmark@hallmark` (invoked as `/hallmark:hallmark`). Needs Node 18+. The browser checks also need `npm i -g puppeteer-core` and Chrome; without them only the static checks run. From a clone, `install-hook.mjs` adds an edit-time Floor check to Claude Code, and `node skills/hallmark/scripts/sloplint.mjs <file-or-dir> --render` lints any page.

## Reasoning for

My design chain today is [[UX RULER]] → [[UI UX Pro Max]] → [[Impeccable]] ([[Extending Claude Code — Tools for Its Blind Spots]]). Hallmark overlaps most with Impeccable, and three things in it are new to me:

- **Tiers instead of one rule list.** A Reflex gate can be overruled if the build writes down why. That is more honest than a linter that either blocks everything or gets switched off.
- **A redesign that proves it kept the wiring.** Recording every link, field and handler before a restyle and failing if one disappeared is a check I would want on any AI redesign of a working page.
- **The cold reviewer as a rule.** The hero is reviewed before the rest exists, and a fresh-context subagent has the last word. It is the same idea as the goldfish in [[Elephant-Goldfish Model (EGM)]] and the zero-context critics in [[Cook]].

Not tried yet. The tells list is the vendor's; the README gives no numbers on how often the lint catches them.

## Alternatives considered

- [[Impeccable]] — 23 commands and a deterministic anti-slop detector; Hallmark credits it as an inspiration
- [[UI UX Pro Max]] — a design-system generator from a local database of styles, palettes and fonts
- [[Open Design]] — a design-agent workspace rather than a skill
- [[Cook]] — for visual builds that must match reference images
- [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]] — narrower: animated product demos
- [[Awwwards Skill]] *(added 2026-12-06)* — the closest rival: also a fresh critic and real-browser checks, but it starts from **three scored concepts** instead of a theme deal, builds a whole motion-led site (GSAP, Lenis, WebGL), and loops until every rubric category scores 8/10. Its `/jury` scores any existing site on the Awwwards criteria, with a screenshot or measurement behind every number.

## Resources

- 🔗 Repo: https://github.com/Nutlope/hallmark · site and all 50 themes: https://www.usehallmark.com/
- 📖 Related: [[AI UX Design Tools]] · [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] (a prompt-level slop ban list that overlaps on eyebrow labels and uppercase text) · [[AI Tools Map]]

---
Template: [[templates/tool]]
