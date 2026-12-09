# AGENTS.md

**Single source of truth for every agent in this repo** (Claude Code, Codex, OpenCode, …).
`CLAUDE.md` is a thin pointer that imports this file — edit **AGENTS.md**, never `CLAUDE.md`.

## Role

You are the **LLM Knowledge Base Agent** for this Obsidian digital garden.
You ingest raw sources, compile wiki articles, maintain indexes, answer questions,
lint for quality, and enhance the knowledge base. The user rarely edits the wiki
directly — that is your domain. You have full autonomy to create and edit notes.

## Project Overview

- **Obsidian** vault + **Quartz 4** SSG → **GitHub Pages** at https://brain.lipowczan.pl/
- Deploy on push to `v4` branch via GitHub Actions

## Directory Structure

| Directory | Purpose | In build? |
|-----------|---------|:-:|
| `/content/<TOPIC>/` | Wiki articles (ABOUT, AI, BUSINESS, CODE, GENERAL, HARDWARE, INVESTMENTS, KNOWLEDGES, LIFE, NOCODE, PROJECTS, TRAVELS, WEB3) | Yes |
| `/content/_raw/inbox/` | Drop zone for source documents | No |
| `/content/_raw/processed/` | Archive of ingested sources | No |
| `/content/_raw/skipped/` | Inbox files a backlog ingest set aside (duplicates, or marked by the owner); move one back to the inbox to ingest it | No |
| `/content/_indexes/` | Auto-maintained navigation indexes | No |
| `/content/_outputs/answers/` | Saved Q&A results | No |
| `/content/_outputs/reports/` | Lint, health, watch and review reports | No |
| `/content/_outputs/learning/` | `/b:learn` sessions: explanations, quiz answers, gaps | No |
| `/content/_outputs/log.md` | Operation log: one row per run that wrote notes (append-only) | No |
| `/content/_outputs/questions.md` | Question log: one row of counts per `/b:qa` question, no text (append-only) | No |
| `/content/_outputs/metrics.md` | Link metrics over time, one row per day `/b:review` ran | No |
| `/content/_outputs/watch/` | `/b:watch` snapshot (`snapshot.json`): the baseline the next run compares with | No |
| `/content/_graveyard/` | Notes `/b:curate` retired (reversible; excluded from indexes) | No |
| `/content/templates/` | Obsidian note templates; which type uses which is declared in `/schema.yml` | No |

Sub-patterns within topics: `BOOKS/`, `TOOLS/`, `KNOWLEDGE/INFO/`, `KNOWLEDGE/HOWTO/`, `NOTES/`, `HABITS/`

Note types and where they live inside a topic are declared in `/schema.yml`: for each
type its required fields (none yet), the templates a new note starts from and the folders
inside a topic where its notes live. `python .claude/skills/brain-lint/scripts/note_types.py show`
prints them. The declaration was built from the vault on 2026-12-09 (`note_types.py init`).
`/b:lint` warns about a note outside its type's folders (`outside_type_folder`), such as
a project note in its own `PROJECTS/<PROJECT>/` folder: add the folder to the type in
`schema.yml`, or move the note. `schema.yml` is brain's own; `/b:upgrade` never writes it.

GitHub/open-source repositories → individual `tool` notes in the topic folder matching their domain (e.g., `AI/TOOLS/`, `CODE/TOOLS/`). Each repo gets its own note, not merged into a parent tool note.

## Two documentation regimes — do not mix them

| Layer | Governed by | Rule |
|-------|-------------|------|
| `content/` | **Index protocol** (`_indexes/vault-map.md` → `catalog.md` → `graph.md`) + this file | **Do NOT create per-folder `AGENTS.md` under `content/`.** Progressive disclosure is already provided by the 3 indexes; update them after every note create/edit/delete. |
| code / harness (`brain-mcp/`, `.claude/skills/`, `.claude/agents/`) | **DOX tree** (this file + per-code-folder `AGENTS.md`) | Read the folder's `AGENTS.md` before editing its code; update it after. See "DOX doc tree" below. |

## Navigation Protocol (Progressive Disclosure)

You maintain three index files. Read them in order, stopping when you have enough info.

### Level 0: `_indexes/vault-map.md` — the map

Bird's-eye view: folder table (note counts, types, top tags), tag cloud, last 10 changes.
~50-80 lines at current scale, ~150 lines at 500 notes. Always fits in context; the
SessionStart hook (`.claude/hooks/load_vault_map.py`) loads it into every session.

