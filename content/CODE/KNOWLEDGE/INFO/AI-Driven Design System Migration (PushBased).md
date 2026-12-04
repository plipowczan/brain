---
title: "AI-Driven Design System Migration (PushBased)"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "design-systems", "migration", "case-study", "frontend"]
type: knowledge-note
sources: ["_raw/processed/2026-12-04_push-based-design-system-migration.md"]
agent-created: true
summary: "PushBased case study: a 7,200+ man-day design system migration reported done in 6 months at about 360 man-days with AI orchestration; vendor figures, not independently checked"
---

# AI-Driven Design System Migration (PushBased)

## 🗒️ Description

A case study by Kirill Karnaukhov of PushBased (25 March 2026): moving a large gaming platform to a shared design system with an AI orchestration layer. The article credits collaboration with Stephen Jayna, VP Engineering at Entain. All results are the vendor's own.

**Starting point:**

- old UI components spread over more than 10 projects and sub-brands
- over 6,800 legacy implementations across 28 components
- internal estimate of more than 7,200 man-days, enough to stop feature work for two to three years
- a fixed release schedule, with GitLab and Jira in the loop

## 🧩 Features:

**The method:**

1. **Baseline first** — the codebase was scanned with Code-Pushup to find every violation.
2. **Planning** — several migration plans generated in parallel.
3. **Four engines** — investigation (patterns and dependencies), planning and migration (grouping and refactoring), testing (regression tests), retrieval and integration (external tools and project data).
4. **Feedback** — tickets and bugs reviewed regularly and the findings fed back into the AI's context files.

The architecture diagram names an Nx monorepo, Polygraph, Nx Skills and MCP, test automation and human governance.

**Reported results:**

| Area | Manual baseline | With AI | Stated improvement |
|---|---|---|---|
| Effort | 7,200+ man-days | about 360 days | 1770% (95% reduction) |
| Speed | multi-year roadmap | 6 months | about 500% |

> [!warning] The numbers do not fully agree
> The table says about 360 man-days, the article's bar chart says 384. No formula is given for 1770% (7,200 / 384 would give roughly that; 7,200 / 360 would not). No defect, regression, coverage or cost figures are reported.

**What I would take from it:** measure the violations before starting, so progress is a count that falls, and write review findings back into the agent's context. The headline percentage I would not quote.

## 📖 Further reading/watching

- [The case study](https://push-based.io/article/ai-driven-design-system-migration-case-study-achieving-1770-efficiency)
- [[Storybook]] — isolated component workshop, a verifiable render target for design system work
- [[Harness Engineering]] — the broader practice behind feeding findings back to the agent

---
Template: [[templates/knowledge_note_info]]
