---
title: "Ralph"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "ai", "coding-agents", "agent-loop", "prd", "claude-code", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-04_snarktank-ralph.md"]
agent-created: true
summary: "snarktank/ralph (MIT) — a bash loop that starts a fresh Amp or Claude Code instance for each PRD story until all pass; memory lives in git, progress.txt and prd.json"
repo: "https://github.com/snarktank/ralph"
---

# Ralph

🗒️ [snarktank/ralph](https://github.com/snarktank/ralph) is an autonomous loop that runs an AI coding tool (Amp or [[Claude Code]]) again and again until every item of a product requirements document is done. It implements Geoffrey Huntley's "Ralph" pattern and is written by Ryan Carson. MIT; about 22K stars, last commit 2026-02-02 (checked 2026-12-04).

## Links

### Description

🧩 **One iteration:**

1. Create or use the feature branch named in the PRD (`branchName`)
2. Take the highest-priority story with `passes: false`
3. Implement that one story
4. Run the quality checks (typecheck, tests)
5. Commit if they pass and set `passes: true` in `prd.json`
6. Append what was learned to `progress.txt`

The loop repeats until all stories pass or the iteration limit is reached. **Every iteration is a fresh agent instance**, so the only memory is git history, `progress.txt` and `prd.json`.

**The conditions it sets:**

- each story has to fit in one context window
- it only works with feedback loops: typecheck, tests, green CI
- each iteration writes patterns and gotchas into the relevant `AGENTS.md`
- UI stories carry browser verification in their acceptance criteria

### Download or use

Needs Amp or Claude Code, `jq` and a git repository.

```
/plugin marketplace add snarktank/ralph
/plugin install ralph-skills@ralph-marketplace
```

`/prd` writes the requirements document, `/ralph` turns it into `prd.json`, then `./scripts/ralph/ralph.sh --tool claude [max_iterations]` runs the loop (10 iterations by default). The script and the prompt file are copied into `scripts/ralph/`.

## Reasoning for

It is a small, readable example of the loop described in [[Loop Engineering]] with the state kept outside the session. I have not run it.

## Alternatives considered

- [[Santander AI Open Source]] — ships a separate loop also named `ralph`, Bash/PowerShell, fresh session per iteration
- [[Archon]] — deterministic workflows instead of one loop
- [[Loop Engineering (cobusgreyling)]] — patterns and starter kits for loops

## Resources

- [snarktank/ralph](https://github.com/snarktank/ralph)
- [Geoffrey Huntley on Ralph](https://ghuntley.com/ralph)

---
Template: [[templates/tool]]
