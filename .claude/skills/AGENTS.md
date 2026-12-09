# AGENTS.md — .claude/skills/

## Purpose

The workflow **skills** that drive this vault. Each vault skill carries the `brain-` name
prefix and has a matching slash command under the `b:` namespace (`.claude/commands/b/`,
e.g. skill `brain-ingest` ↔ command `/b:ingest`); all are described in root `AGENTS.md`
→ "Workflows". Generic utilities and vendored `openspec-*` skills stay unprefixed.

## Structure

One folder per skill, each with a `SKILL.md` (YAML frontmatter: `name`, `description` +
body: "When to use" trigger phrases + "Workflow" steps). The frontmatter `name` MUST equal
the folder name. Some skills carry a `scripts/` subfolder (`brain-curate`, `brain-export`,
`brain-gaps`, `brain-ingest`, `brain-lint`, `brain-onboard`, `brain-refactor`, `brain-reindex`,
`brain-review`, `brain-upgrade`, `brain-watch`). Workflows are listed in root `AGENTS.md` →
"Workflows".

Core KB skills: `brain-ingest`, `brain-compile`, `brain-qa`, `brain-lint`, `brain-enhance`,
`brain-curate`, `brain-gaps`, `brain-refactor`, `brain-reindex`, `brain-output`,
`brain-export`, `brain-import`, `brain-watch`, `brain-review`, `brain-learn`, `brain-upgrade`.
`brain-onboard` scaffolds a new base and is not for this vault. Plus `openspec-*` (OPSX
workflow) and general utilities.

**Whose skill is it.** Every `brain-*` skill and `excalidraw-diagram` is the template's
(`.kb-manifest.json` → `owned`; `.kb-template.json` holds the hash of each file as
installed). `openspec-*`, `sop-creator` and this `AGENTS.md` are brain's own: the template
never ships them, so `/b:upgrade` leaves them alone.

Bundle transfer pair: `brain-export` packs notes into a `brain-pack-*.zip` (read-only for
the vault — no note writes, no index updates); `brain-import` brings a bundle into this
vault (writes notes + all 3 indexes + a report, hard budget of ≤2 user prompts per run).
Both use `brain-export/scripts/bundle.py` (`pack`/`unpack`/`same`) — the deterministic
bundle format v1 tool; tests in `brain-export/scripts/test_bundle.py`.

Export privacy levels: default `me` = verbatim, 2 prompts, writes nothing but the zip;
`--public` = redaction pipeline (default policy + optional `content/_privacy.md`
overrides + the always-cut terms of the git-ignored `content/_privacy.local.md`, listed by
`privacy_sweep.py --terms` → verdict table include/redact/exclude as the 3rd prompt →
verification nets: `brain-export/scripts/privacy_sweep.py` pattern and private-term scan +
fresh-context adversarial audit) and writes one local report to `content/_outputs/reports/`
— the sole exception to export's read-only rule. The report never quotes a private term
(it is committed). The shipped bundle carries no redaction trace. Redaction works on
scratchpad copies; source notes stay byte-identical.

## Rules

