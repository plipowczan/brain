---
title: "Which skill to use to design my company website, and which to write its copy"
date: 2026-12-07
type: answer-note
summary: "Design: my recorded chain UX RULER → UI UX Pro Max → Impeccable, with Hallmark or Awwwards as untried options; copy: the vault has no dedicated website-copy skill, only brand-voice files, a human-in-the-loop writing protocol, guardrails and SEO/GEO pieces"
gaps: 7
agent-created: true
---

# Which skill to use to design my company website, and which to write its copy

Question (asked in Polish): which skill should I use to design the interface of my company's website, and which skill should I use to write the copy for it.

**Which company?** The vault has two: [[PLSoft]] (consulting, a services/brand site) and [[Qamera AI]] (a SaaS product, a separate entity). The answer below works for both; where it differs, it says so.

## 🎨 Design: the chain I already use

The vault records one design chain I actually run, in one compiled note ([[Extending Claude Code — Tools for Its Blind Spots]]): **[[UX RULER]] → [[UI UX Pro Max]] → [[Impeccable]]**.

1. **[[UX RULER]]** (who it's for). Forces "who is this for and what measurable value do they get" before any screens, and writes it into the repo (`PRODUCT.md`, `ROADMAP.md`).
2. **[[UI UX Pro Max]]** (design-system base). Picks a design system per product type; the note lists categories such as "B2B Service", "Agency" and "SaaS" and 24 landing-page patterns. These counts come from the v2.0-era note; its status box says the tool has moved on since.
3. **[[Impeccable]]** (anti-slop guardrail). The design-language skill with a deterministic detector (`npx impeccable detect`) for the AI tells: Inter everywhere, purple gradients, nested cards, grey text on colour. The note's command list (`teach` → `shape` → `craft` → `critique` / `audit` → `polish`) predates Impeccable 4.0 (2026-07-22, a redesign), so treat it as indicative.

Anthropic's `frontend-design` skill is installed per [[Machine Setup Manifest]] and is Impeccable's starting point per the [[Impeccable]] note; the vault has no separate note on it.

*Inference:* if I pick one skill, it is Impeccable, because it is the guardrail I named as the one I use, and it covers both building and auditing.

**Lock the brand in a file.** [[DESIGN MD Spec]] says that for PLSoft and Qamera AI, `DESIGN.md` is "the natural place to lock the brand sheet"; [[Awesome Design MD]] has ready examples and names PLSoft and Qamera AI as where I want a distinctive UI without hiring a designer.

**Options I have catalogued but not tried** (described from their READMEs):

- **[[Hallmark]]** (Together AI, MIT): builds the page around its job and ends on that action, refuses invented facts (a Floor rule), lints in a real browser at eight widths, and a fresh-context reviewer has the last word. Its `redesign` mode records every link, field and handler before a restyle and fails if one disappears.
- **[[Awwwards Skill]]** (`/awwwards`, `/jury`, MIT): a concept-led, motion-heavy site (GSAP, Lenis, WebGL) looped until a blind critic scores 8/10. The README warns a full run is long and token-heavy. `/jury` on its own can score the current site (or a competitor's) before and after a redesign.
- **[[AI Website Cloner Template]]**: for migrating an existing site to Next.js + shadcn as editable code; the note ties it to PLSoft client migrations.
- **[[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]]**: not a skill but a method; for a PLSoft or Qamera AI landing page, collect 9–12 references first instead of writing a longer brief.

*Inference:* for a consulting site (PLSoft), where conversion and trust matter more than motion, Hallmark's "the page ends on its action" fits better than Awwwards; when redesigning a site that already works, Hallmark's wiring check is the feature I'd want. For a product site (Qamera AI), UI UX Pro Max's SaaS patterns plus Impeccable fit my Next.js + shadcn stack.

## ✍️ Copy: the vault has no dedicated skill for it

**The vault has no note on a skill built for website marketing copy** (headlines, value proposition, service pages). What it does have are pieces:

- **Anthropic's official Marketing plugin** is named once, in [[Marketing Agent Research]], and only to say it has no publishing, calendar or trend research. Whether it writes website copy is not in the vault.
- **No marketing skill of my own.** [[Marketing Agent Research]] (2026-08-25) says `ss:marketing` is still a placeholder; a later callout in [[Agentic Skills — Plugin and Submodule]] says the placeholder was removed on 2026-10-15 and comes back only when built properly. The newer statement wins on dates.
- **Brand voice already exists as files.** [[agentic-ai-private]] (snapshot 2026-11-27) keeps voice and channels in `context/brand/` and PLSoft marketing material in `context/plsoft/marketing/`. The shared plugin's skills read optional brand files from `company/brand/`: `writing-style.md` for `linkedin-content`, `tone-of-voice.md` and `brand-design.md` for `/ss:slides:init` ([[Agentic Skills — Plugin and Submodule]]). None of the skills that read them writes website copy. *Inference:* give these files to whatever writes the copy.
- **A writing protocol, researched for social posts** ([[Writing Social Media Posts with AI — What Actually Drives Virality]]):
  - Voice: extract 8–12 checkable voice rules from 20–40 of my own pieces, each backed by quotes, plus phrasings I never use; generate in a fresh chat ("add no facts I did not give you"), critique in a second fresh chat.
  - Persuasion formulas (PAS, AIDA, BAB, 4U) as private scaffolds only; the visible template is "the single most reliable AI tell". The note places AIDA in "newsletters and landing pages".
  - Human-in-the-loop gate: a five-line brief (claim / evidence / the thing only I know / audience / one action), a claim ledger, a substitution audit (swap in a competitor's name; if the text still works, it fails), a hand edit, then freeze.
  - Models generate and critique well but pick the better headline only 58.3% of the time against a 50.9% baseline; I choose, or test a hook as a small paid ad or an email subject line.
  - The genericness penalty, not AI authorship, is what costs; every piece needs something only I could have written.
- **EU AI Act:** [[Marketing Agent Research]] says Article 50 does not cover marketing content as such.
- **Microcopy, not marketing copy:** [[Impeccable]] has a `ux-writing` reference (button labels, error messages, empty states) and lists a `clarify` command; the note does not say what `clarify` does.
- **Copy guardrails in the design skills:** [[Awwwards Skill]] audits for placeholder copy and AI-copy tells, bans "elevate your brand" copy and em dashes, and lists anything invented as a placeholder; [[Hallmark]] asks once for real material (photos, real numbers) and invents nothing.
- **SEO/GEO side of the copy:** [[Claude SEO]] (25 sub-skills for SEO/GEO audits) and [[Spec-driven SEO and GEO]] (my portfolio and Qamera AI case studies).
- **Prompts, not skills:** [[40 AI Prompts for Expert Output]] lists a "Copywriting Converter" and a "Headline Generator" prompt.

*Inference:* the practical setup is a writing model fed with the brand files, my voice rules and real proof points, run through the five-line brief and the substitution audit, then checked by a design skill's copy guardrail. For PLSoft, proof points are already in [[PLSoft]]: invoice automation with 95% fewer errors, an event agency's creative system 50% faster, a chatbot automating 70%+. The research behind the protocol tested social posts, not website copy; the transfer is by analogy except where the note itself names landing pages.

*Outside the vault:* this session's skill list shows `writing-guidelines` (installed from vercel-labs/agent-skills per [[Machine Setup Manifest]], which does not describe it) and `humanizer`; the repo also has an untracked `.agents/skills/brand-voice-generator/` folder. No note in the vault describes any of them, so this answer makes no claim about what they do.

## What this rests on

- [[Extending Claude Code — Tools for Its Blind Spots]] — the design chain I use (UX RULER → UI UX Pro Max → Impeccable) and how I use each; the only source for "this is what I use" ([[Hallmark]] repeats it, it is not a second source)
- [[AI UX Design Tools]] — the hub listing all design tools and the process-first vs output-first split
- [[Impeccable]] — features, anti-slop detector, `ux-writing` reference, `frontend-design` as its base, status box (version 4.x)
- [[Hallmark]] — job-first page, no invented facts, tiered gates, redesign mode (vendor README, not tried)
- [[Awwwards Skill]] — concept-led sites, `/jury`, copy guardrails (vendor README, not tried)
- [[UI UX Pro Max]], [[UX RULER]] — per-industry design systems; audience-first process
- [[DESIGN MD Spec]], [[Awesome Design MD]], [[AI Website Cloner Template]], [[How I Prompt AI to Build Good-Looking Demos (Leon Lin)]] — the lines tying each to PLSoft / Qamera AI
- [[PLSoft]], [[Qamera AI]] — which company is which; PLSoft's proof points
- [[agentic-ai-private]], [[Agentic Skills — Plugin and Submodule]] — where brand files live and which skills read them; the marketing placeholder removed
- [[Marketing Agent Research]] — Anthropic's Marketing plugin mention, the stale `ss:marketing` line, Article 50 and marketing content
- [[Writing Social Media Posts with AI — What Actually Drives Virality]] — voice rules, persuasion formulas, the human-in-the-loop gate, headline-picking numbers
- [[Machine Setup Manifest]] — `frontend-design` and `writing-guidelines` installed
- [[Claude SEO]], [[Spec-driven SEO and GEO]], [[40 AI Prompts for Expert Output]] — catalog summaries and single lines
- Inference: picking Impeccable as the single skill; Hallmark vs Awwwards per company type; the copy setup (brand files + voice rules + proof points + brief + guardrail); applying the social-post research to website copy

## Gaps

- No note on a skill dedicated to website marketing copy (headlines, value proposition, service pages); the copy half rests on partial pieces.
- Anthropic's official Marketing plugin is named once, with only what it lacks; the vault does not say whether it writes website copy.
- `writing-guidelines`, `humanizer` and the `brand-voice-generator` folder appear in the environment, but no note describes them.
- No note on the current state of the PLSoft or Qamera AI website (stack, what needs changing), so the recommendation cannot be tailored to either site.
- Brand files sit in `context/brand/` in [[agentic-ai-private]] while the shared plugin reads `company/brand/`, and only `linkedin-content` and `/ss:slides:init` read them; no skill that writes website copy is wired to them.
- [[Impeccable]] and [[UI UX Pro Max]] note bodies describe older versions (pre-4.0 and v2.0-era); their current commands and counts are not in the vault.
- Read only in part: [[UI UX Pro Max]], [[UX RULER]], [[Writing Social Media Posts with AI — What Actually Drives Virality]] (sections B, C 17–18, E 34–36 and the wiring section read; the rest not), [[agentic-ai-private]], [[Agentic Skills — Plugin and Submodule]], [[Machine Setup Manifest]], [[Qamera AI]], [[Marketing Agent Research]] (build order, architecture and pitfalls sections not read); only via catalog or single lines: [[Open Design]], [[UX Pilot]], [[DESIGN MD Spec]], [[Awesome Design MD]], [[Claude SEO]], [[Stage Show — Benji Taylor's Demo Design Skill (AI LABS)]], [[40 AI Prompts for Expert Output]], [[Everything Claude Code]] (it has a `brand-voice` agent, not read).
