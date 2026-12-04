# Mutagen: file synchronization

- URL: https://mutagen.io/documentation/synchronization/
- Fetched: 2026-12-04
- Capture: condensed from the documentation page via WebFetch (summary, not verbatim), plus the introduction page, licence and repo metadata, each listed under its own URL.

## Synchronization page

Combines the rsync algorithm with bidirectional sync and low-latency filesystem watching; designed for near-real-time code sync between a local machine and a remote container, also suited to large binaries.

- A session has two endpoints, alpha and beta (both local, one remote, or both remote with the local machine as proxy).
- A sync root cannot be a symbolic link; trees spanning filesystem boundaries cannot be synchronized.
- Three-way merge against the last agreed state; each change triggers scan, reconcile, stage, apply.

| Mode | Direction | Conflicts |
|---|---|---|
| `two-way-safe` (default) | both | auto-resolved only when no unsynchronized data is lost; otherwise recorded |
| `two-way-resolved` | both | alpha always wins |
| `one-way-safe` | alpha to beta | beta's modifications and creations are protected, its deletions overwritten; unresolved conflicts recorded; extra beta content ignored |
| `one-way-replica` | alpha to beta | beta becomes an exact replica |

- Mode: `-m` / `--sync-mode`, or `sync: defaults: mode:` in `~/.mutagen.yml`.
- To resolve a conflict, delete the content on the side that should lose.
- Commands: `mutagen sync create | list | monitor | flush | pause | resume | terminate`.
- Further pages cover ignores, permissions, symlinks, watching, staging, size limits and safety mechanisms (not captured).

## Introduction page

Source: https://mutagen.io/documentation/introduction/ , fetched 2026-12-04.

- Lets local editor, browser and terminal work against remote environments. Two parts: file synchronization and network forwarding (TCP, Unix sockets, Windows named pipes).
- Transports: SSH, Docker, local. Small agent binaries are injected via `scp` / `docker cp`.
- Also a Mutagen-aware Compose, a Docker Desktop extension and a project format.
- Described as free and open source. Banner: "Mutagen is Joining Docker!"; footer "(c) 2016 - 2025 Docker, Inc."

## Licence and repo

Sources: https://raw.githubusercontent.com/mutagen-io/mutagen/master/LICENSE and https://api.github.com/repos/mutagen-io/mutagen , fetched 2026-12-04.

- MIT, except code under `sspl/` (Server Side Public License), included by default in official builds from v0.17.
- 4627 stars, not archived, last commit 2026-04-22.
