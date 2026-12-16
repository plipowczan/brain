---
title: "Google Antigravity"
date: 2026-12-11
enableToc: true
openToc: true
tags: ["tool", "ai", "coding-agents", "ide", "agents", "multi-agent", "cli", "sdk", "google"]
type: tool
sources: ["_raw/processed/2026-12-11_startup_technical_guide_genmedia.pdf"]
agent-created: true
summary: "Google's agent-first development platform: a desktop app as mission control for several autonomous agents in parallel, the Antigravity 2.0 IDE, a CLI for headless runs and an SDK to the agent harness; agents show task lists and plans as artifacts instead of logs."
homepage: "https://antigravity.google/"
---
# Google Antigravity

Google's agent-first development platform, built, in Google's words, "to orchestrate rather than just write code". You manage several agents at once and check their plans, instead of writing the code yourself.

> This note comes from Google's own description in its July 2026 generative-media guide ([[Generative Media Startup Technical Guide (Google Cloud)]]) and from what my other notes say about Antigravity. Antigravity's site and docs weren't checked for it, and `/b:watch` hasn't checked its status yet.

## Links
### Description
- **Desktop app:** "mission control" for running several autonomous agents in parallel.
- **Antigravity 2.0:** the hands-on, AI-powered editor, with an agent manager and deep codebase context.
- **Antigravity CLI:** fast, headless runs from the terminal. It installs plugins too: `agy plugin install <repo URL>` ([[Elephant-Goldfish Model (EGM)]]).
- **Antigravity SDK:** programmatic access to the underlying agent harness, for custom workflows.
- **Artifacts instead of logs:** agents show task lists, implementation plans and visual walkthroughs, which you approve or adjust before the work goes on.
- **Intent as the compiler:** in the guide's media example, one plain-text instruction (analyze a script, anchor the characters with Nano Banana Pro, animate with Veo) becomes an execution graph, with persona-based specialist agents doing the parts.
- **Elsewhere at Google:** Antigravity powers the Build tab in Google AI Studio ([ai.dev/apps](https://ai.dev/apps)). My [[Google Gemini]] note (status check 2026-11-13) says Gemini 4 Hydrogen is the default model of the "Antigravity managed agent".

### Download or use
- [antigravity.google](https://antigravity.google/): desktop app, IDE, CLI and SDK

## Reasoning for
- **I've used it once.** At [[Hackathon Hacknation]] (December 2025) two of us coded in Antigravity on Gemini Pro and Claude 4.5 and burned the whole weekly token limit in about 15 hours.
- **It is one of the hosts my skills target.** [[Agentic Systems]] lists it next to Claude Code, Cursor and Copilot as a place where an updated shared skill lands at once. [[Elephant-Goldfish Model (EGM)]] and [[Open Design]] support it.
- **Weaker hooks than Claude Code.** [[Token Optimization for Claude Code]] notes that [[Context Mode]] can give the Antigravity IDE only a routing instruction file, not hooks, so it saves less there.
- **Where it could fit:** work built on Google's own models (Gemini, Nano Banana, Veo), which is the setup the guide describes. My default agent stays [[Claude Code]].

## Alternatives considered
- [[Claude Code]]: my default agent, in the terminal, IDE, desktop app or GitHub
- [[Grok Build]]: formerly Cursor, a VS Code fork built around agents, with cloud agents, a CLI and an SDK
- [[Orca]]: a desktop app for running many CLI coding agents in parallel, each in its own worktree
- [[OpenCode]]: open-source coding agent with 200+ model providers

## Resources
- [antigravity.google](https://antigravity.google/)
- [[Generative Media Startup Technical Guide (Google Cloud)]]: the source of this note; Antigravity in a media pipeline next to [[Agent Development Kit (ADK)]]

---
Template: [[templates/tool]]
