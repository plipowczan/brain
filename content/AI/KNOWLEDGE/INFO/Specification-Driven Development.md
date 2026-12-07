---
title: "Specification-Driven Development"
date: 2026-04-09
enableToc: true
openToc: true
tags: ["knowledge", "info", "ai", "sdd", "methodology"]
type: knowledge-note
agent-created: true
summary: "OpenSpec framework — writing detailed specs before AI agents implement code"
---

# Specification-Driven Development

## 🗒️ Description
A development methodology where detailed specifications are written before any code. The specs serve as the primary input for AI coding agents — the more precise and complete the spec, the better the agent output.

Also known as **SDD** (Specification-Driven Development). The **OpenSpec** framework formalizes this approach.

## 🧩 Key principles:
- **Spec first, code second** — never start coding without a spec
- **Specs are the product** — in [[Agentic Coding]], the developer's output IS the spec, not the code
- **Executable specs** — specs should be precise enough that an agent can implement them without ambiguity
- **Iterative refinement** — write spec → agent implements → review → refine spec → repeat

## 🔗 How it fits together
1. **Brainstorm** — clarify what to build (goals, constraints, success criteria)
2. **Write spec** — detailed design document with architecture, components, data flow
3. **Write plan** — break spec into bite-sized implementation tasks
4. **Agent executes** — AI coding agent implements task by task
5. **Review** — human reviews each task output before proceeding

## 📖 Further reading
[[Agentic Coding]]
[[Context Engineering]]
[[PRD Methodologies and Templates]] — SDD frameworks (Spec Kit, BMAD) in the wider PRD landscape
[[OpenSpec]] — the tool implementing SDD; note its brownfield rule: specs accumulate lazily, no backfill
[[DOX — Self-Documenting AGENTS.md]] — complementary: SDD specifies *changes* (time), DOX maps *existing code* (space)
[[Spec-Driven + Self-Documenting]] — synthesis of the two axes
[[AI-Native SDLC Playbook]] — Anthropic's org-scale version of the same chain: intent.md → spec.md → plan.md, each committed, each commit triggering the next stage
[[Elephant-Goldfish Model (EGM)]] — Google's open-source SDD plugin: a deep-context agent drafts the spec, zero-context subagents review it, the human approves before any code
[[State of Developer Ecosystem 2026 (JetBrains)]] — 2026 developer survey on how senior developers brief their agents

---
Template: [[templates/knowledge_note_info]]
