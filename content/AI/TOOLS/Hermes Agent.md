---
title: "Hermes Agent"
date: 2026-05-03
enableToc: true
openToc: true
tags: ["tool", "ai", "agents", "open-source", "self-improving", "messaging", "memory"]
type: tool
sources: ["_raw/processed/2026-05-03_NousResearchhermes-agent.md", "_raw/processed/2026-11-22_Building always-on agents.md", "_raw/processed/2026-12-02_wangzan101Mika An on-device AI agent for Android that operates apps and the web to get things done for you.md", "_raw/processed/2026-12-04_daytona.md"]
agent-created: true
agent-reviewed: 2026-05-16
summary: "Nous Research self-improving agent — TUI + Telegram/Discord/Slack/WhatsApp/Signal gateway, autonomous skill creation, FTS5 cross-session search, Honcho user modeling, runtime on a $5 VPS"
status-checked: 2026-11-13
project-status: active
repo: "https://github.com/NousResearch/hermes-agent"
---

# Hermes Agent

> [!success] Status check 2026-11-13 — active
> **Verdict:** v0.22.0 (2026-10-13), v0.22.5-v0.22.7 (2026-10-23 to 11-03), v0.23.0 (2026-11-05) and v0.23.1 (2026-11-10) shipped, with commits on main on 2026-11-13.
> **Last release:** v0.23.1 (2026-11-10). The last feature release was v0.23.0 'The Hearth Release' (2026-11-05). · **last commit:** 2026-11-13 · **licence:** MIT (LICENSE file and README). Optional paid or hosted pieces come from Nous: Nous Portal models…
> **Repo:** https://github.com/NousResearch/hermes-agent
> **Changed since this note:** Eleven minor versions since the note (v0.12.0, 2026-04-30, was current at the note date -> v0.23.1). Material changes: (1) native Windows is now fully supported (CLI, gateway, TUI, tools), so the note's 'Native Windows = no; WSL2 required' is stale…

