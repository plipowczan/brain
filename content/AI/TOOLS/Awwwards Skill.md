---
title: "Awwwards Skill"
date: 2026-12-06
enableToc: true
openToc: true
tags: ["tool", "ai", "design", "frontend", "web-design", "animation", "agent-skills", "skills", "claude-code", "codex", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-06_juliobszskills An agent skill that builds award-caliber websites from one line.md", "https://github.com/juliobsz/skills (licence and stars, read 2026-12-06)"]
agent-created: true
summary: "juliobsz/skills (MIT) — /awwwards turns a one-line brief into a concept-led site (DESIGN.md, GSAP, Lenis, WebGL) and loops on real-browser screenshots and a blind critic until every rubric category reaches 8/10; /jury scores any site like an Awwwards jury"
repo: "https://github.com/juliobsz/skills"
---

# Awwwards Skill

🗒️ [juliobsz/skills](https://github.com/juliobsz/skills) holds two agent skills. **`/awwwards`** builds a website from a single line ("make me a portfolio, my name is Julio"), acting as creative director, designer and creative developer at once, and hands back a site it has already checked in a real browser. **`/jury`** scores any website the way an [Awwwards](https://www.awwwards.com/) jury would. The quality bar is Awwwards Site of the Day, though nothing has to be submitted anywhere. MIT licence, 1.8k stars on 2026-12-06. The skills are not affiliated with Awwwards.

## Links

### Description

🧩 **How `/awwwards` runs:**

| Phase | What happens |
|---|---|
| **Brief** | Infers who the site is for, its audience and its job; missing facts become written assumptions, not a questionnaire |
| **Concept** | Three concepts from different territories (your name, your craft's materials, your place, how you work, a formal system), scored on originality and fit; the winner becomes a one-line idea with one signature moment |
| **Art direction** | Palette by role, a type pairing from a curated free-font library, grid, rhythm and motion language, written to `DESIGN.md`; a "genericness test" kills anything an average model would have produced |
| **Build** | Semantic HTML that looks finished with motion off, then reveals, page transitions, a loader tied to real loading, and the signature moment |
| **QA loop** | Production build, a crawling audit (SEO, metadata, accessibility, weight, placeholder copy, AI-copy tells), real-browser screenshots (desktop, mobile, reduced motion, mid-transition), LCP and CLS on a throttled phone, axe, keyboard tabbing. A fresh critic subagent that never saw the plan scores the site; the agent fixes until every category reaches **8/10** |
| **Ship** | OG image, favicon, sitemap, robots, then deploy to Vercel, Netlify or Cloudflare only after you confirm |

**Stack.** [[Next.js]] (App Router) by default and for anything with app features; **Astro** for content-only showcases where motion is the product (about 75 KB of JS against about 250 KB); your own stack inside an existing project. All three use **GSAP** (every plugin is free now), **Lenis** for smooth scroll and **OGL** for WebGL, driven by a framework-agnostic motion engine shipped as documented code: one clock, effects reverted on navigation, transitions running while the next page loads, content visible without JavaScript or with reduced motion.

**Rules it won't break:** one idea and one signature moment, everything else quiet; every frame works as a still poster before motion; the native cursor stays; reduced motion gets a complete, calm site; phones get a composed layout, not a shrunken one; no fake awards, logos or metrics, no lorem ipsum, no em dashes or "elevate your brand" copy; no purple gradients, glassmorphism or three-card grids unless the concept calls for them. Anything made up is marked as a placeholder and listed at the end.

**`/jury`** shoots one page of every type on desktop, a throttled phone, reduced motion and the keyboard; measures LCP, CLS, FPS, axe and hover feedback; audits SEO and metadata. A fresh critic that never sees the code, the design notes or your pitch scores Design, Usability, Creativity and Content plus six developer areas, every number citing a screenshot or measurement, with fixes ranked by score gained. Output: `.jury/<host>/scorecard.md`. Local projects are scored from the production build, never the dev server; a re-score uses a new critic so it doesn't anchor on old numbers. Usage: `/jury https://your-site.com`, `/jury score this project`, `/jury https://mine.com vs https://theirs.com`.

**Calibration, by the author:** run blind on two October 2026 Sites of the Day, the critic scored 6.15 and 6.10 where the jury gave 7.28 and 7.24, so stricter by a steady ~1.1. The scorecard shows the critic's score and a jury estimate. Two sites, both winners; how it holds on weaker sites isn't measured. It judges stills and measurements, so the feel of motion and sound stays out of the score.

**Standalone scripts** (in `jury/scripts/`, copied into `awwwards/`): `audit.mjs` (crawl: SEO, a11y, weight, placeholders, AI-copy tells), `shoot.mjs` (screenshots of every page type with LCP/CLS, FPS, overflow, tap targets, axe, focus, hover pairs, transitions), `serve.mjs`; `/awwwards` adds `og.mjs`, `font.mjs` (self-host Fontshare or Google fonts) and `photos.mjs` (contact sheets of free photos for placeholders).

### Download or use

```bash
npx skills add juliobsz/skills -g          # both skills, via the skills CLI
npx skills add juliobsz/skills -g --skill jury
npx skills add wheresryan22/anatomy -g     # optional: isometric "how it works" figures
```

The skills CLI ([[Vercel Skills]]) detects Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Copilot and others; it collects anonymous usage data unless `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1`. As a Claude Code plugin: `/plugin install awwwards --marketplace juliobsz/skills` (use the plugin or the CLI, not both). Open a **new** agent session afterwards.

Needs Node 22.20+ for the skills CLI (helpers: Node 20+), Playwright and axe-core in the site's project (`/awwwards` installs them as dev dependencies; `/jury` installs them once into `~/.cache/jury`), and a model that can read images for the QA loop.

## Reasoning for

Next to [[Hallmark]] and [[Impeccable]], this is the most ambitious design skill I've noted: it starts from a **concept**, not a theme or a rule list, and it doesn't stop at "looks fine" but at a numeric score from a critic that never saw the plan.

- **`/jury` is useful on its own.** Scoring a client's current site, then a redesign, gives a before/after with screenshots and measurements behind every number. It also works on a competitor's site.
- **The rules double as a review checklist** for anything an agent builds for me: still poster first, reduced motion complete, no invented metrics, placeholders listed.
- **It writes a real `DESIGN.md`**, so the art direction outlives the session ([[DESIGN MD Spec]], [[Awesome Design MD]]).

Caveats from the README itself: a full run is long and token-heavy; results depend on the model; content without real projects and photos ships as marked placeholders; and 8/10 is its own score. The jury calibration is two winning sites measured by the author. Not tried yet.

## Alternatives considered

- [[Hallmark]] — deals 3 of 50 material themes and lints in a real browser with a fresh reviewer; page-level, theme-first rather than concept-first
- [[Impeccable]] — design playbooks, commands and an anti-slop detector for any harness
- [[Cook]] — for visual builds that must match reference images, with zero-context critics
- [[UI UX Pro Max]] — a design-system generator from a local database
- [[React Bits]] — ready-made animated components instead of custom motion per site

## Resources

- 🔗 Repo: https://github.com/juliobsz/skills
- 🎥 Demo: https://youtu.be/BEcQoDs16IE
- 🔗 Optional companion: [anatomy](https://github.com/wheresryan22/anatomy) (interactive isometric explainer figures)
- 📖 Related: [[AI UX Design Tools]] · [[AI Tools Map]] · [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]]

---
Template: [[templates/tool]]