- **Editing a skill = editing behavior.** Keep `SKILL.md` frontmatter `description` trigger-rich (it is how the skill is matched) and the Workflow steps executable.
- Skills respect the vault contracts in root `AGENTS.md`: start from `vault-map.md` (a workflow that names its note or only runs a script can skip it), cite wikilinks, bring all 3 indexes up to date before the operation ends ("Auto-Update Rules": `build_indexes.py`, then one Recent Changes line), add `agent-created: true` to new notes, and land vault work on `v4` (a session that starts on its own worktree branch stays there).
- **Template skills change in the template, not here.** Change a `brain-*` skill in `../second-brain-template` (a session with cwd there, with its `CHANGELOG.md` entry and a release), then run `/b:upgrade` here. An edit made here makes the file brain's own: the next upgrade shows it as `keep (yours)` or a CONFLICT and can no longer update it silently. The notes on template skills below describe the code as of the release in `.kb-template.json`.
- `brain-ingest/scripts/yt_fetch.py` finds yt-dlp itself (`resolve_yt_dlp_cmd`): `$YT_DLP_CMD` as given, then a `yt-dlp` on PATH that passes a `--version` start-up check, then the `yt_dlp` module under the running interpreter. That last step runs `python -c _RUN_MODULE` (`runpy` with the current directory dropped from `sys.path`), not `python -m yt_dlp`: ingest runs inside the vault, and `-m` would prefer a `yt_dlp.py` lying in that folder over the installed package (`-P` does the same, but only from Python 3.11). The start-up check exists because Windows Smart App Control blocks pip's unsigned `yt-dlp.exe` (`WinError 4551`) while the signed `python.exe` runs. Every yt-dlp call goes through `_yt_dlp()`, so a new call must not hardcode `"yt-dlp"`, and must catch `OSError` into `YTFetchError` via `_cannot_start()` (an unprobed `$YT_DLP_CMD` that can't start then exits 3, not a traceback). `process_url` rebuilds the URL from the checked video id before any yt-dlp or Whisper call, so a pasted `?v=A&v=B`, redirect or `&list=` never reaches yt-dlp. Caption languages come from the metadata (`caption_langs`): per preferred language, manual subs, then `<lang>-orig`, then plain `<lang>`. Do not go back to requesting plain `en` blindly. On a video with dubbed audio, yt-dlp puts every dub's ASR, machine-translated, under `en` and downloads a translation (`tlang`), which YouTube refuses with HTTP 429. `parse_vtt` drops the lines a cue repeats from the cue before it (YouTube's rolling auto-captions), and a whitespace-only line does not end a cue. Tests: `python -m unittest` in `brain-ingest/scripts/` (`test_yt_fetch.py` + `test_yt_fetch_start.py`); the two integration tests need the network and skip when no yt-dlp is found.
- **Quality guards (since template 0.3.0).** Five template skills follow one set of conventions; a change to any of them (in the template) keeps them in step:
  - **Contradictions are marked, never resolved by the agent.** `brain-ingest`, `brain-enhance` and `brain-compile` keep the earlier claim and add a `> [!contradiction] <subject>` callout with both claims and their sources. The callout type is always the English word `contradiction`; only the owner decides which claim holds. `brain-qa` shows both sides of a callout and counts an unresolved one as a gap; `lint_scan.py` counts callouts per note (`contradiction` warning), skipping fenced code blocks.
  - **Sources.** A note records raw sources in `source:` (one value) or `sources:` (a list) with the final `_raw/processed/` archive path, never `_raw/inbox/`. Ingest picks the archive path (with `-2`, `-3` on a name clash) before it writes. `lint_scan.py` reads both fields in every YAML form (scalar, block list with or without indent, one-line or multi-line flow list, trailing `# comments`) and reports each `_raw/` path that does not exist as the `missing_source_file` warning, with `fix=` (one archived copy) or `candidates=` (several). `brain-curate` reads tool URLs from either field.
  - **Ingest asks once.** Phase 1 reads every source, maps it against the vault and sends one plan message (with the cluster question, if any); nothing but Phase 0 transcripts is written before the reply. `--batch` skips the plan. A run with no person present and no `--batch` stops at the plan.
  - **Q&A saves by default.** Substantive answers go to `content/_outputs/answers/YYYY-MM-DD_<topic>.md` (never overwriting) with a "rests on" and a "gaps" section and a numeric `gaps:` field; `brain-gaps/scripts/gaps.py` lists answers with `gaps:` above zero (`answer_gaps`). `--no-save` saves no answer file: every headless caller must pass it (the `/brain` query in `agentic-ai-private` does). The question is still logged (since template 0.6.0): one row of counts in `content/_outputs/questions.md` via `brain-reindex/scripts/oplog.py`; a caller without a shell gets a closing `question-log: notes=N gaps=N false_gaps=N saved=0|1` line and appends the row itself.
  - **Lint.** Below 10 notes it stops without a report. `lint_scan.py` output keeps every earlier class and field and adds a `warnings` list (`missing_source_file`, `contradiction`): those are reported apart from issues and never block. Every finding names its next step; the report ends with "Fix first".
  - **`LIMITS.md`** (repo root, a template-owned file that `/b:upgrade` updates; outside `content/`, so not published) is read by `brain-qa` and `brain-lint` before they call the vault sure or clean.
  - Tests: `python -m unittest` in `brain-lint/scripts/`, `brain-gaps/scripts/` and `brain-ingest/scripts/`.
