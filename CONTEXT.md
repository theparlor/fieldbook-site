---
title: Fieldbook site, context
type: index
maturity: living
created: 2026-12-16
updated: 2026-12-16
purpose: One line per file and folder of the Fieldbook site repo, and what kind of repo it is
product: fieldbook-site
exposure: E1
loss: L3
label: public
product_class: document-shaped
baseline_compliance:
  tdd: partial
  observability: waivered
  distributed_tracing: waivered
  operational_dashboards: waivered
  rationale: One static page with no script, job, hook or model call, so nothing runs that could be unit tested, emit an event or be traced; the checks that stand in are the kit's repo audit, portability check and secret check at every land and push, and there is no page lint yet.
---
# Fieldbook site, context

This repo is the published page for the Fieldbook product and nothing else. It holds one hand-written HTML file,
the two files that control how it is published, and the session kit. No code runs here.

The product itself (source, specs, tests, governance) lives in a separate repo, `Core/products/fieldbook/` under
the Workspaces root. This repo is a rendering of that product, never its source: a fact about what Fieldbook does
is settled there first and then worded here.

Parent: `Core/products/`. Siblings: the other `-site` repos, one per product, each a single public page.

## Before you edit

- `index.html` is written by hand. No generator rebuilds it, so an edit here is the edit.
- The repo is public and so is its history. Client names, people's first names and internal working names stay
  out of the page, the README, this file, commit messages and handoffs.
- Read `.intent/retirements/LEDGER.md` before you change wording that was redacted or bring back anything that
  was removed. Each row says what was taken out, why, and where the earlier state is held.
- The page is unlisted, not private: anyone with the link can read it, and search engines are asked to stay away
  by both `robots.txt` and the robots meta tag in the page. Change both together or neither.
- House text carries no em dash, en dash, arrow glyph or ellipsis character.

## What is here

| Path | What it holds |
|---|---|
| `index.html` | The whole public page: the styles, the copy and the two inline SVG diagrams (how a run unfolds, where the product sits). Self-contained apart from web fonts. |
| `README.md` | Two lines for a visitor to the repo: what the page is for and where the product source lives. |
| `robots.txt` | Publish control: asks every crawler to stay out of the whole site. |
| `.nojekyll` | Publish control: an empty file that tells GitHub Pages to serve the files as they are, with no Jekyll build. |
| `.gitignore` | Keeps session worktrees and per-machine session-end event shards out of the repo. |
| `AGENTS.md` | Agent instructions. The block between the session-kit markers is managed by the kit and overwritten on update. |
| `CONTEXT.md` | This index, and the declaration of the repo's class in its frontmatter. |
| `.agents/` | The session kit (installed and updated by the kit's own rollout, never edited by hand): the standard `SESSIONS.md`, the `bin/` tools (`session`, the repo audit, the portability and secret checks), the git `hooks/`, `repository-policy.json`, and this repo's own records under `tasks/` (one JSON per session) and `handoffs/` (one note per session: what it set out to do and what it changed). |
| `.intent/retirements/` | The redaction and retirement ledger. `LEDGER.md` has one row per deliberate removal; each `RET-*.md` beside it is the manifest for one row (what was removed, the tag or bundle that still holds the earlier state, how to recover it). |

## How to change it

One session, one worktree: `python3 .agents/bin/session start <task> --own <path>`, work in the worktree it
prints, commit named files, fill the handoff's Objective and Changed paths, then `python3 .agents/bin/session land`.
The primary checkout is never edited. The full standard is `.agents/SESSIONS.md`.
