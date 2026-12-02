---
title: "Mika"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "agents", "android", "mobile", "on-device", "computer-use", "automation", "open-source", "apache-2.0"]
type: tool
sources: ["_raw/processed/2026-12-02_wangzan101Mika An on-device AI agent for Android that operates apps and the web to get things done for you.md"]
agent-created: true
summary: "wangzan101/Mika (Apache-2.0) — an Android app that runs an AI agent on the phone with the model you choose and no Mika server: operates any app on a hidden virtual screen over wireless debugging (no root), plus a built-in browser, a Linux sandbox, calls, phone data and schedules; Ask mode confirms only before spending money"
repo: "https://github.com/wangzan101/Mika"
---

# Mika

🗒️ [wangzan101/Mika](https://github.com/wangzan101/Mika) is an AI assistant that lives on an Android phone: you say one sentence and it does the job in the background. It operates apps, browses the web, runs code, makes images and videos, answers and places calls, and reads and writes the phone's data. It works on a hidden background screen, so you keep using the phone. Open source (Apache-2.0), free, no server, no root. The author is in China and many demos use Chinese apps (WeChat, Meituan, Xiaohongshu, Dianping), but it is not tied to them.

## Links

### Description

🧩 **What it does:**

- **Operates any app** — reads the screen's UI structure, looks at a screenshot when that isn't enough, and decides what to tap next. No per-app integration. Logins, verification codes and payments are handed back to you.
- **Browses the web** — a built-in desktop-class browser that stays signed in and can download and upload.
- **Files and computing** — each conversation gets a Linux sandbox with Python, Node and shell (arm64 only): charts from your spending, receipts into one PDF, recordings into meeting notes.
- **Images and video** — with OpenAI or Gemini for images and Volcengine Seedance for video, on your own key.
- **Calls** — answers and places calls with real-time voice (OpenAI Realtime or Volcengine Doubao), then writes a summary and to-dos. On some phones the other side can't hear the AI.
- **Phone data** — SMS, calendar, contacts, alarms, Do Not Disturb, app usage. It asks before deleting or texting.
- **Automation** — scheduled tasks ("every day at 8, check new issues and rank the bugs"), price alerts.
- **Learns** — remembers preferences you state clearly and turns finished tasks into skills ("show it once and it learns"). Memory never keeps passwords, codes or card numbers.
- **Extensions** — MCP servers (Notion, GitHub and more) and plugins; a Feishu bot.

**Ways to call it:** a floating capsule with "Ask about this screen", long-press of the power button once it is the default assistant, a message in WeChat or Feishu while you are out, or a coding agent on your computer: one sentence in [[Claude Code]] or Codex and it runs on the phone.

**Modes:** **Ask mode** (default) checks with you only before spending money (orders, payments) and does everything else on its own. **Autonomous mode** skips even that. Every step can be replayed afterwards, and token use is shown per day and per provider.

**How it gets control:** a phone helper is started over Android's wireless debugging (paired once) and opens apps on a separate virtual display. Android turns wireless debugging off when you change Wi-Fi or restart; Mika turns it back on itself if you allow it.

**Models:** presets for DeepSeek, Qwen, Kimi, GLM, MiniMax, OpenRouter, Anthropic, Gemini, OpenAI, xAI, Mistral, Groq, Cloudflare Workers AI, Ollama, LM Studio and more, or any OpenAI-, Anthropic- or Gemini-compatible endpoint (including a model on your own network). You can also sign in with a ChatGPT Plus/Pro, xAI or OpenRouter account instead of a key.

### Download or use

1. Download the APK from [Releases](https://github.com/wangzan101/Mika/releases/latest).
2. Settings › Model: add an API key or sign in with a supported account.
3. To operate apps: run the "Set up phone control" wizard and pair wireless debugging once. Skip it if you only want chat, web and files.

Chat, web and files need Android 10+; operating apps needs Android 12+, and Android 14+ is recommended (the background screen gets its own focus, and tasks from different conversations can run in parallel). Settings › Recovery & repair › Compatibility self-check tests a phone in about a minute. The README also offers a one-line prompt for a coding agent to install Mika on a phone connected over USB; I would read `docs/install-with-agent.en.md` before handing that to an agent.

## Reasoning for

It is the same idea as [[Hermes Agent]] and OpenClaw, a personal agent that remembers and learns, but living on the device that has all my apps and accounts. The part that interests me most is the reverse direction: a coding agent on my computer handing a task to the phone, so Claude Code could reach things that exist only in mobile apps.

Caveats:

- **The approval gate is narrow.** Ask mode stops only before spending money (plus deleting and texting). Everything else in every app happens without asking. The useful-agent-has-access-to-everything trade-off from [[AI Agent Security]] applies in full: this agent sees and can act in your messaging, mail and banking apps.
- **Terms of service.** The README itself warns that operating third-party apps and websites automatically may break their terms, and points to its disclaimer. For anything important it recommends Ask mode and checking the results.
- **Privacy depends on the model you pick.** There is no Mika server, keys and memories are stored encrypted on the phone, and update checks only contact GitHub; but what you say and what is on screen goes to the model provider you configure.
- **Wireless debugging** is a powerful permission to leave paired on a phone.
- The built-in app knowledge is written in Chinese; the UI and the conversation can be English.

Not tried yet.

## Alternatives considered

- [[Hermes Agent]] — personal agent with memory and self-written skills, reached through Telegram, WhatsApp and others; runs on a server, not the phone
- [[Claude in Chrome]] — Claude acting in your own logged-in browser on the desktop
- [[Browser Use]] · [[Browser Harness]] — browser agents driven by code
- [[OmniRoute]] — runs on Termux on Android, but as a model gateway, not an agent

## Resources

- 🔗 Repo: https://github.com/wangzan101/Mika · [docs index](https://github.com/wangzan101/Mika/blob/main/docs/README.en.md) · [architecture](https://github.com/wangzan101/Mika/blob/main/docs/dev/architecture.md) · [Ask and Autonomous modes](https://github.com/wangzan101/Mika/blob/main/docs/modes.en.md) · [use Mika from a computer](https://github.com/wangzan101/Mika/blob/main/docs/computer.en.md) · [disclaimer](https://github.com/wangzan101/Mika/blob/main/docs/disclaimer.en.md)
- 📖 Related: [[AI Agent Security]] · [[Building Always-On Agents (Anthropic)]] · [[AI Tools Map]]

---
Template: [[templates/tool]]