- The `research*` suite dispatches the `web-search-agent` sub-agent in [`../agents/`](../agents/AGENTS.md); `research-deep` also shells out to `brain-research/validate_json.py`. Both use **project-relative** paths — keep them project-scoped. The agents are the template's too and arrive with `/b:upgrade` — see [`../agents/AGENTS.md`](../agents/AGENTS.md).
- `brain-reindex/scripts/build_indexes.py` is a **full deterministic rebuild** — running it twice on an unchanged vault must produce byte-identical indexes apart from the `updated:` stamp. Two consequences: (a) `catalog.md` summaries come from each note's frontmatter `summary:`, so hand-editing `catalog.md` is always overwritten — fix the note, not the index; (b) `## Recent Changes` in `vault-map.md` is a hand-maintained change log that **nothing in the frontmatter records**, so the script preserves an existing section verbatim and only derives one when it is absent. Do not "restore" the old regenerate-always behavior: it silently ate curated narrative and made every scheduled `kb-maintain` run open a no-op PR.
- `brain-research/validate_json.py` accepts **both** `fields.yaml` schema styles: the original `field_categories:`/`category:` and the `/b:research`-emitted `categories:`/`name:`. When no field is marked `required:`, it treats **all** defined fields as required and enforces full coverage (missing field → FAIL, exit 1).

- `brain-watch` comes from the template like the other `brain-*` skills. `scripts/watch.py` is one CLI with five steps: `scan` (cheap pass, read-only: GitHub via `gh api` with an explicit `repos/<owner>/<name>` path on every call, else HTTPS + `GH_TOKEN`; URL check for notes with only `homepage:`) → `outline` → deep pass (the skill dispatches `web-search-agent`, validated with `brain-research/validate_json.py` against `brain-watch/fields.yaml`) → `digest` → `apply` → `report`. Flags fire on a **change** against `content/_outputs/watch/snapshot.json`, never on a state that was already known, so a long-quiet repo is not researched every month. `write_snapshot` keeps the old baseline for a note that was flagged but not researched, so the flag survives to the next run: keep that, or an interrupted deep pass silently loses archive/licence/release flags. Writes are limited to the status box (`MARK` regex: any `> [!kind] Status check YYYY-MM-DD` callout is replaced), `status-checked`, `project-status`, `repo:`/`homepage:`/`watch:` (only when missing, or `repo:` on a researched rename) and the snapshot; `apply` twice on the same inputs is a no-op. The privacy guard reads the "Always cut" section of `content/_privacy.md` and of the git-ignored `content/_privacy.local.md`, matches each term also in its slug forms (`Acme Labs` → `acmelabs`, `acme-labs`) and, when that leaves at least four letters, in a folded form without Polish letters (`ł`→`l`, then NFKD minus combining marks: `Łąka Wiśnia` → `laka-wisnia`), and holds back status boxes, seeds and report lines that match. `brain-export/scripts/privacy_sweep.py` has the same `fold()`/`term_forms()`, and `test_privacy_sweep.py` checks the two agree: change both together. Everything web-derived that `apply` or `report` writes goes through `safe_md()` (results, overrides, `digest.json` again at `apply` since it may be translated, GitHub text in the report): it escapes `<`, `>` and character references, keeps a link only to a URL that passes `safe_url()` (plain http(s)), turns an image into a link, keeps a `[[wikilink]]` only as a plain link to a tracked note, and breaks `==`, `%%`, `#tag`, `[[`/`![[` and link definitions, because Quartz's OFM plugin rebuilds raw HTML from those after entities are decoded (escaping alone is not enough). Kept URLs and wikilinks are held out of those rules and put back last, so what lands next to them is the risk: a bare URL with `==` in it stays text, `!` is spaced off a link, and a kept `[[wikilink]]` never touches `!`, `\`, `(` or `[` (embed, link label). It is idempotent; keep it so, since a line can pass through it twice. `render_box` must make any `digest.json` safe on its own, since that file can be edited between the two passes; for the same reason `apply` checks the private terms again and holds back a note whose `liveness` is not in the vocabulary. Check private terms on the raw text, before `safe_md`: escaping can split a term (`Team #2` gets a no-break space). The report's `esc`/`cell` take the terms for that. A new field written to a note or the report must go through it too. The snapshot is committed: a repo or URL key that matches a private term is stored as `private:` + an HMAC keyed with the sorted terms (`snapshot_key`), a value that matches one is dropped (`public_entry`), and the baselines also look up the plain key from older runs. Tests: `python -m unittest` in `brain-watch/scripts/` (no network; GitHub is faked).

## Verify

Dry-run the skill's trigger on a sample input; for index-touching skills, confirm `vault-map.md` / `catalog.md` / `graph.md` stay consistent (or run `/b:reindex`).
