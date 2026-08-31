# By the numbers

Fleet Prime Agent is a 386-day-old repository carrying 4,672 commits from 232 human contributors — every figure below was measured directly on `origin/main` as of Aug 31, 2026.

| Metric | Value |
| --- | --- |
| Total commits on main | 4,672 |
| First commit | Aug 9, 2025 — "Initial monorepo setup with npm workspaces and dual TypeScript configuration" |
| Latest commit | Aug 31, 2026 — PR #100, CircleCI trusted publishing |
| Repository age | 386 days |
| Merge commits | 187 |
| Commits referencing a pull request | 1,006 |
| Human contributors | 232 (of 234 authors; the 2 bot accounts excluded) |
| Commits authored by humans | 4,540 (97%) |
| Top contributor | Mario Zechner — 3,063 commits (66%) |
| Source files (TypeScript/TSX/MJS, non-test) | 415 |
| Source lines | 68,675 |
| Largest source area | `web/design/src` — 261 files, 43,490 lines (63% of all source) |
| Test files | 50 files, 9,500 lines (`web/app` 24, `web/server` 26) |
| Playwright smoke specs | 2 (`web/app/playwright/`) |
| Workspace packages | 5 (`packages/fleet-prime`, `web/app`, `web/design`, `web/protocol`, `web/server`) |
| Lines in `pnpm-lock.yaml` | 12,114 |
| Pinned engine runtime | prime-agent 0.8.1, checksum-pinned tarball (`PRIME_AGENT_RUNTIME.json`) |
| npm releases | 5 version tags (v0.1.0 through v0.5.0) |
| CI definitions | 3 GitHub Actions workflows plus 1 CircleCI config |
| Planned wiki pages | 56 across 10 sections (19 written before this data set) |

## What the numbers say

The commit count is dominated by the upstream engine's development history that this repository carries: Mario Zechner alone accounts for 66% of all commits, and the Fleet-specific surface (`web/`, `packages/`, `scripts/`) has been touched by 229 different humans. The product itself is young — the pnpm unification, the first npm publish of `@qredence/fleet`, and the CircleCI release pipeline all landed on Aug 31, 2026, and all five version tags exist because of that final push. The codebase is compact (415 source files, about 68,675 lines) and unusually test-light for its size (50 test files), with the design system as the heavyweight at 63% of all source lines. The single 12,114-line lockfile is itself a monument to the pnpm unification: one dependency graph where there used to be two.
