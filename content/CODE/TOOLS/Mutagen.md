---
title: "Mutagen"
date: 2026-12-04
enableToc: true
openToc: true
tags: ["tool", "devops", "file-sync", "remote-development", "containers", "open-source"]
type: tool
sources: ["_raw/processed/2026-12-04_mutagen-synchronization.md"]
agent-created: true
summary: "Near-real-time file sync and network forwarding between local and remote or container endpoints, with four sync modes; owned by Docker, MIT with SSPL parts"
repo: "https://github.com/mutagen-io/mutagen"
homepage: "https://mutagen.io/"
---

# Mutagen

🗒️ [Mutagen](https://mutagen.io/) lets local tools (editor, browser, terminal) work against code on a remote server or in a container, through file synchronization and network forwarding. It belongs to Docker. Last commit seen: 2026-04-22 (checked 2026-12-04).

## Links

### Description

**Synchronization** combines the rsync algorithm with two-way sync and filesystem watching. A session has two endpoints, **alpha** and **beta**; both can be local, remote, or one of each. It does a three-way merge against the last agreed state.

| Mode | Direction | What happens on conflict |
|---|---|---|
| `two-way-safe` (default) | both | resolved on its own only if no unsynchronized data is lost, otherwise recorded |
| `two-way-resolved` | both | alpha wins |
| `one-way-safe` | alpha to beta | beta's own changes and new files are protected, its deletions are overwritten, the rest is recorded |
| `one-way-replica` | alpha to beta | beta becomes an exact copy of alpha |

🧩 **Limits:** a sync root cannot be a symbolic link, and a tree spanning several filesystems cannot be synchronized.

**Also:** network forwarding (TCP, Unix sockets, Windows named pipes), transports over SSH and Docker, small agent binaries injected on the remote side, a Mutagen-aware Compose and a Docker Desktop extension.

**Licence:** MIT, except the code under `sspl/` (Server Side Public License), which official builds include since v0.17.

### Download or use

```bash
mutagen sync create --sync-mode=two-way-safe <alpha> <beta>
mutagen sync list
mutagen sync monitor
```

Defaults go in `~/.mutagen.yml` under `sync: defaults:`.

## Reasoning for

For the case where code is edited here and runs elsewhere, without committing just to move files across. I have not tested it.

## Alternatives considered

- rsync — one-way transfer without a persistent session
- [[Git]] — moves committed history, not the working tree as it changes

## Resources

- [Synchronization documentation](https://mutagen.io/documentation/synchronization/)
- [mutagen-io/mutagen](https://github.com/mutagen-io/mutagen)
- [[Docker]] — Mutagen's owner

---
Template: [[templates/tool]]