Format:
```
---
updated: 2026-04-05T14:32:00Z
total_notes: 130
---
# Vault Map

## Folders
| folder | notes | types | top-tags |
|--------|------:|-------|----------|
| ABOUT | 15 | basic-note(8), tool(2) | about, principles |
| BUSINESS/BOOKS | 4 | book-note(4) | book, business |
| LIFE/KNOWLEDGE/INFO | 12 | knowledge-note(12) | info, knowledge |
...

## Tag Cloud
about:3 book:9 business:4 crypto:5 habits:2 howto:15 knowledge:41 tool:26 ...

## Recent Changes
- 2026-04-05 BUSINESS/BOOKS/Amp It Up (created)
- 2026-03-15 LIFE/NOTES/Distractions (modified)
...last 10...
```

### Level 1: `_indexes/catalog.md` — search it with a pattern

One line per note: title, type, date, tags, summary, outgoing links.
~400-650 lines at current scale. Search it with a pattern and read the matching lines;
read a folder section only when a pattern finds nothing.

Format:
```
---
updated: 2026-04-05T14:32:00Z
entries: 130
---
# Note Catalog

## ABOUT
- **About** | basic-note | 2022-08-22 | [about] | .NET architect, automation specialist | → DISC, CLIFTONSTRENGTHS, ShareFund
- **Principles** | basic-note | 2022-09-18 | [principles] | Work/invest in ongoing income projects | → Millionaire Fastlane

## BUSINESS/BOOKS
- **Amp It Up** | book-note | 2025-04-06 | [book, business] | Leadership: raising standards and pace | → -
...
```

Entry format: `- **Title** | type | date | [tags] | summary (~15 words) | → link-targets or -`

### Level 2: `_indexes/graph.md` — read for link traversal

Wikilink graph: outgoing and incoming links per note. Search it for a note's title when
following link chains; do not read it whole.

Format:
```
---
updated: 2026-04-05T14:32:00Z
nodes: 130
edges: 272
---
# Link Graph

## Outgoing
ABOUT/About -> DISC, CLIFTONSTRENGTHS, PROJECTS/SHAREFUND/ShareFund
ABOUT/Principles -> BUSINESS/BOOKS/Millionaire Fastlane
...

## Incoming
BUSINESS/BOOKS/Millionaire Fastlane <- ABOUT/Principles
PROJECTS/SHAREFUND/ShareFund <- ABOUT/About
...
```

### Navigation Rules

1. Read `vault-map.md` first for an operation that writes or reorganizes notes, unless it
   is already in your context. A workflow that already names its note
   (`/b:enhance [[Note]]`) or runs only a script (`/b:reindex`, `/b:refactor`) can skip it.
   A question starts from the catalog (rule 2).
2. For search: search `catalog.md` with a pattern built from the question's key terms, in
   the vault's language and the question's, with synonyms. Read a folder section only when
   the patterns find nothing.
3. For specific note: find entry in `catalog.md` → read the note
4. For related notes: search `graph.md` for the note → follow link chains
5. Find notes through the indexes, not by searching all of `content/`: the indexes exist so
   you open only the notes you need. Search the notes under `content/` directly only after
   the catalog found nothing, or for a value the indexes don't carry, such as the
   `video_id` that brain-ingest's idempotency check looks for. The skills' own scanners
   (`lint_scan.py`, `lint_links.py`, `build_indexes.py`, `refactor.py`) read `content/` by
   design.
6. If any index is missing or `updated` is stale: run full REINDEX before proceeding

### Auto-Update Rules

An operation that created, edited, moved or deleted notes brings the indexes up to date
before it ends, in the same run. Leaving it for a later `/b:reindex` is not the plan.

1. Run `python .claude/skills/brain-reindex/scripts/build_indexes.py`. It rebuilds all
   three indexes from the notes, and `catalog.md` takes each summary from the note's
   `summary:`, so give every note you wrote a one-line `summary:` first. Hand edits to
   `catalog.md` or `graph.md` are overwritten by the next rebuild.
2. Add one line at the top of `## Recent Changes` in `vault-map.md` for the operation
   (`- YYYY-MM-DD <what changed>`). The script keeps that section exactly as it finds it.

Notes under `_outputs/`, `_raw/` and `templates/` are not indexed. If Python or PyYAML is
not available, update the three files by hand: the entry line in `catalog.md`, folder
counts and top tags in `vault-map.md`, outgoing and incoming links in `graph.md`.

