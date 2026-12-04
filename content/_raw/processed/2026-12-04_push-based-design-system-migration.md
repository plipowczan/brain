# AI-Driven Design System Migration Case Study: Achieving ~1770% Efficiency Improvement

- URL: https://push-based.io/article/ai-driven-design-system-migration-case-study-achieving-1770-efficiency
- Fetched: 2026-12-04
- Author: Kirill Karnaukhov (PushBased), published 25 March 2026, 3 min read
- Capture: condensed from the page text. The closing credit reads "In collaboration with Stephen Jayna, VP Engineering, Entain". Results are self-reported by the vendor.

## Challenge

A major gaming platform had old UI components spread across more than 10 projects and sub-brands: inconsistent visuals and heavy maintenance.

- Audits found over 6,800 legacy design-system implementations across 28 components, to be fixed by hand.
- Internal estimate: over 7,200 man-days, which would have stopped new feature work for two to three years.
- Updates had to fit a fixed release schedule and integrate with GitLab and Jira.

## Method: AI orchestration layer

- Discovery: whole codebase scanned with Code-Pushup to find every violation and set a baseline.
- Strategy and estimation: several migration plans generated at once, cutting the 7,200-day estimate by about 95% through automated planning.
- Workflow: AI sorted tickets and generated tests, run by four engines: Investigation (patterns and dependencies), Planning and Migration (group tasks, refactor), Testing (generate regression tests), Retrieval and Integration (external tools and project data).
- Continuous learning: migration tickets and bugs reviewed regularly; findings fed back into the AI's data files.

## Architecture

Centralized AI context system between codebase and developer tools. The diagram's alt text: code agents; architecture and rules (Nx monorepo, Polygraph, Nx Skills and MCP); test automation; human governance.

## Results

| Area | Manual baseline | AI-augmented | Stated improvement |
|---|---|---|---|
| Effort | 7,200+ man-days | ~360 days (95% reduction) | 1770% |
| Migration speed | multi-year roadmap | 6 months | ~500% |
| Scalability | manual workflows | reusable across all product pillars | 100% |
| Legacy code | error-prone manual process | merging of legacy patterns blocked | 100% |

- The bar chart's alt text says 7,200 man-days manual versus 384 man-days AI-augmented.
- The AI-driven process "handled nearly 95% of the manual labor".
- Described as faster and much cheaper than expected; no cost figures given.

## Observations made at capture time (not claims of the article)

- 360 (table) and 384 (chart) differ. No formula is given for 1770%; 7,200 / 384 = 18.75, which is about a 1775% gain, while 7,200 / 360 = 20.
- No defect, regression or test-coverage figures are reported.
