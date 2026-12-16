---
title: "DESIGN MD Spec"
date: 2026-05-19
enableToc: true
openToc: true
tags: ["tool", "ai", "design", "coding-agents", "specs", "design-systems", "google", "open-source"]
type: tool
sources: ["_raw/processed/2026-05-19_google-labs-codedesign.md A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.md", "_raw/processed/2026-12-04_designlang.md", "_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
agent-created: true
summary: "Google Labs format spec — DESIGN.md combines YAML design tokens with markdown rationale so coding agents have a persistent, structured grasp of a design system"
status-checked: 2026-11-13
project-status: active
repo: "https://github.com/google-labs-code/design.md"
---

# DESIGN.md Spec (google-labs-code)

> [!success] Status check 2026-11-13 — active
> **Verdict:** The latest commits landed on 2026-11-06: a zod v3-to-v4 upgrade, a DTCG typography fix and the 0.4.1 version bump.
> **Last release:** 0.4.0, 2026-07-27 (GitHub release and npm @google/design.md latest). · **last commit:** 2026-11-06 · **licence:** Apache-2.0. The README adds that the project is not eligible for the Google Open Source Software Vulnerability Rewards…
> **Repo:** https://github.com/google-labs-code/design.md
> **Changed since this note:** At note time the release was 0.1.1. 0.2.0 (2026-05-26) added Tailwind v4 CSS export ('--format css-tailwind', with 'json-tailwind' for v3 and 'tailwind' as an alias), CSS Color Module colour formats…

## 🚀 Description

[google-labs-code/design.md](https://github.com/google-labs-code/design.md) — a format specification for describing a visual identity to coding agents. Machine-readable design tokens (YAML front matter) + human-readable design rationale (markdown prose). Tokens give agents exact values; prose tells them *why* those values exist and how to apply them.

Where [[Awesome Design MD]] is a *collection* of real-brand DESIGN.md files, this is the *normative spec* + CLI that validates and diffs them.

## 🧩 The format

```yaml
---
name: Heritage
colors:
  primary: "#1A1C1E"
  secondary: "#6C7278"
  tertiary: "#B8422E"
  neutral: "#F7F5F2"
typography:
  h1: { fontFamily: Public Sans, fontSize: 3rem }
  body-md: { fontFamily: Public Sans, fontSize: 1rem }
rounded: { sm: 4px, md: 8px }
spacing: { sm: 8px, md: 16px }
---

## Overview
Architectural Minimalism meets Journalistic Gravitas...
```

Section order is normative (omit anything, but present sections appear in this order):

1. Overview (aka Brand & Style)
2. Colors
3. Typography
4. Layout (aka Layout & Spacing)
5. Elevation & Depth
6. Shapes
7. Components
8. Do's and Don'ts

Token references: `{colors.primary}` — resolved across the document.

## 🧩 CLI

```bash
npx @google/design.md lint DESIGN.md    # validate, contrast checks, structured findings JSON
npx @google/design.md diff DESIGN.md DESIGN-v2.md   # token-level + prose regression diff
```

Output is structured JSON — agents can act on it directly. WCAG contrast ratios are computed automatically.

## 🎨 Why it matters

Solves the "every agent reinvents your design system" problem. One file in the repo root, every agent (Claude Code, Cursor, Codex) gets the same persistent visual identity. Sits next to `AGENTS.md` / `CLAUDE.md` as another well-known agent-readable file.

**Where the format lives at Google.** DESIGN.md started in Google Stitch, Google's AI design canvas ([[Awesome Design MD]]). Google's July 2026 startup guide ([[Generative Media Startup Technical Guide (Google Cloud)]]) lists two Stitch features side by side: DESIGN.md support for extracting a design system, and a Stitch MCP server that connects Stitch to developer workflows. Whether the MCP server passes the DESIGN.md on to a coding agent, the guide doesn't say, and no note here records trying it.

Component tokens supported: `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height`, `width`. Variants (hover, active, pressed) are separate entries with related key names.

## Reasoning for

When you have an actual brand to enforce across agent-generated UIs. Pairs with [[Awesome Design MD]] (sample DESIGN.md files for major brands) for inspiration, and with [[UI UX Pro Max]] / [[UX Pilot]] / [[UX RULER]] for the generation side. For [[PLSoft]] and [[Qamera AI]] this is the natural place to lock the brand sheet.

## Alternatives considered

- [[Awesome Design MD]] — sample files only, no spec/validator
- Tokens Studio / Style Dictionary — robust but not agent-native, JSON-only
- Hand-maintained CLAUDE.md design section — less structured, no validator

## 🔗 Links

- Repo: https://github.com/google-labs-code/design.md
- Full spec: https://github.com/google-labs-code/design.md/blob/main/docs/spec.md

## 🔗 Related notes

- [[Awesome Design MD]] — collection of real-brand DESIGN.md files
- [[UI UX Pro Max]] — design system generator skill
- [[designlang]] — extracts tokens from a live site; its `verify-ui` command checks a local UI against a `DESIGN.md`
- [[UX Pilot]], [[UX RULER]], [[Open Design]] — UX generation tools
- [[Claude Code]] — host agent
- Frontend Design — skill that consumes these tokens
- [[AI UX Design Tools]] — broader landscape, including Google Stitch
- [[Generative Media Startup Technical Guide (Google Cloud)]] — Stitch's DESIGN.md extraction and MCP server, as Google describes them

---
Template: [[templates/tool]]
