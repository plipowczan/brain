---
title: "T3 Code"
date: 2026-12-14
enableToc: true
openToc: true
tags: ["tool", "ai", "coding-agents", "orchestration", "mobile", "claude-code", "codex", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-14_pingdotggt3code The best way to control Claude Code, Codex and more from any computer or phone.md"]
agent-created: true
summary: "pingdotgg/t3code — MIT control plane that runs the coding agents on your own machine (Claude Code, Codex, OpenCode and more) with desktop, web and phone clients, on your existing subscriptions"
repo: "https://github.com/pingdotgg/t3code"
---

# T3 Code

🗒️ [pingdotgg/t3code](https://github.com/pingdotgg/t3code) calls itself the open-source control plane for coding agents. It runs the agents on your machine and gives them one interface: start a thread at your desk, approve the next step from your phone. Made by T3 Tools, Inc.

These notes come from the README, with no install or test behind them.

![[74738985fb446897ea7f50af3d8de9b0_MD5.png]]

## Links

### Description

![[789b550da4ff5ac70b4d90dfb6f6d599_MD5.webp]]

🧩 **What it does:**

- **Uses your subscriptions.** It does not resell tokens; it drives the agents you are already signed in to.
- **Many agents:** [[Claude Code]], Codex, [[OpenCode]], [[Grok Build]], [[Google Antigravity|Antigravity]], Kiro, Pi, Muse Code, fx and any [ACP](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md) agent. You can change models in the middle of a thread and let Claude hand a task to Codex.
- **Desktop, web and phone** (iOS, Android): one server, the same threads on every client.
- **Remote:** run agents on any machine and connect over the local network, Tailscale or [T3 Connect](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md).
- **Git built in:** each thread can work in its own worktree; review the diff, then commit, push and open a pull request with one button.
- **Speed** is treated as a feature; the authors say they measure it and count a dropped frame as a bug.

### Download or use

It needs at least one agent installed and signed in (for example `claude auth login` or `codex login`).

```powershell
winget install T3Tools.T3Code
```

```bash
# macOS
brew install --cask t3-code
# command line: installs `t3`, which starts the server and opens the web app
curl -fsSL https://t3.codes/install.sh | sh
# try once without installing
npx t3@latest
```

Also: Scoop (`extras/t3code`), AUR, Nix and `.deb` from the releases page. The phone apps connect to your computer through [remote access](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md).

## Reasoning for

The case for it is steering agents that run on my own machine while I am away from the desk, without giving up the subscriptions I already pay for. The authors say they took inspiration from the Codex desktop app, Conductor, Claude Desktop and Cursor Glass, and wanted something faster, remote-ready and open.

⚠️ Before depending on it:

- The README says review capacity is limited: small fixes are the most likely to be merged, and features need an approved discussion first.
- The MIT licence covers the source code only. A public fork must use its own name and logos.

## Alternatives considered

- [[Orca]] — a desktop app with a mobile companion for a fleet of CLI agents in parallel worktrees
- [[herdr]] — a terminal server that keeps agent sessions alive and shows which are blocked
- Codex desktop app, Conductor, Claude Desktop, [[Grok Build|Cursor]] — the README's own list of inspirations

## Resources

- 🔗 Repo: https://github.com/pingdotgg/t3code
- 🔗 Download: https://t3.codes/download
- 🔗 Web app: https://app.t3.codes/
- 🔗 Docs: https://github.com/pingdotgg/t3code/blob/main/docs/README.md
- 🔗 Architecture overview: https://github.com/pingdotgg/t3code/blob/main/docs/internals/01_architecture.md
- 📖 Related: [[AI Tools Map]]

---
Template: [[templates/tool]]
