# Lore

The narrative history of this repo, reconstructed from git. Every date below is a commit or tag timestamp on `origin/main` (HEAD `135138f5a`, collected 2026-08-29). The repo's history is layered: most of its 4,665 commits happened before the Fleet product existed.

## Eras

### Era 1: The pi monorepo (Aug 2025 to May 2026)

The first commit `a74c5da11` "Initial monorepo setup with npm workspaces and dual TypeScript configuration" landed 2025-08-09, authored by Mario Zechner. This repo began as pi-mono: an agent monorepo with `packages/agent`, `packages/tui`, and (from 2025-08-17) a unified `packages/ai` ("Create unified AI package with OpenAI, Anthropic, and Gemini support"), plus a `packages/pods` model-doc tree. The very first commits fix a CLI named `pi-agent`, and package renames in the log (`@mariozechner/pi-ai`, `@mariozechner/pi-coding-agent`, `pi-agent` to `pi-agent-core` in Nov 2025) trace the naming. `packages/coding-agent` appeared 2025-10-17 ("Agent package + coding agent WIP"). Activity ramped hard into winter (872 commits in Dec 2025, 1,224 in Jan 2026 per monthly counts on this branch), with pi-mono-style PR numbers climbing past #4000 (`badlogic/kitty-image-ids` merged 2026-05-07). The last Mario Zechner commits here are from 2026-05-07/08, including `551385e40` "chore: migrate packages to earendil works scope" (2026-05-07).

### Era 2: PrimeIntellect prime-agent fork (May to Aug 2026)

From 2026-05-08 the history is the PrimeIntellect prime-agent lineage: `prime-agent-runtime/` (a Python RLM runtime) was added that day (`8bfef71c4` "add rlm recursion bridge (#16)"), the installer release flow went to R2 (2026-05-18, `6a69a5612`), and the last upstream-merge-style commits are the RLM bootstrap PRs #57-#59 merged 2026-05-21. PR numbers in this stretch run in the low hundreds (#145-#160 in June), which is a fresh numbering sequence relative to pi-mono; the why is not recorded in commits, so treat it as inherited upstream metadata. Release tags v0.0.1 through v0.7.1 and a `beta` tag (2026-08-07) all sit in this branch's ancestry. The `beta` tag points at `a18809e00` "add privacy-safe agent analytics (#521)", which is also the exact merge base with `upstream/main` (the PrimeIntellect remote is still configured as `upstream`): from 2026-08-07 the two histories diverge. Seven orphaned demo tags (`v0.0.1-demo.1`..`7`, 2026-05-14) and `v0.0.3` (2026-05-15) are not contained in any current branch; the upstream-only tags `v0.7.2`..`v0.8.1` (up to 2026-08-25) live solely on `upstream/main`, 85 commits ahead of this fork point.

### Era 3: Fleet web product launch (Aug 10 to 20, 2026)

Qredence's work begins 2026-08-10 with `e020c504b` "feat: merge fleet-pi web frontend into prime-agent monorepo" (256 files, +45,628 lines), which dropped the standalone fleet-pi web frontend into `apps/web` on top of the inherited engine. The next day's refactor stack is recorded as ADR `0001-kill-interactivemode-localsessionhost.md` (added 2026-08-11): widen the AgentConnection seam, migrate InteractiveMode off LocalSessionHost, delete LocalSessionHost, bump the daemon protocol to v8. On 2026-08-13, `f3cd0215f` "feat(web): isolate the Qredence UI under a pnpm workspace" moved `apps/web` to `web/` (363 files) and established the app/design/protocol/server pnpm split that still defines the repo, with PRs #5 (protocol v8), #7 (docs), #10 (chat hardening) merged the same day. Qredence PR numbers start again at single digits; by 2026-08-15, releases had resumed under new tags, and `v0.1.0` was re-tagged onto a Qredence commit (`3187c03a0`, fleet-prime bin fix). The tag `v0.2.0-origin` (2026-08-19, "fix: align inherited prime-agent version (#47)") appears to be an explicit marker of the inherited baseline, though that intent is not spelled out anywhere in the log.

### Era 4: Presentation streams and the de-vendor migration (Aug 21 to 27, 2026)

Two overlapping tracks. First, the presentation-streams stack: PRs #76-#79 merged 2026-08-25 (protocol contracts, session presentation persistence, activity/artifact rendering, app integration), followed by PR #48 "fleet-reasoning-plan-v1" on 2026-08-21. Second, the removal of the vendored engine. The vendoring machinery itself had a four-day life: `3f13bb13a` (2026-08-23) added the `UPSTREAM` manifest, `scripts/sync-upstream.mjs`, and `.github/workflows/upstream-sync.yml` to track the pinned upstream snapshot (v0.8.0 at that point); `b31d4d8a5` (2026-08-27) deleted all of it along with the vendored trees. On 2026-08-25 the installer learned to ship a `fleet-prime` shim without clobbering a user's `prime-agent` (`b25143551`), and on 2026-08-26 PrimeBridge was migrated to `InProcessAgentConnection` (`e5035db76`). Then `b31d4d8a5` "feat(web): Replace vendored runtime with stock Prime Agent" (2026-08-27): 1,184 files changed, +3,970 / -399,684 lines, deleting `packages/coding-agent` (892 files), `packages/ai` (142), `packages/tui` (75), `packages/agent` (16), and `prime-agent-runtime/` (12), and adding `PRIME_AGENT_RUNTIME.json` (tarball + SHA-256 pin) plus the thin `packages/fleet-prime` launcher. This is the single largest structural change in the repo's history.

