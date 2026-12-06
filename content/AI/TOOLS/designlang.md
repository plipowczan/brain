---
title: "designlang"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "ai", "design", "design-systems", "design-tokens", "frontend", "mcp", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-04_designlang.md", "_raw/processed/2026-12-06_JCodesMoreai-website-cloner-template Clone any website with one command using AI coding agents.md"]
agent-created: true
summary: "Manavarya09/design-extract (MIT CLI) — reads a live site's design system into tokens and checks AI-made UI against a brand, with a slop score and CI drift check"
repo: "https://github.com/Manavarya09/design-extract"
homepage: "https://www.designlang.app/"
---

# designlang

🗒️ [designlang](https://www.designlang.app/) reads the rendered design of a website with a headless browser (colours, type, spacing, radii, shadows, motion, components) and returns it as tokens. It presents itself as design verification for AI-made UI. The CLI is MIT; about 5.3K stars, last commit 2026-12-02 (checked 2026-12-04).

## Links

### Description

🧩 **Outputs:** W3C DTCG tokens, Tailwind config, CSS variables, Figma variables, a shadcn/ui theme, native themes (SwiftUI, Jetpack Compose, Flutter, WordPress), a brand-book PDF, agent rule files (`AGENTS.md`, Cursor rules, Claude skills).

**Checks:**

- `verify-ui` compares a local UI with a brand file such as `DESIGN.md` ([[DESIGN MD Spec]])
- `ci` fails a build when a live design system changes
- `check` lints code against the tokens
- **Slop Score** rates how generic a page looks over 26 measured checks

The vendor reports a median read time of 10.35 s, and on 8 hand-checked sites the right body font on 8 and the right brand colour on 7. These are its own figures.

### Download or use

Node.js 20+.

```bash
npx designlang <url>
npx designlang mcp
npx designlang verify-ui localhost:3000 --brand DESIGN.md
```

The CLI is free without an account. In the browser the first read is free and signing in gives three more; paid plans exist for Verify & Fix.

## Reasoning for

Two uses for me: getting a starting token set from an existing site, and a measurable check that generated UI still follows the brand. I have not run it. Reading someone's site is for reference, not for copying their identity.

## Alternatives considered

- [[Awesome Design MD]] — ready `DESIGN.md` files of known brands instead of extraction
- [[Hallmark]] — a design skill that builds and lints pages
- [[Impeccable]] — design skill and CLI with a slop detector
- [[AI Website Cloner Template]] *(added 2026-12-06)* — goes a step further than extraction: its `/clone-website` skill rebuilds the whole site as editable Next.js components and compares screenshots at matched sizes. designlang gives you the tokens; the cloner gives you the pages. The two combine for a migration: clone the structure, then check the result against the extracted brand with `verify-ui`.

## Resources

- [designlang](https://www.designlang.app/)
- [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract)
- [[AI UX Design Tools]]

---
Template: [[templates/tool]]