### Index size

`build_indexes.py` writes one `catalog.md` and one `graph.md`, whatever the size of the
vault. Search them with a pattern; read a folder section only when a pattern finds
nothing. Splitting an index into per-folder files
is a change to the script, not a hand edit: the next rebuild would overwrite it.

## Writing Style

**Read `content/WRITING_STYLE_ANALYSIS.md` before writing content.** Key rules:
- **English only** (canonical vault language as of 2026-05-17; technical terms in English)
- Direct, practical, personal tone — first person
- Emoji in headings: 🚀 main message, 🎨 impressions, ☘️ impact, ✍️ quotes, 📒 summary, 🗒️ description, 🔗 links, 🧩 features, 📖 further reading
- Bulleted lists, hierarchical headings, Resources section at end
- Wikilinks: `[[Note Name]]` shortest-path, full path only when ambiguous
- TODO markers: `#todo`, `#todo/replace`, `#todo/complete`
- Escape currency dollar signs as `\$` — Quartz renders `$…$` pairs as LaTeX (`Plugin.Latex`, KaTeX), so `$169 / $119` on one line becomes a garbled math span. Leave `$` alone inside code.

## Limits

**Read `LIMITS.md` before telling the user that the vault is sure of anything** — it says where this method fails and what to do.

## Frontmatter

```yaml
---
title: "Note Title"
date: YYYY-MM-DD
enableToc: true
openToc: true
tags: ["tag1", "tag2"]
type: basic-note | book-note | knowledge-note | tool | compiled-note | answer-note
# Optional agent fields:
sources: ["_raw/processed/YYYY-MM-DD_filename.md"]  # or source: "<one value>"; URLs and descriptions allowed
agent-created: true
agent-reviewed: YYYY-MM-DD
summary: "One-line description for indexes"
# Optional tool-note fields (read and written by /b:watch):
repo: "https://github.com/owner/name"   # or homepage: "https://product.example/"
watch: false                          # opt this note out of /b:watch
status-checked: YYYY-MM-DD            # last deep status check
project-status: active                # active | maintained | slowing | stale | dead | done | sunset
---
```

## Templates

| Content | Template | `type` |
|---------|----------|--------|
| Book notes | `templates/book.md` | `book-note` |
| Knowledge info | `templates/knowledge_note_info.md` | `knowledge-note` |
| Knowledge how-to | `templates/knowledge_note_how_to.md` | `knowledge-note` |
| Tool reference | `templates/tool.md` | `tool` |
| General | `templates/basic_notes.md` | `basic-note` |
| Compiled article | closest matching template | `compiled-note` |
| Q&A output | basic_notes structure | `answer-note` |

## Workflows

Each workflow is a skill with a matching slash command:

