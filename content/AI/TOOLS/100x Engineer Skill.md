---
title: "100x Engineer Skill"
date: 2026-12-06
enableToc: true
openToc: true
tags: ["tool", "ai", "agent-skills", "claude-code", "codex", "cursor", "coding-agents", "verifiability", "testing", "multi-agent", "open-source", "mit"]
type: tool
sources: ["_raw/processed/2026-12-06_DeadInternetStudios100x-engineer-skill 100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code.md", "https://github.com/DeadInternetStudios/100x-engineer-skill (stars and release badge, read 2026-12-06)"]
agent-created: true
summary: "DeadInternetStudios/100x-engineer-skill (MIT) — skills + a 100x CLI for Claude Code, Cursor, Codex and Pi that take one job through plan, build, polish, test and second-model review, check each block's properties with a model checker, and refuse to report without saved evidence; hours per run"
repo: "https://github.com/DeadInternetStudios/100x-engineer-skill"
---

# 100x Engineer Skill

🗒️ [100x](https://github.com/DeadInternetStudios/100x-engineer-skill) is a set of agent skills plus a `100x` command-line tool for [[Claude Code]], [[Grok Build|Cursor]], Codex and Pi. Its pitch is the "last 10%": the agent says it's done, and the thing almost works. You give it one job (a feature in an existing app, or a small app from scratch); it writes the prompt you would have written with an hour to spare, builds, polishes, tests the part that must not break, has a **second model** review the work in rounds, and ends with a report built from saved evidence rather than from the agent's memory.

The README says the author is a former Cursor engineer working alone, and that it builds on Lauren Tan's **pstack** (MIT), one of the community workflows in [[Cursor Plugins]]. MIT licence. On 2026-12-06 the repo had 4.7k stars and its README badge showed release 0.1.6.

## Links

### Description

🧩 **The eight steps of a run:**

| Step | What happens |
|---|---|
| 1. Plan | The agent writes a detailed prompt: goal, rules, the riskiest part, how to check each ask |
| 2. Core | It tries the riskiest part first, while the plan can still change |
| 3. Build | First version plus the extras you'll likely ask for next |
| 4. Polish | Layout and details; a second model looks at screenshots after each pass |
| 5. Test | The one thing that would ruin the work if it broke, after first showing the test can catch a mistake |
| 6. Review | The second model reviews code and screens; the builder fixes each finding or writes down why not |
| 7. Finish | `100x finish` checks the saved evidence before it writes anything |
| 8. Report | `.100x/REPORT.html`, screenshots at many screen sizes, a decision log, and a final message with a verdict |

Each run ends with one verdict: **Ready to ship**, **Fine** or **Needs work**. Unattended, it logs every decision it took instead of stopping to ask.

**"Formally verified", as the README defines it.** Nobody verifies a whole app, so 100x works block by block. For every block it writes down six things in plain sentences: **state** (what can exist), **transitions**, **preconditions**, **postconditions**, **invariants** and **liveness** (what must eventually happen). It then builds a small model that runs your real functions, and a checker visits every state the model can reach; a failure prints the shortest list of steps to it. The seams between blocks are checked too, then the real blocks run together in one model.

- **The ledger** is `verify/ledger.tsv` in your repo. Each row stores a hash of the code it covers, so changing that code marks the row **stale** until someone re-runs and syncs it.
- **Every property must fail once on a planted bug** before it counts. `100x verify mutate` plants bugs and counts how many the checks caught.
- `100x verify cover` answers `NO RULE` when an agent is about to touch code no property covers.
- Results come in three strengths: **exhaustive** (every state of the model visited), **bounded** (hit a limit; "not a proof", and liveness is never decided on it) and **sampled** (chosen or random cases).
- Layout and copy have nothing to state, so they get a recorded waiver with a reason. Say `no verification` in the brief, or run `100x config set verify.enabled false`, and the report says nothing was verified.

**Modes** (typed by name; words in the message never pick a mode):

| Mode | What it does |
|---|---|
| `/100x` | The normal run |
| `/100x-mockup` | A first look in about 15 minutes; only the key moment works, no review, marked UNREVIEWED |
| `/100x-overnight` | For leaving; one or several ideas for a set time, nudging the agent if it stalls |
| `/100x-wrapup` | Deadline mode: make the main path work, hide the rest |
| `/100x-solo` | One chat, no subagents, no second model; the report says nobody else looked |
| `/100x-judge` / `/100x-grind` | Review only / review-fix-review until a judge says ready (stops after 3 rounds without improvement, at 15 rounds, or when time is up) |
| `/100x-status` · `-continue` · `-report` | Where a run is, resume after a usage limit (`.100x/STATE.md`), list finished runs |
| `/100x-adhd` | One question at a time until a loose idea becomes a plan |
| `/100x-setup` | Asks your plan (Claude Pro, Max or Ultra; OpenAI Go, Plus or Pro) and picks the builder and judge models |
| `/100x-bakeoff` | Tests 100x itself: the same agent with and without it, judged blind |

Number phrases change a run: `3 versions` (build three, finish the best), `for 10 hours` / `until 6am` (uses all the time), `5 rounds of judging`, `max 5 subagents` (default 1).

**Cost, by its own account.** A normal run takes hours and "a good part of your plan". The lite preset (`100x config preset lite --global`) does one polish pass and two review rounds instead of three and five, and keeps the proof checks. It is not for one-line fixes or questions.

### Download or use

Node.js 22+. The `100x` tool comes from a release pinned to one version and one SHA-256; the download-and-verify commands live in [docs/install.md](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/install.md#install-a-pinned-release), deliberately not in the README. Then:

```bash
100x install                 # links the skills into your agent
# or, with the tool already installed:
npx skills add DeadInternetStudios/100x-engineer-skill --skill '*' -g && 100x install
```

In the agent: `/100x-setup`, then `/100x <one job>`. Codex uses `$100x`, Pi `/skill:100x`. Screenshots use Playwright (`100x browsers` installs it). It never deploys without you and never changes your model, effort level or sign-in.

## Reasoning for

Three things here go further than the skill packs I already use ([[Superpowers]], [[gstack]], [[Claude Code Skill Packs Compared]]):

- **A property only counts after it has failed on a planted bug.** That kills the classic agent test that passes because it checks nothing. It is the build-then-verify loop from [[4 Claude Code Upgrades for Making Money (Nate Herk)]] made mechanical.
- **The ledger goes stale when the code changes.** A verification claim that is tied to a hash and expires is more honest than a green badge from last month.
- **`100x finish` refuses to write the summary while an ask has no evidence.** The report is generated from files, not from what the agent remembers, the same "evidence over recollection" idea as the fresh verifier in [[Cloudflare Security Audit Skill]].

The second-model review is the cross-model pattern from [[Claudex Loop]], run in rounds after the build rather than on the plan.

Where I'd use it: a client feature where one calculation must not break (money splits, pricing, dates), started before I leave for the night. Caveats:

- "Formally verified" here means **model checking a small model of each block**, with exhaustive results only within the model's bounds. The README is careful about this; the tagline is not.
- "Former Cursor engineer" and the list of products built with it are the author's own claims.
- It costs hours and a large share of a plan per run. Not tried yet.

## Alternatives considered

- [[Superpowers]] — brainstorm, plan, TDD and subagent review as auto-triggered skills; less ceremony, no second model, no evidence gate
- [[gstack]] — role skills from plan review to QA in a real browser; you drive each step
- [[Claudex Loop]] — a second model (Codex) attacks the plan, not the finished build
- [[Elephant-Goldfish Model (EGM)]] — fresh-context reviewers of the same model instead of another model
- [[Agent Skills (Addy Osmani)]] — a lifecycle with gates, driven by phase commands

## Resources

- 🔗 Repo: https://github.com/DeadInternetStudios/100x-engineer-skill
- 📖 Docs: [verification](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/verification.md) · [pipeline](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/pipeline.md) · [plans and setup](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/plans-and-setup.md) · [CLI](https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/docs/cli.md)
- 🔗 Upstream: [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan
- 📖 Related: [[Claude Code Skill Packs Compared]] · [[AI Tools Map]] · [[Harness Engineering]]

---
Template: [[templates/tool]]
