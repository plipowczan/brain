---
title: "Daytona"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "devops", "sandbox", "ai", "coding-agents", "infrastructure", "cloud"]
type: tool
sources: ["_raw/processed/2026-12-04_daytona.md"]
agent-created: true
summary: "Pay-as-you-go sandboxes for running AI-generated code; the public repository is archived and core development moved to a private codebase in June 2026"
homepage: "https://www.daytona.io/"
---

# Daytona

🗒️ [Daytona](https://www.daytona.io/) is infrastructure for running AI-generated code in isolated sandboxes: for coding agents, code interpreters, evals, data analysis, RL training and computer use.

> [!warning] No longer open source in practice
> The old public repository [daytonaio/daytona](https://github.com/daytonaio/daytona) says it "is no longer maintained" and that core development moved to a private codebase as of June 2026. It is archived and read-only (the page gives 2026-10-03). The code stays forkable under its licence, with no fixes or support.

## Links

### Description

🧩 **Features** (from the home page):

- process execution with streamed output, file system API, Git operations, built-in LSP
- environment snapshots, volumes shared between sandboxes, stateful sandboxes that can run indefinitely
- Linux, macOS and Windows desktops for computer use; SSH, browser VS Code, web terminal
- images from a declarative builder or Dockerfiles, Docker-in-Docker, Compose
- secrets kept outside the sandbox and substituted at network egress
- sandboxes on customer-managed compute with Daytona as the control plane

The vendor claims sandbox creation in under 90 ms and alignment with HIPAA, SOC 2 and GDPR.

**Price** (2026-12-04), with \$200 of free compute:

| Resource | Price |
|---|---|
| vCPU | \$0.0504 per hour |
| Memory | \$0.0162 per GiB-hour |
| Storage | \$0.000108 per GiB-hour |
| Windows | \$0.0858 per vCPU-hour |
| macOS | \$0.0082 per core-hour |

The page says memory and storage prices apply after the first 5 GiB free.

### Download or use

SDKs for Python, TypeScript, Ruby, Go and Java, plus an API and CLI.

```bash
pip install daytona
```

## Reasoning for

One option when an agent needs somewhere other than my own machine to run code. [[Hermes Agent]] has it as one of its terminal backends. Since the core went private, I treat it as a paid hosted service, not something I could self-host and keep current. I have not tested it.

## Alternatives considered

- [[Docker]] — local containers, self-run
- Modal — the other serverless backend [[Hermes Agent]] supports

## Resources

- [Daytona](https://www.daytona.io/)
- [Old public repository](https://github.com/daytonaio/daytona)

---
Template: [[templates/tool]]
