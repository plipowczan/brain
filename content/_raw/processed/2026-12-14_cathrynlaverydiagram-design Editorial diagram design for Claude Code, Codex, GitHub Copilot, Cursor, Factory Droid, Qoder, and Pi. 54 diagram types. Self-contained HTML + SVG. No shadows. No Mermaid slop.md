---
title: "cathrynlavery/diagram-design: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop."
source: "https://github.com/cathrynlavery/diagram-design"
author:
published:
created: 2026-12-08
description:
tags:
  - "clippings"
---
**An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand.  
54 diagram types. No shadows. No Mermaid slop.**

[![cathrynlavery/diagram-design on Trendshift](https://camo.githubusercontent.com/f10a2ef2187b6e91ff867c16c1cef2709996a8fd9503acc79edb45b90f179f61/68747470733a2f2f7472656e6473686966742e696f2f6170692f62616467652f7265706f7369746f726965732f3236313431)](https://trendshift.io/repositories/26141)

**[Website](https://diagramdesign.dev/) · [Gallery](https://cathrynlavery.github.io/diagram-design/) · [Changelog](https://github.com/cathrynlavery/diagram-design/blob/main/CHANGELOG.md)**

[Install](#install) · [What it makes](#what-it-makes) · [Quickstart](#quickstart) · [Match your brand](#onboarding-make-it-look-like-your-brand) · [Import](#import-from-drawio-mermaid-excalidraw-or-plantuml) · [Export](#export-to-png--svg) · [Contributing](#contributing)

`npx skills add cathrynlavery/diagram-design`

![A prompt typed into an agent session becomes a finished architecture diagram, then a plain first-pass diagram is redrawn with the skill, then the gallery of diagram types](https://github.com/cathrynlavery/diagram-design/raw/main/docs/hero/demo.gif)

Ask your agent in plain words:

- *"Make me an architecture diagram of my app: frontend, backend, database, Redis cache."*
- *"I need a quadrant showing Q2 projects by impact vs effort."*
- *"Give me a sequence of a bearer call with token refresh on 401."*
- *"Onboard diagram-design to [https://yoursite.com](https://yoursite.com/) "* (pulls your palette and fonts so every diagram after this one matches your site)

The agent picks the type, states its plan, and writes one `.html` file you can open by double-clicking.

---

## Install

Works with any host that reads Agent Skills, including Cursor, Claude Code, Codex, Qoder, GitHub Copilot, Gemini CLI, Cline, Windsurf and Amp:

```
npx skills add cathrynlavery/diagram-design
```

In Claude Code, the plugin marketplace gets you updates and the slash commands:

```
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

Official builds come only from this repository. LittleMight, Cathryn Lavery's company, publishes the plugin directory listings; a listing under any other name is an unofficial copy. [PRIVACY.md](https://github.com/cathrynlavery/diagram-design/blob/main/PRIVACY.md) lists what the skill sends over the network.

**Claude Code**: turn on auto-update

After installing, run `/plugin`, open **Marketplaces**, select **diagram-design**, and choose **Enable auto-update**. Claude Code disables auto-update by default for third-party marketplaces; after this toggle, it refreshes the marketplace and installed plugin in the background after startup. Run `/reload-plugins` when prompted, or let the next session load the update.

**Claude Desktop**

Claude Desktop's skill upload rejects a ZIP with more than 200 files, so the full `skills/diagram-design/` tree cannot be imported as-is. From a checkout, build a bounded ZIP:

```
python3 scripts/build-claude-skill-zip.py
```

That writes `dist/diagram-design-claude-skill.zip` (gitignored). In Claude Desktop, open **Customize → Skills**, choose **Upload a skill**, and select that file. The archive is a top-level `diagram-design/` folder with `SKILL.md` at its root. It includes the references, packaged scripts, templates, and the default-light examples the skill copies or opens; it leaves out the gallery page and the dark, full, and animated example variants that the website and CI use.

If a later GitHub release attaches this ZIP, you can download that instead of building it. Rebuild from this repository after you pull updates.

**Cursor**, Cline, Gemini CLI, Windsurf, Amp, Zed, Warp, Roo, Kilo and other Agent Skills hosts

The cross-agent [`skills` CLI](https://skills.sh/) resolves this repository, detects `skills/diagram-design/SKILL.md`, and installs the whole skill (`references/`, `assets/`, `scripts/`) into every host root you select, including Cursor's:

```
npx skills add cathrynlavery/diagram-design
```

When the selected roots resolve to more than one skills directory, the CLI asks for an installation method and recommends **Symlink**: one canonical copy, linked into each root, so a later update reaches all of them at once. Pass `--copy` for independent copies per host instead. A selection that resolves to a single directory is copied, because the distinction is immaterial there. Where symlinks are unavailable (Windows without Developer Mode) the CLI falls back to copies and reports which roots it copied.

This is a standalone install, separate from the marketplaces below: it does not follow marketplace updates automatically. Pull merged updates with `npx skills update diagram-design`. It also installs the Agent Skill only, so the `/export-diagram`, `/import-mermaid`, `/import-plantuml`, `/profile`, and `/doctor` command surfaces stay with the native packages. On a host that has one of the marketplaces below, prefer the marketplace.

> **One-time migration:** an existing standalone `npx skills add` copy will not start following the Codex marketplace automatically. Remove that standalone copy, then use the Codex marketplace commands. Likewise, uninstall a personal Cowork copy and reinstall Diagram Design from your organization's marketplace. Future marketplace version bumps then flow through each client's native update path.

**Codex**
```
codex plugin marketplace add cathrynlavery/diagram-design
codex plugin add diagram-design@diagram-design
```

Codex refreshes configured Git marketplaces at startup. To fetch immediately, run `codex plugin marketplace upgrade diagram-design` and start a new session.

**Qoder**

Clone the repository, validate the native plugin, and install it locally:

```
git clone https://github.com/cathrynlavery/diagram-design.git
qoder plugins validate ./diagram-design
qoder plugins install ./diagram-design
qoder plugins list
```

Qoder loads the canonical `skills/diagram-design/` tree and the shared command definitions directly; no Qoder-specific copy is maintained. For Qoder IDE, build a bounded ZIP from the tracked plugin surfaces and import it through **Extensions → Plugins → Add Plugins → Upload Plugin**:

```
git -C diagram-design archive --format=zip \
  --output=../diagram-design-qoder.zip HEAD \
  .qoder-plugin commands skills LICENSE
```

Start a new task after installing or updating the plugin.

**GitHub Copilot**
```
copilot plugin marketplace add cathrynlavery/diagram-design
copilot plugin install diagram-design@diagram-design
```

Copilot installs the shared Diagram Design skill plus its doctor, export, import, and profile capabilities from the existing repository marketplace. Confirm discovery with `copilot skill list` (or `/skills` in an interactive session), then ask for a diagram in natural language. To fetch a merged update, run `copilot plugin marketplace update diagram-design`, then `copilot plugin update diagram-design@diagram-design`.

**Factory Droid**
```
droid plugin marketplace add https://github.com/cathrynlavery/diagram-design
droid plugin install diagram-design@diagram-design --scope user
```

Droid tracks Git plugins by commit rather than the manifest's display version. To fetch a merged update, run `droid plugin marketplace update diagram-design`, then `droid plugin update diagram-design@diagram-design --scope user`, and start a new session.

**Claude Cowork** (organization marketplace)

Organization GitHub marketplaces currently require a private or internal repository, so first mirror this public repository into one owned by your organization. In **Organization settings → Plugins**, choose **Add plugin → GitHub**, connect that mirror, and enable **Sync automatically** from the marketplace menu. Automatic sync runs when a pull request containing a plugin version bump is merged to the mirror's default branch; direct pushes do not trigger the webhook. Install Diagram Design from the resulting organization marketplace.

**Pi**
```
pi install https://github.com/cathrynlavery/diagram-design
```

Run `/reload` in an open Pi session. Pi makes the skill available for matching diagram requests; use `/skill:diagram-design` to invoke it explicitly. Pi also loads the `/export-diagram`, `/import-mermaid`, `/import-excalidraw`, `/import-plantuml`, `/profile`, and `/doctor` prompt templates. The unpinned Git install is intentional: Pi has no automatic package refresh, so run `pi update --extensions` to pull merged updates.

**Kiro**

Import the Agent Skill from the repository subdirectory URL:

```
https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design
```

Kiro copies imported skills into `.kiro/skills/` for a workspace or `~/.kiro/skills/` globally, so re-import the URL to pick up updates. Custom agents that declare resources should include `skill://diagram-design/**/SKILL.md`.

**OpenCode**

Copy or symlink `skills/diagram-design/` to `.opencode/skills/diagram-design` in a project or `~/.config/opencode/skills/diagram-design` globally. OpenCode has no Diagram Design marketplace package; copied installs update only when you replace the directory from a newer checkout.

**Editable install** (customize the style guide in a clone)

Managed installs are convenient, but changes to `references/style-guide.md` may be replaced by package updates. Saved profiles in `~/.diagram-design/profiles/` survive updates, and projects with a `.diagram-design` marker are unaffected. Clone the repo and install the local path if you plan to customize the working style guide directly:

```
git clone git@github.com:cathrynlavery/diagram-design.git ~/code/diagram-design

# Pi: register the checkout as a local package
pi install ~/code/diagram-design

# Claude Code: symlink the inner skill
ln -s ~/code/diagram-design/skills/diagram-design ~/.claude/skills/diagram-design

# Other Agent Skills hosts: create only the roots you use
mkdir -p ~/.agents/skills ~/.cursor/skills ~/.cline/skills ~/.kiro/skills ~/.config/opencode/skills ~/.copilot/skills
ln -s ~/code/diagram-design/skills/diagram-design ~/.agents/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cursor/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cline/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.kiro/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.config/opencode/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.copilot/skills/diagram-design
```

The shared skill lives at `skills/diagram-design/`. Pi discovers it through the repo's standard `skills/` package directory; Claude Code, GitHub Copilot, Codex, Factory Droid, Cursor, and other Agent Skills-compatible tools use the same files.

---

## How it compares

|  | Mermaid / PlantUML | draw.io / Excalidraw | Diagram Design |
| --- | --- | --- | --- |
| You make it by | Writing text | Dragging shapes by hand | Describing it to your agent |
| Layout | Automatic | Manual | Placed by the agent on a 4px grid, with CI checks for overlaps and clipping |
| Look | The renderer's theme | Whatever you draw | One opinionated editorial style, matched to your brand |
| Output | Text that renders on GitHub | An editable `.drawio` or `.excalidraw` file | One HTML file with inline SVG, exportable to SVG or PNG |
| Change it later | Edit the text | Edit the canvas | Ask the agent again, or edit the SVG |
| Existing diagrams |  |  | Redraws Mermaid, draw.io, Excalidraw and PlantUML files |

The downsides are real. Output quality depends on the model you run it with, and the same prompt can lay out differently twice. The result is not an editable source format: there is no text to diff in a pull request and no canvas to drag a box on. For docs that live in Git and change every sprint, Mermaid is still the better fit. Diagram Design is for the diagram you are going to publish.

---

## Why I built it

I wanted diagrams I actually liked for my blog posts on [littlemight.com](https://littlemight.com/). Every time I needed one, whether an architecture sketch, a flowchart, or a pyramid of what matters most, I'd ask Claude and get back a generic rounded-box thing that looked nothing like the rest of the site. I'd either fight with Figma for 30 minutes or skip the diagram.

The model already understood the content. What it was missing was taste, so I wrote the taste down: one accent color for the one or two things that matter, 1px hairlines, no shadows, every coordinate on a 4px grid.

> *The highest-quality move is usually deletion.* Every node earns its place. The accent color is reserved for the 1 or 2 things the reader should look at first. Target density: 4/10.

---

## What it makes

54 diagram types, each in three static variants: minimal light, minimal dark, and full-editorial. Open any of them directly in a browser. There is no build step, JavaScript, or external image dependency.

| [![Architecture](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/architecture.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/architecture.png)<br>**Architecture**<br><sub>Components + connections</sub> | [![IT current-state](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/it-state.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/it-state.png)<br>**IT current-state**<br><sub>Legacy landscape + modernization</sub> | [![Flowchart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/flowchart.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/flowchart.png)<br>**Flowchart**<br><sub>Decision logic</sub> |
| --- | --- | --- |
| [![Sequence](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/sequence.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/sequence.png)<br>**Sequence**<br><sub>Messages over time</sub> | [![State machine](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/state.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/state.png)<br>**State machine**<br><sub>States + transitions</sub> | [![ER](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/er.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/er.png)<br>**ER / data model**<br><sub>Entities + fields</sub> |
| [![Timeline](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/timeline.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/timeline.png)<br>**Timeline**<br><sub>Events on an axis</sub> | [![Swimlane](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/swimlane.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/swimlane.png)<br>**Swimlane**<br><sub>Cross-functional flow</sub> | [![Quadrant](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/quadrant.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/quadrant.png)<br>**Quadrant**<br><sub>Two-axis positioning</sub> |
| [![Radar chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/radar.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/radar.png)<br>**Radar / spider**<br><sub>Multi-axis comparison</sub> | [![Loop](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/loop.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/loop.png)<br>**Loop / flywheel**<br><sub>Reinforcing cycle + shared hub</sub> | [![Nested](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/nested.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/nested.png)<br>**Nested**<br><sub>Hierarchy by containment</sub> |
| [![Tree](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/tree.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/tree.png)<br>**Tree**<br><sub>Parent → children</sub> | [![Org chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/org-chart.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/org-chart.png)<br>**Org chart**<br><sub>Ownership + routing</sub> | [![Layer stack](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/layers.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/layers.png)<br>**Layer stack**<br><sub>Stacked abstractions</sub> |
| [![Venn](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/venn.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/venn.png)<br>**Venn**<br><sub>Set overlap</sub> | [![Pyramid](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/pyramid.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/pyramid.png)<br>**Pyramid / funnel**<br><sub>Ranked hierarchy or drop-off</sub> | [![Bar chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/bar.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/bar.png)<br>**Bar chart**<br><sub>Categorical comparison</sub> |
| [![Treemap](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/treemap.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/treemap.png)<br>**Treemap**<br><sub>Part-of-whole by area</sub> | [![Line chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/line.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/line.png)<br>**Line chart**<br><sub>Trends over time</sub> | [![Gantt](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/gantt.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/gantt.png)<br>**Gantt**<br><sub>Tasks + phases on a timeline</sub> |
| [![Scatter plot](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/scatter.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/scatter.png)<br>**Scatter plot**<br><sub>Distribution + correlation</sub> | [![High-Level](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/high-level.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/high-level.png)<br>**High-Level**<br><sub>End-to-end stack on a cluster</sub> | [![Process](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/process.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/process.png)<br>**Process**<br><sub>Multi-actor sequential workflow</sub> |
| [![Medallion](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/medallion.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/medallion.png)<br>**Medallion**<br><sub>Multi-tier data storage</sub> | [![Data flow](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/data-flow.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/data-flow.png)<br>**Data flow**<br><sub>Role-scoped pipeline steps</sub> | [![DP integration](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/dp-integration.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/dp-integration.png)<br>**DP integration**<br><sub>Sources → core → consumers</sub> |
| [![DP security matrix](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/dp-security-matrix.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/dp-security-matrix.png)<br>**DP security matrix**<br><sub>Per-role access permissions</sub> | [![Sankey](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/sankey.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/sankey.png)<br>**Sankey**<br><sub>Quantities that split + merge</sub> | [![Fishbone](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/fishbone.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/fishbone.png)<br>**Fishbone**<br><sub>Grouped causes → one effect</sub> |
| [![Wardley map](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/wardley.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/wardley.png)<br>**Wardley map**<br><sub>Value chain × evolution</sub> | [![Kanban](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/kanban.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/kanban.png)<br>**Kanban**<br><sub>Work in progress by state</sub> | [![User journey](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/journey.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/journey.png)<br>**User journey**<br><sub>Stages, actions + sentiment</sub> |
| [![Deployment](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/deployment.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/deployment.png)<br>**Deployment**<br><sub>Zones, hosts + artifacts</sub> | [![Dependency graph](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/dependency.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/dependency.png)<br>**Dependency graph**<br><sub>Fan-in, ranks + cycles</sub> | [![UML class](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/uml-class.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/uml-class.png)<br>**UML class**<br><sub>Classes, operations + typed relations</sub> |
| [![Story map](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/story-map.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/story-map.png)<br>**Story map**<br><sub>Backbone × release slices</sub> | [![Database schema](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/db-schema.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/db-schema.png)<br>**Database schema**<br><sub>Physical tables + column FKs</sub> | [![Polar chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/polar.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/polar.png)<br>**Polar chart**<br><sub>Cyclic magnitude · linear radius</sub> |
| [![Waterfall](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/waterfall.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/waterfall.png)<br>**Waterfall**<br><sub>Running total + signed bridges</sub> | [![Architecture delta](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/architecture-delta.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/architecture-delta.png)<br>**Architecture delta**<br><sub>Before · Changes · After topology</sub> | [![Exploded axonometric](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/exploded.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/exploded.png)<br>**Exploded axonometric**<br><sub>Parts pulled apart on one axis</sub> |
| [![Axonometric plan](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/axonometric-plan.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/axonometric-plan.png)<br>**Axonometric plan**<br><sub>Rooms and buildings on one plate</sub> | [![Heatmap](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/heatmap.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/heatmap.png)<br>**Heatmap**<br><sub>Value per row × column cell</sub> | [![Service blueprint](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/service-blueprint.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/service-blueprint.png)<br>**Service blueprint**<br><sub>Frontstage and backstage on a shared stage grid</sub> |
| [![SBGN](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/sbgn.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/sbgn.png)<br>**SBGN**<br><sub>Species, processes + compartments</sub> | [![Requirement traceability](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/requirement-traceability.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/requirement-traceability.png)<br>**Requirement traceability**<br><sub>Requirements → design → verification</sub> | [![Event modeling](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/event-modeling.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/event-modeling.png)<br>**Event modeling**<br><sub>Commands → events → read models</sub> |
| [![Steps](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/steps.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/steps.png)<br>**Steps**<br><sub>Numbered stages on one ordered rail</sub> | [![Unit Grid](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/unit-grid.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/unit-grid.png)<br>**Unit Grid**<br><sub>Equal discrete units</sub> | [![Schedule network](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/schedule-network.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/schedule-network.png)<br>**Schedule network**<br><sub>Critical paths and total float</sub> |
| [![Git graph](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/git-graph.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/git-graph.png)<br>**Git graph**<br><sub>Branches, merges and tags</sub> | [![Packet structure](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/packet-structure.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/packet-structure.png)<br>**Packet structure**<br><sub>Bit positions and field widths</sub> | [![Procedure chart](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/procedure-chart.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/procedure-chart.png)<br>**Procedure chart**<br><sub>People and paperwork, AFMAN 38-102 symbols</sub> |

Several types have named variants that share their reference: Line covers slopegraph, ridgeline, streamgraph and bump; Scatter covers bubble, beeswarm and box plot; Treemap covers marimekko; Dependency covers arc diagram.

Architecture can nest administrative bands and traffic boxes in one snapshot when the hierarchy itself is the claim: dashed rx=4 bands for billing and permissions, solid rx=8 boxes for networks, and managed services outside every subnet. See the [containment example](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-architecture-containment.html) and [type-architecture.md](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/type-architecture.md).

Architecture delta compares synchronized topologies through a Before · Changes · After ledger of added, removed, changed, moved, and rewired objects. See its [reference](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/type-architecture-delta.md) and [order-fulfilment example](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-architecture-delta.html). Attribute-only comparisons remain tables; a single snapshot uses Architecture.

Exploded axonometric draws one object in 2:1 dimetric projection with its parts lifted apart at equal gaps: a [phone teardown](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded-phone.html), an [unboxing](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded-unboxing.html), an [app stack](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded.html), an [AI agent stack](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded-ai-stack.html), or a [mechanical keyboard](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded-keyboard.html). Every coordinate comes from one projection function, and the [animated phone](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-exploded-phone-animated.html) opens assembled and explodes once. See its [reference](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/type-exploded.md).

Axonometric plan uses the same projection for one floor or one site: walls cut at desk height so every room reads from a single view, or buildings on a campus tagged by build phase. See the [office floor](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-axonometric-plan.html), the [campus](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-axonometric-plan-campus.html), the [coffee shop](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-axonometric-plan-coffee-shop.html), the [fulfillment floor](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-axonometric-plan-warehouse.html), the [phased campus animation](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-axonometric-plan-campus-animated.html), and the [reference](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/type-axonometric-plan.md).

SBGN draws a biological process as a bipartite species/process map: macromolecules and process squares inside a compartment, with consumption, production, reversible, and modulation arcs. See the [carotenoid cleavage example](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-sbgn.html) and its [reference](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/type-sbgn.md). Architecture and Nested remain the types for runtime systems and containment without reactions.

**Browse the live gallery:** [cathrynlavery.github.io/diagram-design](https://cathrynlavery.github.io/diagram-design/), or open [`skills/diagram-design/assets/index.html`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/index.html) locally to flip through every diagram with light / dark / full-editorial tabs. Each type has one number, 01 to 54; its variants and worked examples carry the same number with a letter. The searchable diagram navigation starts open; click the preview to collapse it and use **Diagrams** to reopen it. The active diagram name and variant controls stay visible.

---

## Onboarding: make it look like your brand

The whole point is editorial diagrams in **your** colors and typography, not a generic template.

Out of the box, diagrams render in a **jet-black + tangerine** palette (white-smoke paper, jet-black ink, a darkened tangerine accent that clears 4.5:1 contrast as text, blue-slate muted, silver hairlines). Good enough to screenshot straight away. Sixty seconds of onboarding is better: the skill pulls your brand from your website and applies it across every diagram.

### The flow

```
You:     "onboard diagram-design to https://yoursite.com"
Agent:   → fetches the homepage
         → extracts the dominant palette + font stack
         → maps detected values to semantic roles:
             paper, ink, muted, accent, link
         → shows a proposed diff
         → writes your tokens to references/style-guide.md
You:     "yes, apply it"
```

Every new diagram now uses your colors. Your website's paper color becomes the diagram background. Your CTA color becomes the focal accent. Your body font stack becomes the node label family.

Brand matching also emits a fidelity receipt: sampled URLs, exact color roles, font families and weights, font source URLs, and any fallback. Public site fonts are used directly and verified after rendering rather than silently replaced with generic system fonts.

### What gets extracted

| Detected from your site | Becomes |
| --- | --- |
| `<body>` background | `paper` token |
| Primary text color | `ink` token |
| Secondary / caption text | `muted` token |
| Cards or containers | `paper-2` token |
| Most-used brand color (CTA, link, heading) | `accent` token |
| `<h1>` font family | `title` font |
| `<body>` font family | `node-name` font |
| `<code>` / `<pre>` font | `sublabel` font |

### Contrast checks happen automatically

Before writing tokens, the skill verifies WCAG AA contrast on `ink` over `paper`. If your site has a color that fails contrast at diagram sizes (9 to 12px), it proposes an adjusted value and explains why. The default skin is held to the same contract in CI: text roles clear 4.5:1 and essential marks clear 3:1 on both light and dark paper.

### Accessible by default

Every diagram template gives the inline SVG an accessible name and description: `role="img"`, a resolving `aria-labelledby`, and first-child `<title>` / `<desc>` slots. IDs are prefixed per diagram and variant, so multiple SVG exports can be safely inlined on one page without duplicate accessible-name IDs. Decorative specimen icons are hidden from assistive technology instead.

### Offline fonts

By default a diagram loads Instrument Serif, Geist and Geist Mono from Google Fonts, the only network request it makes. Ask for **system fonts** (or set the font source to `system` in your style guide) and the file makes no network requests at all: the stacks fall back to the platform's own serif, sans and monospace faces. See [Font source](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/style-guide.md#font-source).

### Manual override

Prefer to set tokens by hand? Open [`skills/diagram-design/references/style-guide.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/style-guide.md) and edit the table. Everything downstream reads from there: every diagram, the annotation primitive, and the gallery all use semantic role names (`accent`, not a hex value).

### First-run gate

The skill won't silently ship default-skinned diagrams into a branded project. On first use in a new project, it checks if `style-guide.md` has been customized. If not, it pauses and asks:

> *"This is your first diagram in this project. The style guide is still at the default. Want to run onboarding, paste tokens manually, or proceed with default?"*

See [`skills/diagram-design/references/onboarding.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/onboarding.md) for the full spec.

### Working with multiple clients

Onboard a brand once, save the result as a named profile, then add a `.diagram-design` marker containing `profile: <slug>` to each client project. Marker projects read `~/.diagram-design/profiles/<slug>.md` directly, so parallel workspaces can use different brands without overwriting a shared installed `style-guide.md`.

The profile library is shared across Claude Code, Codex, Factory Droid, and Pi. Use `/diagram-design:profile` in Claude Code, `/profile` in Factory Droid or Pi, or ask in natural language in any host. See [`profiles.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/profiles.md) for the storage, marker, and recovery contract.

---

## Quickstart

```
# From a cloned checkout, open the gallery to see every diagram
open skills/diagram-design/assets/index.html       # macOS
xdg-open skills/diagram-design/assets/index.html  # Linux
```

Then ask your agent for a diagram, like the prompts at the top of this page. A sequence with token refresh uses the ALT combined-fragment grammar in `type-sequence.md`; see [`example-sequence-oauth.html`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-sequence-oauth.html).

Operator recipes for editable installs, first diagrams, brand setup, import, export, validation, Windows junctions, and reusable prompts live in [`docs/cookbook.md`](https://github.com/cathrynlavery/diagram-design/blob/main/docs/cookbook.md).

You can also start from a template directly:

```
cp skills/diagram-design/assets/template.html my-diagram.html        # minimal light
cp skills/diagram-design/assets/template-full.html my-diagram.html   # editorial with summary cards
cp skills/diagram-design/assets/template-motion.html my-diagram.html # optional accessible motion
```

### Semantic patterns and optional motion

When behavior matters, the skill chooses a semantic pattern first and a visual type second. The nine routed patterns cover fan-in queues and bottlenecks, repeated stage slots, unstructured-input transformation, paired policy traces, secure paved roads, governance catalogs, compensating security layers, traceable block decomposition, and lifecycle phase maps. Each pattern defines its triggers, primitives, budget, anti-patterns, static fallback, and nearest visual type in [`semantic-patterns.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/semantic-patterns.md).

Motion is optional and does not create another visual type. [`animation.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/animation.md) defines `none`, `reveal`, `step`, and `loop` modes with a complete static first frame, deterministic timing, and controls when interaction is available. Reduced-motion output shows the complete static frame and hides/disables playback controls. Motion HTML uses the exact reviewed controller from `template-motion.html`; arbitrary or modified inline scripts, remote assets, CSS imports, and executable HTML attributes are rejected. The default is `none`: ordinary output remains static and script-free. [`example-policy-trace-animated.html`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/example-policy-trace-animated.html) is the self-contained interactive example.

---

## Import from draw.io, Mermaid, Excalidraw, or PlantUML

Already have diagrams in draw.io / diagrams.net, Mermaid, Excalidraw, or PlantUML? Point the skill at the source and it **redraws** them: same content, this design system, at whatever size the destination needs.

[![Redrawn from a .drawio file](https://github.com/cathrynlavery/diagram-design/raw/main/docs/screenshots/thumbs/import-drawio.webp)](https://github.com/cathrynlavery/diagram-design/blob/main/docs/screenshots/import-drawio.png)

*A 12-node draw.io file redrawn at `balanced` detail for a blog post. The source's six pastel fills became one accent; its hand-dragged coordinates became a 4px grid.*

```
/diagram-design:import-drawio platform.drawio
/diagram-design:import-drawio platform.drawio --size=slide-16x9 --detail=simplified --audience=executive
/diagram-design:import-drawio platform.drawio --detail=faithful --format=png --page=all
/diagram-design:import-mermaid README.md --diagram=all
/diagram-design:import-mermaid architecture.mmd --size=slide-16x9 --detail=simplified
/diagram-design:import-excalidraw whiteboard.excalidraw --size=slide-16x9 --detail=simplified
/diagram-design:import-plantuml sequence.puml
/diagram-design:import-plantuml classes.puml --size=slide-16x9 --detail=simplified
```

Or just ask: *"redraw this drawio file for my deck"*, *"make this Mermaid block editorial"*, *"make this whiteboard sketch presentable"*, *"redraw this PlantUML sequence"*, or *"この Mermaid をスライド用にきれいにして"*.

Reads the common containers draw.io writes (`.drawio`, `.drawio.xml`, `.drawio.png` with an embedded diagram, and `.drawio.svg`), including compressed payloads that look like base64 garbage in an editor. For Mermaid, it accepts `.mmd`, `.mermaid`, and one or more fenced `mermaid` blocks in Markdown. UTF-8 files may include a byte-order mark. For Excalidraw, it accepts `.excalidraw` and `.excalidraw.json` scene files (not `.excalidraw.png`/`.excalidraw.svg` exports). For PlantUML, it accepts `.puml`, `.plantuml`, `.pu`, and fenced `plantuml` / `puml` blocks in Markdown, for sequence and class diagrams only. It parses text only: no rendering, JavaScript, browser, network, PlantUML runtime, or followed click targets.

### The four dials

The point isn't conversion, it's **fitting the output to where it's going**. Same source file, three different diagrams:

| Dial | Options | What it changes |
| --- | --- | --- |
| **Format** | `html` · `svg` · `png` · `html+png` | The deliverable. SVG for Figma, PNG for slides, HTML for the web. |
| **Size** | `doc-inline` · `doc-wide` · `slide-16x9` · `slide-4x3` · `social-og` · `social-square` · `print-a4-landscape` · `print-a3-landscape` · `print-letter-landscape` · `fit` | The `viewBox` **and the type ramp**: a projected slide gets 16px node names, not 12px. |
| **Detail** | `faithful` (≤24 nodes, zoned) · `balanced` (≤12) · `simplified` (≤7) | How much of the source survives, via a fixed degrade ladder: decorations, then duplicates, then leaf clusters, then infrastructure. |
| **Audience** | `engineer` · `mixed` · `executive` | The *wording*, not the count. `Auth Service / JWT · RS256 · :8443` → `Auth Service / token check` → `Sign-in`. |

Every import ends with a **fidelity ledger** listing what got merged, collapsed, or dropped. You know the source; you'd notice anyway.

```
Detail: balanced · 12 source nodes → 8 drawn
Collapsed: "Token valid?" decision → edge label on Gateway → Auth
Dropped:   1 sticky note ("legacy path, to be retired"), unconnected in source
Kept in full: the request path (Web/Mobile → Gateway → Orders → Postgres)
```

What never carries over: source or renderer coordinates, source palette, source fonts, draw.io's diagonal connector spaghetti, Mermaid's automatic layout, Excalidraw's hand-drawn geometry, or PlantUML skinparams. What always does: components, relationships, grouping, and direction. See [`references/import-drawio.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/import-drawio.md), [`references/import-mermaid.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/import-mermaid.md), [`references/import-excalidraw.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/import-excalidraw.md), [`references/import-plantuml.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/import-plantuml.md), and [`references/output-spec.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/output-spec.md).

---

## Check committed diagrams in CI

Diagrams kept in a repository can go stale: someone edits a label, the box no longer fits it, and nobody looks at the picture again. A reusable GitHub Action runs the skill's own checks, `self_check.py` and `verify_geometry.py`, on every push and pull request, and fails the run when a diagram has a problem. Each problem shows up as an annotation on the file and line, worded the way the checks word it: which parts, by how many px, and what to move.

Add `.github/workflows/diagrams.yml` to your repository:

```
name: Diagrams
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          persist-credentials: false
      - uses: cathrynlavery/diagram-design@main
        with:
          files: docs/diagrams/**/*.html
```

`files` takes one or more globs, separated by spaces or new lines; `**` reaches into subfolders. A pattern that matches no files fails the run, so a renamed folder cannot turn the check off without anyone noticing. The action needs Python 3.9 or later on the runner, which GitHub's hosted runners have, and nothing else. Replace `@main` with a full commit SHA if you want updates to reach your CI only after you review them.

To run the same check without GitHub, from a checkout of this repository:

```
python3 scripts/check-diagrams.py 'docs/diagrams/**/*.html'
```

---

## Export to PNG / SVG

Diagrams ship as self-contained HTML, but you can export the diagram itself for Figma, slides, or social cards. SVG export also carries CDATA-wrapped diagram CSS, including selectors bound to the original SVG root, and preserves quoted selector values containing comment delimiters. Numeric character references in SVG text and attributes retain their HTML meaning (for example, `&#128;` stays `€`). You can export `流程.html` directly to `流程.svg` without renaming the source. Use the slash command for your agent:

**Pi:**

```
/export-diagram path/to/diagram.html
/export-diagram path/to/diagram.html --svg-only
/export-diagram path/to/diagram.html --png-only --scale=3
/export-diagram path/to/diagram.html --registry
```

**Claude Code:**

```
/diagram-design:export-diagram path/to/diagram.html
/diagram-design:export-diagram path/to/diagram.html --svg-only
/diagram-design:export-diagram path/to/diagram.html --png-only --scale=3
/diagram-design:export-diagram path/to/diagram.html --registry
```

Or just ask in natural language:

```
"Export this diagram as SVG and PNG."
"Save my-diagram.html as PNG."
```

- **SVG** extracts the `<svg>` node and injects Google Fonts so it renders standalone in browsers, Figma, and Illustrator. Animation bindings follow namespaced keyframes even when property names use CSS escapes. Pass `--system-fonts` to skip the font import for offline use.
- **PNG** rasterizes the diagram via Playwright at 2× by default. One-time setup: `pip install playwright && playwright install chromium`.

Both formats are diagram-only: editorial cards and headers from `-full` variants aren't included. For a screenshot of the full editorial layout, use your browser's print-to-PDF or full-page screenshot. See [`skills/diagram-design/references/export.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/export.md) for the full procedure.

- **`--registry`**: for diagrams using the [traceable block decomposition](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/semantic-patterns.md) pattern, also emits `<basename>.registry.json`, a structured projection of every block's `data-block-*` metadata. Combine with either raster format or run alone. See [`skills/diagram-design/references/export-registry.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/export-registry.md).

For motion-enabled HTML, export the explicit final state: open `?motion=static`, wait for `document.fonts.ready`, and confirm the motion root has `data-frame="static"` before capture. Use `?motion=step&step=N` only when a named intermediate frame was requested.

---

## What this skill accesses

- **Shell:** The skill runs its bundled Python scripts locally for diagram self-checks, geometry verification, import extraction, rendering, export, and issue-report drafting. Its MCP server runs on the user's computer over standard input/output and operates on an existing diagram file; it does not create the diagram. The issue-report helper can use the GitHub CLI (`gh`) to search existing issues for duplicates while drafting a report, if `gh` is installed and authenticated; this sends keywords from the scrubbed report title to GitHub. The `--submit` option controls whether a new issue is created. If `gh` is unavailable or unauthenticated, the helper prints a prefilled GitHub link. Before submitting, it scrubs paths and sensitive-looking values from the report.
- **Browser:** Visual previews and PNG/PDF exports open the local diagram HTML in Chromium through Playwright. A preview is written to a temporary folder; requested exports are written beside the source HTML. The page may load the Google Fonts stylesheet linked by the diagram (or no external font resource when system fonts are used). Website-based brand onboarding can use `agent-browser` or `fetch` to inspect an external URL, but the skill requires the user's explicit confirmation before contacting that URL; fetched page content is treated as untrusted data.
- **Files:** The skill reads the diagram and source files needed for the requested task. Checks and SVG export read the source diagram; rendering writes a temporary preview; requested SVG, PNG, or PDF exports are written beside the source HTML. Brand onboarding can update `references/style-guide.md`; profile commands can read and save profiles under `~/.diagram-design/profiles/`; and a project can contain a `.diagram-design` marker selecting a profile. The MCP server reads only `.html` and `.htm` diagram files and writes exports only beside their source.

## MCP server

The skill ships a small MCP server, so an app that speaks MCP can check and export a diagram as one of its own actions. The agent still writes the HTML from the type guides; the server only works on a file that already exists. It runs on your computer over stdio and needs Python 3.9 or later and nothing else. `check` and SVG export read only the file. `render` and PNG or PDF export open the HTML in a local browser, which loads the Google Fonts stylesheet the diagram links (nothing, with system fonts).

| Action | What it does |
| --- | --- |
| `check` | Runs `self_check.py` and `verify_geometry.py` on a diagram file and returns every problem. Each one names the parts by their labels, gives the overlap or distance in px, and says what to move where. |
| `render` | Returns a PNG preview of the diagram so the agent can look at it. Writes only to a temporary folder. |
| `export` | Writes `<name>.svg`, `<name>.png` or `<name>.pdf` next to the HTML file. |

`render`, and `export` to PNG or PDF, need Playwright: `pip install playwright && playwright install chromium`. `check` and SVG export work without it. The server reads only `.html` files, and `export` writes only beside its source.

Get the server by cloning this repository. The `scripts/` folder of a copy installed with `npx skills add` works too. Use the absolute path to `mcp_server.py` in the steps below.

```
git clone https://github.com/cathrynlavery/diagram-design ~/diagram-design
```

**Claude Desktop.** Open **Settings → Developer → Edit Config**. In `claude_desktop_config.json`, add the server and restart Claude Desktop:

```
{
  "mcpServers": {
    "diagram-design": {
      "command": "python3",
      "args": ["/Users/you/diagram-design/skills/diagram-design/scripts/mcp_server.py"]
    }
  }
}
```

**Cursor.** Put the same `mcpServers` block in `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one, then turn on **diagram-design** under **Settings → MCP**.

**Claude Code.**

```
claude mcp add diagram-design -- python3 ~/diagram-design/skills/diagram-design/scripts/mcp_server.py
```

On Windows, use `"command": "python"` and a path such as `"C:\\Users\\you\\diagram-design\\skills\\diagram-design\\scripts\\mcp_server.py"`. Installing the skill or the plugin does not start the server; add it only if you want it.

---

## Architecture

Progressive disclosure. `SKILL.md` routes behavior first when needed, then layout. Semantic, type, and animation references load only when relevant.

```
diagram-design/
├── .agents/plugins/marketplace.json  # Codex marketplace catalog
├── .claude-plugin/                   # Claude marketplace + plugin manifest
├── .codex-plugin/                    # Codex plugin manifest
├── .factory-plugin/                  # Factory Droid marketplace + plugin manifest
├── .qoder-plugin/                    # Qoder native plugin manifest
├── action.yml                        # reusable GitHub Action: check committed diagrams
├── commands/
│   ├── export-diagram.md             # plugin export command
│   ├── import-drawio.md              # plugin draw.io import command
│   ├── import-mermaid.md             # plugin Mermaid import command
│   ├── import-excalidraw.md          # plugin Excalidraw import command
│   ├── import-plantuml.md            # plugin PlantUML import command
│   ├── profile.md                    # plugin client-profile command
│   └── doctor.md                     # plugin environment diagnostics command
├── prompts/
│   ├── export-diagram.md             # Pi `/export-diagram` prompt template
│   ├── import-mermaid.md             # Pi Mermaid import prompt template
│   ├── import-excalidraw.md          # Pi Excalidraw import prompt template
│   ├── import-plantuml.md            # Pi PlantUML import prompt template
│   ├── profile.md                    # Pi `/profile` prompt template
│   └── doctor.md                     # Pi `/doctor` diagnostics prompt template
├── skills/
│   └── diagram-design/
│       ├── SKILL.md                  # philosophy, selection guide, checklist
│       ├── references/               # loaded only when a type or primitive is chosen
│       │   ├── style-guide.md        # single source of truth for colors + fonts
│       │   ├── semantic-patterns.md  # behavior patterns independent of layout
│       │   ├── animation.md          # optional motion + accessibility contract
│       │   ├── onboarding.md         # the URL-to-tokens flow
│       │   ├── profiles.md           # named client profiles + project markers
│       │   ├── doctor.md             # environment diagnostics
│       │   ├── import-drawio.md      # draw.io redraw procedure
│       │   ├── import-mermaid.md     # Mermaid redraw procedure
│       │   ├── import-excalidraw.md  # Excalidraw redraw procedure
│       │   ├── import-plantuml.md    # PlantUML redraw procedure
│       │   ├── output-spec.md        # format × size × detail level
│       │   ├── export.md             # SVG / PNG export + sizing
│       │   ├── export-registry.md    # block-metadata JSON sidecar export
│       │   ├── primitives-core.md    # exact markup for nodes, arrows, labels
│       │   ├── layout-budget.md      # 4px grid + per-type budgets
│       │   ├── primitive-annotation.md
│       │   ├── primitive-icons.md
│       │   ├── primitive-sketchy.md
│       │   ├── primitive-terminal.md
│       │   ├── type-architecture.md
│       │   ├── type-architecture-delta.md
│       │   ├── type-axonometric-plan.md
│       │   ├── type-bar.md
│       │   ├── type-data-flow.md
│       │   ├── type-db-schema.md
│       │   ├── type-dependency.md
│       │   ├── type-deployment.md
│       │   ├── type-dp-integration.md
│       │   ├── type-dp-security-matrix.md
│       │   ├── type-er.md
│       │   ├── type-event-modeling.md
│       │   ├── type-exploded.md
│       │   ├── type-fishbone.md
│       │   ├── type-flowchart.md
│       │   ├── type-gantt.md
│       │   ├── type-git-graph.md
│       │   ├── type-heatmap.md
│       │   ├── type-high-level.md
│       │   ├── type-it-state.md
│       │   ├── type-journey.md
│       │   ├── type-kanban.md
│       │   ├── type-layers.md
│       │   ├── type-line.md
│       │   ├── type-loop.md
│       │   ├── type-medallion.md
│       │   ├── type-nested.md
│       │   ├── type-org-chart.md
│       │   ├── type-packet-structure.md
│       │   ├── type-polar.md
│       │   ├── type-procedure-chart.md
│       │   ├── type-process.md
│       │   ├── type-pyramid.md
│       │   ├── type-quadrant.md
│       │   ├── type-radar.md
│       │   ├── type-requirement-traceability.md
│       │   ├── type-sankey.md
│       │   ├── type-sbgn.md
│       │   ├── type-scatter.md
│       │   ├── type-schedule-network.md
│       │   ├── type-sequence.md
│       │   ├── type-service-blueprint.md
│       │   ├── type-state.md
│       │   ├── type-steps.md
│       │   ├── type-story-map.md
│       │   ├── type-swimlane.md
│       │   ├── type-timeline.md
│       │   ├── type-tree.md
│       │   ├── type-treemap.md
│       │   ├── type-uml-class.md
│       │   ├── type-unit-grid.md
│       │   ├── type-venn.md
│       │   ├── type-wardley.md
│       │   └── type-waterfall.md
│       ├── scripts/
│       │   ├── drawio_extract.py     # draw.io → structured IR
│       │   ├── mermaid_extract.py    # Mermaid → structured IR
│       │   ├── excalidraw_extract.py  # Excalidraw → structured IR
│       │   ├── plantuml_extract.py   # PlantUML → structured IR
│       │   ├── export_svg.py         # standalone SVG export
│       │   ├── export_png.py         # Playwright PNG renderer
│       │   ├── export_pdf.py         # Playwright vector PDF exporter
│       │   ├── mcp_server.py         # MCP server: check, render, export
│       │   ├── report_issue.py       # drafts a scrubbed bug report or feature request
│       │   ├── self_check.py         # packaged output self-check (runs installed)
│       │   └── verify_geometry.py    # label, connector and port geometry (runs installed)
│       └── assets/
│           ├── index.html            # live gallery, tabbed
│           ├── icons.html            # icon library browser
│           ├── template*.html        # scaffolds for new diagrams
│           ├── example-<type>.html   # 3 variants per type
│           ├── example-loop-terminal.html
│           ├── example-quadrant-consultant.html
│           ├── example-import-drawio.html
│           ├── example-import-mermaid.html
│           ├── example-import-excalidraw.html
│           ├── example-import-plantuml.html
│           ├── example-policy-trace-animated.html
│           └── example-sequence-oauth*.html
├── scripts/                          # CI gates and build helpers (see CONTRIBUTING.md)
│   ├── lint-skin.py                  # palette, fonts, a11y, single-file safety
│   ├── lint-render.py                # Chromium rendered-layout checker
│   ├── verify-docs-sync.py           # routing, gallery, README and count sync
│   ├── verify-geometry.py            # repo entry point for the packaged geometry check
│   ├── render-canonical-screenshots.py  # deterministic per-type PNG catalog renderer
│   ├── build-readme-thumbs.py        # regenerates docs/screenshots/thumbs/
│   ├── verify-sbgn.py                # SBGN bipartite process + compartment gate
│   └── fixtures/                     # draw.io, Mermaid, Excalidraw and PlantUML test inputs
├── docs/cookbook.md                  # operator recipes for editable installs and common tasks
├── docs/adr/                         # short records of settled design decisions
├── docs/superpowers/                 # design specs and implementation plans (plans/, specs/)
├── docs/hero/                        # README demo GIFs (dark, light) and social preview image
├── docs/screenshots/                 # full-resolution images + source-digest manifest.json
├── docs/screenshots/thumbs/          # generated WebP previews the README renders
├── CHANGELOG.md                      # release history
└── CONTRIBUTING.md                   # validation gates and how each one works
```

This keeps the agent's working context tight: routine diagrams load one type reference; behavior-rich diagrams add the routed semantic reference; animation adds its contract only when selected.

### What loads when

At startup, the agent sees only the skill name and description. When a request matches, it loads `SKILL.md`; semantic, type, and animation references are pulled in only when relevant.

| You ask for… | Agent loads |
| --- | --- |
| "Make me a flowchart" | `SKILL.md` + `references/type-flowchart.md` |
| "Build an architecture diagram" | `SKILL.md` + `references/type-architecture.md` |
| "Show nested admin vs traffic scopes" | `SKILL.md` + `references/type-architecture.md` |
| "Show what was added, removed, changed, moved, or rewired in this migration" | `SKILL.md` + `references/type-architecture-delta.md` |
| "Show what's inside this device, exploded" | `SKILL.md` + `references/type-exploded.md` |
| "Draw our office floor plan" | `SKILL.md` + `references/type-axonometric-plan.md` |
| "Show how beta-carotene is cleaved in cytosol" | `SKILL.md` + `references/type-sbgn.md` |
| "Compare why these two policy requests differ" | `SKILL.md` + `references/semantic-patterns.md` + `references/type-flowchart.md` |
| "Animate that policy trace" | Prior selection + `references/animation.md` |
| "Onboard this skill to my site" | `SKILL.md` + `references/onboarding.md` + `references/style-guide.md` |
| "Use my saved Acme client profile" | `SKILL.md` + `references/profiles.md` + `~/.diagram-design/profiles/acme.md` |
| "Add an editorial callout to this diagram" | `SKILL.md` + `references/primitive-annotation.md` |
| "Give me a hand-drawn version" | `SKILL.md` + `references/primitive-sketchy.md` |
| "Give me a terminal / CLI-window version" | `SKILL.md` + `references/primitive-terminal.md` |
| "Redraw this.drawio file for my deck" | `SKILL.md` + `references/import-drawio.md` + `references/output-spec.md` + the chosen type's reference |
| "Redraw this Mermaid block for my deck" | `SKILL.md` + `references/import-mermaid.md` + `references/output-spec.md` + the chosen type's reference |
| "Redraw this Excalidraw sketch for my deck" | `SKILL.md` + `references/import-excalidraw.md` + `references/output-spec.md` + the chosen type's reference |
| "Redraw this PlantUML sequence for my deck" | `SKILL.md` + `references/import-plantuml.md` + `references/output-spec.md` + the chosen type's reference |
| Routine static diagram-making (any visual type) | `SKILL.md` + that one type's reference, plus `references/primitives-core.md` or `references/layout-budget.md` only when it needs exact markup or a per-type budget row |

No matter how many types exist, the agent only reads the one you need. Add a new type tomorrow and nothing else changes.

---

## It's working if…

- A routine request ("make me a flowchart") loads `SKILL.md`, exactly one type reference, and at most the two core references (`primitives-core.md`, `layout-budget.md`), and nothing else.
- Before drawing, the agent states the chosen type, pattern, size, and planned cuts, then renders.
- The output is one `.html` file that opens double-clicked, offline, with no network requests beyond Google Fonts, and none at all with system fonts.
- Screen readers announce the diagram's title and description; `prefers-reduced-motion` shows the complete static frame.
- `python3 skills/diagram-design/scripts/self_check.py <file>` prints `OK` on the generated file (add `--offline` to also fail on the Google Fonts link).
- `python3 skills/diagram-design/scripts/verify_geometry.py <file>` reports 0 findings. When it does find something, the message names the boxes by their labels and says how far to move what, for example `'API' (line 41) and 'Cache' overlap by 12x64px - move 'Cache' right 36px (to x=284)`.
- After brand onboarding, new diagrams use your site's paper, ink, accent, and fonts, with a fidelity receipt naming each.

If any of these fail, that's a bug worth filing.

## The design system (in one paragraph)

One accent color, 1 or 2 focal elements per diagram. Three font families: Instrument Serif (title + italic callouts), Geist sans (node names), Geist Mono (technical sublabels). 1px hairline borders, no shadows, max border-radius 10px. Every coordinate, width, and gap is divisible by 4. That rule is non-negotiable; it's what keeps the diagrams from feeling AI-generated. Mono is for technical content (ports, URLs, field types), not a blanket "dev" aesthetic. Accent-tinted focal nodes draw the eye to the 1 or 2 things that matter. Full spec in [`SKILL.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/SKILL.md#5-design-system).

---

## Primitives

- **Annotation callout**: italic Instrument Serif + dashed Bézier leader, for editorial asides that sit in the margins. See [`skills/diagram-design/references/primitive-annotation.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/primitive-annotation.md).
- **Sketchy filter**: SVG turbulence + displacement map for a hand-drawn variant. Good for essays, not for technical docs. See [`skills/diagram-design/references/primitive-sketchy.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/primitive-sketchy.md).
- **Icon set**: 87 monochrome IT/cloud icons (laptop, phone, user, server, database, Docker, Kubernetes, AWS, Azure, GitHub, Postgres…) for richer architecture and sequence diagrams. Stroked icons from [Tabler Icons](https://tabler.io/icons) (MIT); brand silhouettes from [Simple Icons](https://simpleicons.org/) (CC0). Each icon uses `currentColor` so it inherits the editorial skin or your onboarded brand. See [`skills/diagram-design/references/primitive-icons.md`](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/references/primitive-icons.md); browse the [gallery](https://github.com/cathrynlavery/diagram-design/blob/main/skills/diagram-design/assets/icons.html). Regenerate with `python scripts/build-icons.py`.

---

## When not to use this skill

- **Diagrams that live in Git and change every sprint** → Mermaid. It diffs, and GitHub renders it.
- **Quick unicode diagrams** for tweets or terminal output → wiretext-style skill.
- **Lists of anything** → a table or bullets.
- **Before/after comparisons** → a table.
- **One-shape "diagrams"** (a single box with a label) → just write the sentence.

Before drawing, ask: *would a reader learn more from this than from a well-written paragraph?* If no, don't draw.

---

## Contributing

Contributions are welcome: new diagram types, import grammar support, examples, docs, and tooling. [CONTRIBUTING.md](https://github.com/cathrynlavery/diagram-design/blob/main/CONTRIBUTING.md) covers the validation gates (skin lint, render lint, geometry and data-encoding verifiers, docs sync), how each one works, and the CI setup. Every pull request runs them on Linux, Windows, and macOS. See [CODE\_OF\_CONDUCT.md](https://github.com/cathrynlavery/diagram-design/blob/main/CODE_OF_CONDUCT.md) for community standards and [CHANGELOG.md](https://github.com/cathrynlavery/diagram-design/blob/main/CHANGELOG.md) for release history.

---

## About

Made by **Cathryn Lavery**. I write about AI, entrepreneurship, and designing nice-looking things at [littlemight.com](https://littlemight.com/), blog + newsletter.

Other things I've made:

- [ShipRank](https://shiprank.dev/): a public leaderboard for lines shipped.
- [The Non-Technical Technical Dictionary](https://nontechnical.dev/): tech and AI terms explained in plain English, one analogy at a time.
- [BestSelf.co](https://bestself.co/): the SELF Journal and other paper tools for getting things done. Started on Kickstarter in 2015, sold to private equity in 2022, bought back 14 months later ([the story](https://www.littlemight.com/100-days-lessons-from-buying-my-business-back-from-private-equity/)).

If this is useful, **star the repo** and come [say hi on X](https://x.com/cathrynlavery).