`NousResearch/hermes-agent` — a **self-improving AI agent** from [Nous Research](https://nousresearch.com/). The only agent with a built-in learning loop: it creates skills from experience, improves them during use, nudges itself to persist knowledge, searches its own past conversations, and builds a deepening model of the user across sessions. Hosts on a $5 VPS, a GPU cluster, or serverless infrastructure (idle = pennies).

## 🔗 Links

### Description
- Repo: https://github.com/NousResearch/hermes-agent
- Docs: https://hermes-agent.nousresearch.com/docs/
- License: open source

### Download or use

```bash
# Linux / macOS / WSL2 / Termux
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
source ~/.bashrc
hermes              # interactive CLI
hermes setup        # full wizard
hermes gateway      # messaging gateway
```

Native Windows = no; WSL2 required.

## 🗒️ Description

### 🧩 What Hermes actually does

- **Real terminal interface** — full TUI: multiline edit, slash autocomplete, history, interrupt-and-redirect, streaming tool output.
- **Lives where you do** — Telegram, Discord, Slack, WhatsApp, Signal, Email, CLI — from a single gateway process. Voice memo transcription, cross-platform conversation continuity.
- **Closed learning loop** — agent-curated memory + periodic nudges; **autonomous skill creation** after a complex task; skills self-improve during use; FTS5 session search with LLM summarization for cross-session recall; [Honcho](https://github.com/plastic-labs/honcho) dialectic user modeling. **Compatible with the `agentskills.io` open standard** (i.e. the [[Agent Skills]] / [[Vercel Skills]] family).
- **Scheduled automations** — built-in cron with delivery to any platform. Daily reports, nightly backups, weekly audits — in natural language, unattended.
- **Delegates and parallelizes** — spawns isolated subagents for parallel workstreams; Python scripts call tools via RPC, collapsing multi-step pipelines into zero-context-cost turns.
- **Runs anywhere** — 6 terminal backends: local, Docker, SSH, Daytona, Singularity, Modal. **Daytona / Modal = serverless persistence** — env hibernates when idle, wakes on demand, ~zero cost between sessions.
- **About the [[Daytona]] backend** (checked 2026-12-04) — Daytona is a paid pay-as-you-go service; its public repository is archived and core development moved to a private codebase in June 2026
- **Research-ready** — batch trajectory generation, Atropos RL environments, trajectory compression for training next-gen tool-calling models.

### 🧩 Model providers (bring your own)

Nous Portal, OpenRouter (200+ models), NVIDIA NIM (Nemotron), Xiaomi MiMo, z.ai/GLM, Kimi/Moonshot, MiniMax, Hugging Face, OpenAI, your own endpoint. Switch via `hermes model` — no code changes.

### 🧩 Migration from OpenClaw

`hermes claw migrate` (interactive or `--dry-run`/`--preset user-data`/`--overwrite`) imports SOUL.md, MEMORY/USER, user skills, command allowlist, messaging configs, API keys (Telegram/OpenRouter/OpenAI/Anthropic/ElevenLabs), TTS assets, AGENTS.md.

## ✍️ Reasoning for

The most interesting bits for me:
1. **Messaging-first workflow** — an agent on Telegram that has context on my repos and answers while I'm walking. [[Claude Code]] doesn't give you that out of the box.
2. **Closed learning loop + Honcho user modeling** — this is exactly what's missing from "stateless" agents like plain Claude Code. Every session starts from zero there; here the agent adapts.
3. **Modal/Daytona serverless persistence** — idle cost ≈ 0. Perfect for fire-and-forget cron jobs like a daily LinkedIn brief for [[LinkedIn Strategy]] or a nightly digest from [[Brain]].

> [!contradiction] Does plain Claude Code start every session from zero?
> Earlier: plain Claude Code is "stateless": every session starts from zero, and the cross-session memory loop is what Hermes adds (source: _raw/processed/2026-05-03_NousResearchhermes-agent.md, my reading on 2026-05-03)
> New: Claude Code's auto memory keeps memory as a directory of files across sessions, and Anthropic presents it as the model for an always-on agent's memory (source: _raw/processed/2026-11-22_Building always-on agents.md)

Risks:
- No native Windows — I'll run it on WSL2 or a VPS.
- Self-improving skills sound cool, but [[DELEGATE-52]] is a reminder: after ~20 delegated edits LLMs corrupt 25% of a document. You need checkpoints and `--dry-run` as default.

## Alternatives considered

- **[[Claude Code]]** — stronger at native coding, weaker at cross-platform messaging and memory loop
- **[[Agent Zero]]** — Linux/GUI sandbox vs Hermes TUI/messaging; a different interaction philosophy
- **[[Paperclip]]** — orchestrator for a company-of-agents, Hermes is a single self-improving agent
- **[[Ruflo]]** — agent orchestration platform (98 agents, swarm + federation), Hermes is single-agent (Ruflo is a multi-agent platform with MCP)
- **[[Everything Claude Code]]** — cross-harness perf system; in rc.1 it directly integrates Hermes as the operator workflow layer
- **OpenClaw** — direct precursor; Hermes has built-in migration (`hermes claw migrate`)
- **[[Mika]]** — the same remember-and-learn personal agent, but running on an Android phone instead of a server (added 2026-12-02). It remembers stated preferences and turns finished tasks into skills like Hermes, but its reach is the phone itself: it operates any app on a hidden screen, places calls and reads SMS and calendar. You reach it through WeChat or Feishu rather than Telegram, or from Claude Code or Codex on a computer. Apache-2.0, no server; its default Ask mode only confirms spending.

## 🔗 Resources

- Nous Research: https://nousresearch.com/
- Honcho (dialectic user modeling): https://github.com/plastic-labs/honcho
- agentskills.io — open SKILL.md standard
- [[Agent Skills]] / [[Vercel Skills]] — compatible skills ecosystem
- [[NemoClaw]] — my self-hosted inference, compatible with Hermes via NVIDIA NIM
- [[DELEGATE-52]] — why self-improving skills require an eval pipeline
- [[Building Always-On Agents (Anthropic)]] — Anthropic's generic architecture for always-on agents (inbox, timers, memory, permissions, outbox); my reading: Hermes's gateway, cron and curated memory cover parts of it
- [[Autoharness]] — the same self-learning-skills idea as a Claude Code plugin. It credits Hermes as inspiration, but prunes by adherence (loads ÷ requests) instead of wall-clock inactivity, and runs without a daemon.

---
Template: [[templates/tool]]