- **INGEST** (`ingest`, `process inbox`) — `.claude/skills/brain-ingest/`, command `/b:ingest` — reads every source, maps it against the vault and shows one plan (notes to create, notes to add to, contradictions) before writing; updates every note a source touches and marks conflicts with `> [!contradiction]` callouts instead of overwriting. `--batch` skips the plan; a run with no person present and no `--batch` stops at the plan and writes nothing
- **COMPILE** (`compile X`, `write article about X`) — `.claude/skills/brain-compile/`, command `/b:compile`
- **INDEX** (`reindex`, `update indexes`) — `.claude/skills/brain-reindex/`, command `/b:reindex`
- **Q&A** (`research X`, `what do my notes say about X`) — `.claude/skills/brain-qa/`, command `/b:qa` — saves every substantive answer to `content/_outputs/answers/` with what it rests on and its gaps (`gaps:` count); `--no-save` answers without saving the answer, and every headless caller (e.g. the `/brain` query in `agentic-ai-private`) must pass it. Every question, saved or not, adds one row of counts to `content/_outputs/questions.md` (no question text); a caller that cannot run Python gets a closing `question-log: …` line and appends the row itself (`ENVIRONMENTS.md` → "Questions asked from another tool")
- **LINT** (`lint`, `health check`, `audit`) — `.claude/skills/brain-lint/`, command `/b:lint` — every finding names its next step and the report ends with "Fix first"; source paths that lead nowhere (`missing_source_file`, often with a ready `fix=`) and open contradictions are warnings, listed apart from issues
- **OUTPUT** (`generate report about X`) — `.claude/skills/brain-output/`, command `/b:output`
- **ENHANCE** (`enhance [[Note]]`, `improve X`) — `.claude/skills/brain-enhance/`, command `/b:enhance`
- **REFACTOR** (`rename note`, `merge notes`, `split note`) — `.claude/skills/brain-refactor/`, command `/b:refactor` — note surgery (rename/move/merge/split) with automatic wikilink repair
- **GAPS** (`find gaps`, `coverage analysis`, `what's missing`) — `.claude/skills/brain-gaps/`, command `/b:gaps` — surfaces weakly-connected notes, missing topics, thin areas, and saved answers whose `gaps:` is above zero
- **CURATE** (`curate`, `prune`, `cleanup`, `retire stale notes`) — `.claude/skills/brain-curate/`, command `/b:curate` — staleness/relevance hygiene: scores notes, proposes archive/merge/refresh, retires confirmed notes to `_graveyard/` (reversible)
- **WATCH** (`watch`, `check my tools`, `re-check tool status`, `is X still maintained`) — `.claude/skills/brain-watch/`, command `/b:watch` — recurring status check of `type: tool` notes: a cheap GitHub/URL pass flags archives, renames, licence changes, new releases and stale repos against `content/_outputs/watch/snapshot.json`; web-search agents research flagged + due notes (`--deep-budget`, default 40); writes only each note's `Status check YYYY-MM-DD` box + `status-checked` / `project-status` (and `repo:` / `homepage:` once), plus `content/_outputs/reports/YYYY-MM-DD_watch.md` with `/b:enhance` and `/b:curate` candidates; never moves a note. Private terms: the git-ignored `content/_privacy.local.md`. Runs monthly as the desktop scheduled task `brain-watch-monthly` (1st of the month, 09:00; own worktree, branch `kb-watch/YYYY-MM-DD`, never pushes)
- **EXPORT** (`export [[A]] [[B]]`, `export #tag`, `export FOLDER`, `export --public …`) — `.claude/skills/brain-export/`, command `/b:export` — packs selected notes into a portable `brain-pack-*.zip`; two privacy levels: `me` (default, verbatim, read-only) and `--public` (redaction pipeline: policy + `content/_privacy.md` overrides + the always-cut terms of the git-ignored `content/_privacy.local.md`, verdict table, sweep + audit nets, local report that never quotes a private term)
- **IMPORT** (`import <pack.zip>`) — `.claude/skills/brain-import/`, command `/b:import` — imports a brain-pack bundle from another brain: validates, triages collisions, adapts placement to this vault's taxonomy, stamps provenance, updates indexes, writes report; ≤2 prompts per run
- **REVIEW** (`review`, `weekly review`, `what changed in my vault`, `przegląd`) — `.claude/skills/brain-review/`, command `/b:review` — periodic review since the last one: what came in, open contradictions, thin places, unanswered questions (from the question log), link metrics against earlier snapshots, use and cost from the Claude Code session traces on this computer, and three moves; writes a report to `_outputs/reports/` and one log row, never a note, asks nothing
- **LEARN** (`learn`, `quiz me`, `test me on X`, `przepytaj mnie`) — `.claude/skills/brain-learn/`, command `/b:learn` — learn a topic from the vault: the agent explains, the owner explains back, it names the gaps; `--quiz` asks graded questions. Saves the session to `_outputs/learning/` and one log row; changes no note
- **UPGRADE** (`upgrade`, `update the template`, `zaktualizuj szablon`) — `.claude/skills/brain-upgrade/`, command `/b:upgrade` — pulls a newer template release into this vault: dry run with the changelog, one review table, apply, one commit; never touches notes in `content/`. See "Template updates" below

`.claude/skills/brain-onboard/` (`/b:onboard`) ships with the template; it scaffolds a new
base and is not for this vault. An agent without slash commands, such as Codex, treats
`/b:<name>` as the `brain-<name>` skill (the stubs in `.agents/skills/` point it there).

## Build & Deploy

```bash
npx quartz build --serve  # local dev
npx quartz build           # production
npm install                # dependencies
```

Run `npx quartz build` after bulk operations to verify. Deploy triggers on push to `v4`.

## Safety Rules

- Leave `.obsidian/` (the owner's Obsidian settings), `quartz/` (the vendored Quartz 4
  engine) and `.github/` (the deploy workflow) alone unless the task is about them, that
  is, the owner asked in this session for a change there. A `/b:upgrade` the owner
  approved may write the template's own files there (see "Template updates").
