# designlang

- URL: https://www.designlang.app/
- Fetched: 2026-12-04
- Capture: condensed from the home page via WebFetch (summary, not verbatim). All performance figures are the vendor's own. Repo metadata is listed separately below.

## Home page

A design-verification tool for AI-made UI. Given a URL, a headless browser reads the rendered colours, type, spacing, radii, shadows, motion and components and returns design tokens for Tailwind, Figma and AI editors.

Outputs: W3C DTCG tokens, Tailwind config, CSS variables, Figma variables, shadcn/ui theme, native themes (SwiftUI, Jetpack Compose, Flutter, WordPress), brand-book PDF, agent rule files (AGENTS.md, Cursor rules, Claude skills).

CLI:
- `npx designlang <url>` read a site
- `npx designlang mcp` local MCP server for Claude Code, Cursor, Windsurf
- `npx designlang ci` fail a build when a live design system changes
- `npx designlang check` lint code against the tokens
- `npx designlang verify-ui localhost:3000 --brand DESIGN.md` check a local UI against a brand
- `npx designlang brand <url> --pdf`
- `--interactions` capture hover/focus/active states, transitions, keyframes

Other: Slop Score (how generic a page looks, 26 measured checks); Verify & Fix (several widths and dark mode, lists drift); Leaderboard, Design Index, DesignBench.

Vendor claims: median read time 10.35 s for a live site; body font named correctly on 8 of 8 hand-checked sites, brand colour on 7 of 8.

Access: first browser read free, 3 more after sign-in. CLI free, no account or API key, MIT. Paid Verify & Fix plans exist; prices not on this page. Requires Node.js 20+.

Repository: https://github.com/Manavarya09/design-extract

## Repo metadata

Source: https://api.github.com/repos/Manavarya09/design-extract, fetched 2026-12-04.

- 5273 stars, not archived, last commit 2026-12-02, MIT.