### Era 5: Artifacts, streams, and release hardening (Aug 25 to 29, 2026)

PR #85 ("stack 4: web artifacts & streams") ran 2026-08-25 through 2026-08-29 and merged as `3ff989464` on 2026-08-29: OpenUI artifact rendering, workspace file tree, plus a CodeQL ReDoS fix pass and two release-packing fixes (`ec6fe3b04`, `135138f5a`). `v0.4.0` was tagged on the final commit the same day. The monthly count for Aug 2026 (249 commits) is inflated by the de-vendor deletion and this stack landing on top of it.

## Longest-standing features

- Day-one survivors (2025-08-09, still at HEAD): `LICENSE`, `.gitignore`, `README.md`, `package.json`, `biome.json`, `tsconfig.base.json`, and `scripts/sync-versions.js`. Git blame traces their oldest lines back to the initial commit by Mario Zechner, which means part of this repo's live code is as old as the pi-mono monorepo itself.
- The daemon protocol connection model, the AgentConnection seam, and the RLM/IPython kernel concepts all predate the Fleet era; they were inherited through the vendored engine and now arrive via the pinned tarball.

## Deprecated and removed

| What | Introduced | Removed | Replaced by |
| --- | --- | --- | --- |
| `packages/coding-agent`, `packages/ai`, `packages/tui`, `packages/agent` (vendored engine) | with the fork lineage (tui/agent since 2025-08-09; coding-agent 2025-10-17; ai 2025-08-17) | 2026-08-27 (`b31d4d8a5`) | pinned stock `prime-agent` tarball |
| `prime-agent-runtime/` (Python RLM runtime) | 2026-05-08 | 2026-08-27 | ships inside the upstream tarball |
| `UPSTREAM` manifest + `scripts/sync-upstream.mjs` + `upstream-sync.yml` workflow | 2026-08-23 | manifest deleted 2026-08-27 (script and workflow still in tree, see [Fun facts](fun-facts)) | `PRIME_AGENT_RUNTIME.json` pin |
| `apps/web` layout | 2026-08-10 | 2026-08-13 (`f3cd0215f`) | `web/` pnpm workspace |
| InteractiveMode LocalSessionHost | inherited | 2026-08-11 (ADR 0001) | widened AgentConnection seam, protocol v8 |
| `packages/web-design` (pre-split design package) | 2026-08-10 | 2026-08-13 | `web/design` |

## Major rewrites

- **De-vendor migration** (2026-08-27, `b31d4d8a5`): the only rewrite measured in six figures. 1,138 files deleted, ~396k lines of source gone in one commit; the repo went from carrying a full engine checkout to consuming a checksum-pinned tarball. The upgrade path, adapter parity tests, and "never patch upstream in-tree" rule in `AGENTS.md` are direct consequences.
- **PrimeBridge to InProcessAgentConnection** (2026-08-26, `e5035db76`): the web server's session bridge was rewired onto the connection abstraction one day before the vendored trees disappeared, presumably to make the bridge independent of the deleted interactive-mode internals. The commit message does not say so; the timing suggests it.
- **LocalSessionHost kill** (2026-08-11, ADR 0001): a three-commit refactor stack that widened the AgentConnection seam and bumped the daemon protocol to v8 before the web workspace was isolated.

## Growth trajectory

```mermaid
xychart-beta
    title "Commits per month, origin/main (history is upstream-derived through Jul 2026)"
    x-axis ["2025-08", "2025-10", "2025-12", "2026-02", "2026-04", "2026-06", "2026-08"]
    y-axis "commits" 0 --> 1300
    bar [85, 129, 872, 377, 456, 184, 249]
```

Of the 4,665 total commits, 185 (since 2026-08-10) are Qredence Fleet commits; 625 fall in the last 90 days. What survived the de-vendor as first-party code is compact: 456 tracked source files and ~78k lines across `web/`, `packages/fleet-prime`, and `scripts/` (see [By the numbers](by-the-numbers)). The repo's center of gravity moved from inherited engine code to a thin adapter plus web product in the span of three weeks.

## Related

- [By the numbers](by-the-numbers): the raw counts behind this timeline
- [Fun facts](fun-facts): oddities, including the vendored-era leftovers
