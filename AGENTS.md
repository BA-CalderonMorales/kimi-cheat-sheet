# AGENTS.md - Kimi Cheat Sheet

## Current Shape

- The product is the README single page: progressive levels (Level 1 ->
  Level 5), quick-reference tables, and `<details>` sections for scannable
  command lookups.
- `skills/<name>/` holds on-disk reusable capabilities as `SKILL.md` files
  (mcp-setup, session-management, thinking-mode).
- `assets/` holds the sheet imagery; `.github/workflows/security-scan.yml`
  is the CI gate (shared org-level scan, Trivy by default).
- Community surface: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`.
- The sheet targets **Kimi Code CLI** (`github.com/MoonshotAI/kimi-code`,
  npm `@moonshot-ai/kimi-code`). The old Python `kimi-cli` was archived in
  September 2026 and is documented only as a migration source.
- Pre-rewrite leftovers are pruned; use Git history for legacy reference.

## Key Sections

| To understand... | Read |
|---|---|
| The sheet: levels, commands, examples | `README.md` |
| On-disk skills and how to invoke them | `skills/` |
| Contribution flow and standards | `CONTRIBUTING.md` |
| Official Kimi truth | [moonshotai.github.io/kimi-code](https://moonshotai.github.io/kimi-code/) |
| Security gate behavior | `.github/workflows/security-scan.yml` |

Lost in the woods? Start with `README.md` for *what the sheet covers*, then
`CONTRIBUTING.md` for *how changes land*.

## Branch Strategy

- `develop` is the default base for PRs and the integration branch.
- Every change traces: topic branch off `develop`, merge into `develop`,
  then merge `develop` into `main`.
- Never open a PR directly from a topic branch to `main`. This keeps
  `develop` as the integration branch and makes contribution easy to follow.

## CI

- Security scan runs on pushes and PRs against `main` and `develop`
  (org-level reusable workflow); gate failures block merges.

## Rules

- Accuracy first: verify commands with `kimi --help` and the official Kimi
  Code docs (moonshotai.github.io/kimi-code) before documenting; update the
  "Last updated" date in the README.
- Think critically - cover WHEN, not just HOW; no hype, only practical
  utility.
- Maintain consistent formatting with collapsible sections; minimal emojis,
  used for structure, not decoration.
- One change per commit; stop and explain before major restructuring; do not
  bundle unrelated work into the same commit.

## Design Principles

- **POLA** - behavior must not astonish: verified flags, current commands,
  no invented workflows.
- **DRY** - the README is the single source of truth; for depth, link to
  official docs instead of restating them.
- **KISS** - a scannable reference beats exhaustive prose; when in doubt,
  delete a section before adding one.
- **DIP** - depend on the official documentation contract, never on
  hearsay; this sheet is a guide to sources, not a replacement for them.
