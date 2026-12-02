---
title: "Cloudflare Security Audit Skill"
date: 2026-12-02
enableToc: true
openToc: true
tags: ["tool", "ai", "security", "agent-skills", "skills", "coding-agents", "multi-agent", "red-teaming", "open-source"]
type: tool
sources: ["_raw/processed/2026-12-02_cloudflaresecurity-audit-skill A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings.md"]
agent-created: true
summary: "cloudflare/security-audit-skill — the seed of Cloudflare's vulnerability-discovery harness: a coding-agent skill that runs six phases with isolated hunters, a fresh verifier that tries to disprove each candidate, schema-validated findings.json (confirmed / needs_validation / rejected) and an OS-sandbox rule for running target code"
repo: "https://github.com/cloudflare/security-audit-skill"
---

# Cloudflare Security Audit Skill

🗒️ [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) is a coding-agent skill that turns the agent into a security auditor of a codebase. It is the starting point of Cloudflare's vulnerability-discovery harness, described in their post [Build your own vulnerability harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness). The harness has since grown into a fleet-wide system; this skill is the single-repo version it came from.

The clipping does not state a licence; check the repo before reusing the prompts.

## Links

### Description

🧩 **Six phases**, each run by isolated agents:

1. **Reconnaissance** — maps architecture, trust boundaries, input surfaces and prior evidence into `architecture.md` and a `coverage-ledger.json`.
2. **Coverage-led hunting** — hunters are assigned units from the ledger and record what they checked; coverage critics look for gaps.
3. **Candidate validation** — every unique candidate goes to a fresh verifier that tries to disprove it.
4. **Structured output** — `findings.json`, validated against `report-schema.json`.
5. **Independent record verification** — fresh agents re-check the final source claims; a material replacement gets yet another verifier.
6. **Target-neutral reporting** — `REPORT.md`, `FINDINGS-DETAIL.md` and `NEEDS-VALIDATION.md`, derived from the verified records and the ledger.

Two zero-dependency Node validators (`validate-coverage-ledger.cjs`, `validate-findings.cjs`) run after each ledger update and in phases 4 and 5.

**Three verdicts:**

| Verdict | Meaning |
|---|---|
| `confirmed` | a complete source trace and a bounded observed result |
| `needs_validation` | one exact unresolved fact, and no severity |
| `rejected` | a disproved candidate, kept on record |

**Attack-class files** per target type: memory safety and binaries, AI and LLM (prompt injection, agent/tool, output handling), web protocols and auth, client side, supply chain and release, cloud and deployment, RPC and messaging, resource exhaustion, data isolation and lifecycle, desktop/mobile/local IPC.

**Design principles** (from the README):

- Only confirm established boundary failures; a blocked lead stays `needs_validation` with its open fact.
- The agent that checks a finding is never the agent that found it.
- Severity is likelihood × impact, not deviation from a checklist.
- A defence-in-depth gap is a hardening note, not a vulnerability, if another layer already stops the attack.
- Runs are additive: later runs use earlier ledgers and findings to target gaps and revalidate changed code. In Cloudflare's tests, **one run found roughly half** of the vulnerabilities that repeated runs found in total.

**Requirements:** a model with tool use and parallel subagents, Node.js, and an OS-enforced sandbox for anything that executes target code (builds, tests, browsers, fuzzers): external network off, a sanitised allowlisted environment, resource limits, writes only to scratch paths. Without that sandbox the skill does not run the code and keeps the lead as `needs_validation`.

### Download or use

```bash
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
# add --global for a user-level install
```

Then in the agent: "security audit this codebase", "find security vulnerabilities in ./src" or "do a security review, output to ~/audits/my-project". A direct audit request runs full audit mode; a security question runs guidance mode. Output defaults to `~/security-audit-skill/<repo-name>/run-<N>`; it writes inside the target repo only into a git-ignored directory you name.

## Reasoning for

What I take from it, even before running it:

- **Whoever finds it doesn't grade it, enforced by the workflow.** The same principle as [[Elephant-Goldfish Model (EGM)]] and [[Claudex Loop]], applied to security findings, where false positives cost the most.
- **`needs_validation` as a first-class verdict.** A lead you could not prove is written down with the one fact that blocks it, instead of being dropped or inflated to a finding. That is a good pattern for any agent research report.
- **Plan for several runs.** If one run finds half, a single pass over a client codebase is a sample, not an audit.
- **Its AI-and-LLM attack classes** are what I would point at my own agent repos (skills, MCP servers, hooks) — see [[AI Agent Security]].

Not tried yet.

## Alternatives considered

- [[Promptfoo]] — red-teams a running LLM app through its inputs; this skill reads the source
- [[Claude SEO]] — the same multi-agent-audit shape, for SEO
- [[Everything Claude Code]] — ships AgentShield, a config scanner for agent setups
- `/security-review` built into Claude Code — a single-pass review of the current changes

## Resources

- 🔗 Repo: https://github.com/cloudflare/security-audit-skill · blog post: https://blog.cloudflare.com/build-your-own-vulnerability-harness
- 📖 Related: [[AI Agent Security]] · [[Elephant-Goldfish Model (EGM)]] · [[Agent Skills]] · [[Vercel Skills]] · [[Cloudflare]] · [[AI Tools Map]]

---
Template: [[templates/tool]]
