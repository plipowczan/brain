# Ralph (snarktank)

- URL: https://github.com/snarktank/ralph/tree/main
- Fetched: 2026-12-04
- Capture: condensed from the README via WebFetch (summary, not verbatim). Repo metadata is listed separately below.

## README

Autonomous agent loop that runs an AI coding tool (Amp or Claude Code) repeatedly until all PRD items are complete. Based on Geoffrey Huntley's Ralph pattern; author Ryan Carson.

Loop: create a feature branch from the PRD's `branchName`; pick the highest-priority story with `passes: false`; implement that one story; run quality checks (typecheck, tests); commit if they pass; mark `passes: true` in `prd.json`; append learnings to `progress.txt`; repeat until done or the iteration limit.

Each iteration is a fresh AI instance. Memory carries over only through git history, `progress.txt` and `prd.json`.

Requirements: Amp CLI (default) or Claude Code, `jq`, a git repository.

Setup: copy `ralph.sh` plus `prompt.md` (Amp) or `CLAUDE.md` (Claude Code) into `scripts/ralph/`; or install the `prd` and `ralph` skills globally; Claude Code: `/plugin marketplace add snarktank/ralph`, `/plugin install ralph-skills@ralph-marketplace`. For Amp, auto-handoff at a context threshold of 90 is recommended.

Workflow: `/prd` writes `tasks/prd-[feature].md`; `/ralph` converts it to `prd.json`; `./scripts/ralph/ralph.sh [max_iterations]` (default 10; `--tool claude` for Claude Code).

Practices and limits:
- Each story must fit in one context window; split oversized ones.
- "Ralph only works if there are feedback loops": typecheck, tests, green CI.
- Each iteration records patterns and gotchas in the relevant `AGENTS.md`.
- UI stories include browser verification in acceptance criteria.
- Stops when all stories pass and it outputs `<promise>COMPLETE</promise>`.
- A new `branchName` archives the previous run to `archive/YYYY-MM-DD-feature-name/`.

License: MIT.

## Repo metadata

Source: https://api.github.com/repos/snarktank/ralph, fetched 2026-12-04.

- 22402 stars, not archived, last commit 2026-02-02, MIT.