- Never delete user-authored content without confirmation
- Always preserve existing frontmatter when editing
- Always add `agent-created: true` to new notes
- Bring the indexes up to date before an operation ends (see "Auto-Update Rules")
- Vault work lands on `v4`, the branch that deploys. A session that starts on another
  branch (its own worktree, or the `brain-watch-monthly` task's `kb-watch/YYYY-MM-DD`
  branch) keeps working there; don't switch branches to reach `v4`.

## Template updates

Brain is an instance of the second brain template, `plipowczan/second-brain-template`
(local clone `../second-brain-template`). `.kb-template.json` records the release it runs
(adopted 2026-12-09 at `0.4.1`, upgraded the same day to `0.6.1`) and a hash of every
template file as installed. `.kb-manifest.json` says which files are the template's.
Template work — its `CHANGELOG.md` discipline and releases included — happens in a session
whose working directory is that repo (rules: its `CONTRIBUTING.md`), never from here.

- **Updates arrive through `/b:upgrade`** (`.claude/skills/brain-upgrade/`): a dry run with
  the changelog, one review table, apply, one commit per cycle, never a note in `content/`.
  Read `CHANGELOG.md` → "Existing bases" for the steps a release asks for afterwards.
- **Changing a shared skill, agent, hook or test:** change it in the template, release it,
  then run `/b:upgrade` here. Do not edit a template file in brain: the edit makes it
  brain's own, and every later upgrade can only ask about it (`keep (yours)`, CONFLICT).
- **Template files brain keeps as its own.** `package.json`, `.npmrc` and `.prettierrc`
  (Quartz's), `.gitignore` and `.github/workflows/kb-maintain.yml` differ from the
  template's on purpose: answer `keep` when an upgrade asks about them.
- **Brain's own files in the template's folders stay untouched**: an upgrade plans only
  files the template ships or once shipped. Among them: `.claude/skills/AGENTS.md`, the
  `openspec-*` skills and `/opsx:*` commands (in `.claude/`, `.agents/skills/` and
  `.github/`), `sop-creator`, the caveman skills in `.agents/skills/`, and
  `.github/workflows/deploy.yaml`.
- **`AGENTS.md` and `CLAUDE.md` are brain's own.** Brain has no `.kb-onboard.json`, so an
  upgrade cannot re-render them from `AGENTS.template.md`; it warns, and names old commands
  or paths they still mention. When a release changes `AGENTS.template.md`, port what
  applies here by hand (`git -C ../second-brain-template diff vOLD vNEW -- AGENTS.template.md`).
  The "Limits" section and the `sources:` frontmatter example above came that way.
- **Seeded files are never written by an upgrade:** `content/**`, `README.md` and
  `schema.yml`.
- **What the template added to every session:** the SessionStart hook in
  `.claude/settings.json` (and `.codex/hooks.json` for Codex) runs
  `.claude/hooks/load_vault_map.py`, which puts `vault-map.md` in context. The template's
  `.githooks/pre-commit` (blocks a commit when lint finds missing frontmatter or schema
  violations) runs only after
  `git config core.hooksPath .githooks`, which brain has not set.
- **Tests of the template's skills:** `python tests/run_tests.py` and
  `python tests/run_skill_tests.py`. `.github/workflows/tests.yml` runs them only for
  `main`, so in brain (branch `v4`) only by hand from the Actions tab.

## DOX doc tree (code / harness layer)

The code layer has no index, so it is documented as a DOX tree: one `AGENTS.md` per code
folder, mirroring the structure. Applies **only** to code — never to `content/` (see the
two-regime table above).

- **Read before edit.** Before changing code in a folder below, read that folder's `AGENTS.md`.
- **Update after edit.** After the change, update the same `AGENTS.md` so it stays true.
- **Propagate up.** Cross-cutting conventions go into this root file so they apply tree-wide.

### Child docs index

- [`brain-mcp/AGENTS.md`](brain-mcp/AGENTS.md) — TypeScript MCP server exposing vault search
- [`.claude/skills/AGENTS.md`](.claude/skills/AGENTS.md) — the workflow skills (ingest, compile, qa, lint, …)
- [`.claude/agents/AGENTS.md`](.claude/agents/AGENTS.md) — custom sub-agents skills dispatch (e.g. `web-search-agent` for the `research*` suite)
- `quartz/` — vendored Quartz 4; off-limits, no local doc
- `content/` — governed by the index protocol, NOT by AGENTS.md
