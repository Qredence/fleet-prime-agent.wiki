# By the Numbers

Data collected on 2026-08-25. All figures measured directly from the working tree and `git log` of `/Volumes/SSD-T7/qredence-environnement/fleet-prime-agent/prime-agent`; build artifacts (`dist/`, `release/`, `.claude/` worktrees, `node_modules`) are excluded from every count below. Narrative context lives in [lore.md](lore); how the pieces fit together is in [overview/architecture.md](overview--architecture).

## Headline

- Total commits: **4,642**
- TypeScript/TSX source (excluding `*.gen.ts`): **1,362 files, 426,725 lines**
- Python shim (`prime-agent-runtime/`): **10 files, 4,446 lines**
- Release tags: **55**, from `v0.0.1-demo.1` (2026-05-14) to `v0.8.0` (2026-08-21)
- Pinned upstream: PrimeIntellect-ai/prime-agent `v0.8.0` (`UPSTREAM` manifest, sha `8d7deeab5861`)

## Size

### Lines of code by language

| Language | Where | Files | Lines |
|---|---|---|---|
| TypeScript/TSX (excl. `*.gen.ts`) | whole repo | 1,362 | 426,725 |
| of which vendored engine | `packages/ai`, `packages/agent`, `packages/tui`, `packages/coding-agent` | 945 | 360,354 |
| of which fleet web | `web/app`, `web/design`, `web/server`, `web/protocol` | 411 | 65,306 |
| Python | `prime-agent-runtime/` | 10 | 4,446 |
| JavaScript/Bash automation | `scripts/` (20 files), `install.sh`, `fleet-prime.sh` | 22 | 4,940 |
| CSS | `web/app`, `web/design` | 5 | 533 |

Per-area breakdown of the TypeScript (area-wide, tests included):

| Area | Files | Lines |
|---|---|---|
| `packages/coding-agent` | 729 | 270,388 |
| `packages/ai` | 135 | 55,926 |
| `web/design` | 242 | 42,321 |
| `packages/tui` | 70 | 28,512 |
| `web/app` | 83 | 9,860 |
| `web/server` | 70 | 9,467 |
| `packages/agent` | 11 | 5,528 |
| `web/protocol` | 16 | 3,658 |

The engine dominates raw volume, but almost all of it is verbatim-vendored (see `UPSTREAM`). Fleet-owned churn concentrates in `web/` — see [Activity](#activity).

### Source vs test vs config

| Category | Count | Method |
|---|---|---|
| TS/TSX, non-test | 844 | not matching `*.test.*`/`*.spec.*` and outside `test(s)/`, `__tests__/` |
| TS/TSX tests | 518 | filename pattern (481) or located in a test directory |
| — of which `packages/coding-agent/test/` | 356 | |
| — of which under `web/` | 36 | |
| Python (src + test) | 10 | 5 modules in `prime-agent-runtime/src/rlm/`, 5 test files |
| Config-like files | 283 | `json`/`yaml`/`yml`/`toml`/`jsonc`, excluding `node_modules` and `package-lock.json` |

Roughly **38% of all TypeScript is test code**, and the single most-changed path of the last 90 days is a test directory.

### Packages

- npm workspace (root `package.json`): **8 members** — the four vendored engine packages published as `@earendil-works/pi-*` (`pi-ai`, `pi-agent-core`, `pi-tui`, `pi-coding-agent`) plus four example-extension packages under `packages/coding-agent/examples/extensions/`.
- pnpm workspace (`web/pnpm-workspace.yaml`): **4 packages with manifests** — `@prime-agent/web`, `@prime-agent/web-design`, `@prime-agent/web-server`, `@prime-agent/web-protocol` (the config also declares a `video` entry). The web packages link the engine via pnpm `link:` overrides back into `packages/`.

## Activity

### Commits per week (trailing 12 weeks)

```mermaid
---
config:
  theme: neutral
---
xychart-beta
    title "Commits per ISO week (week beginning date)"
    x-axis ["Jun 1", "Jun 8", "Jun 15", "Jun 22", "Jun 29", "Jul 6", "Jul 13", "Jul 20", "Jul 27", "Aug 3", "Aug 10", "Aug 17"]
    y-axis "Commits" 0 --> 120
    bar [18, 48, 35, 50, 39, 57, 72, 35, 24, 56, 101, 56]
```

About **596 commits** landed in the trailing window (plus 5 in the current partial week). The peak week, beginning 2026-08-10 (101 commits), is the one that merged the fleet web frontend, killed `InteractiveModeLocalSessionHost`, and bumped the daemon protocol to v8 — see [lore.md](lore).

### Churn hotspots (last 90 days)

Files touched per directory across `git log --since="90 days ago" --name-only`:

| Directory | File touches |
|---|---|
| `packages/coding-agent/test` | 1,115 |
| `packages/coding-agent/src/core` | 420 |
| `packages/coding-agent` (top-level files) | 313 |
| `packages/coding-agent/src/modes/daemon` | 287 |
| `packages/coding-agent/src/modes/interactive/components` | 254 |
| `packages/coding-agent/src/modes/interactive` | 163 |
| `web/app/src/lib/pi` | 161 |
| `packages/coding-agent/src/modes/agent-connection` | 161 |
| `packages/coding-agent/docs` | 160 |
| `packages/coding-agent/test/suite/regressions` | 156 |

Two stories in one table: the daemon/agent-connection seam was rebuilt in August (the ADR-driven host removal), and regression tests accumulate fastest of anything — `test/suite/regressions/` alone saw 156 touches. The hottest fleet path is `web/app/src/lib/pi`, the adapter layer that maps engine events to the web UI.

### Bot-attributed commits (lower bound on AI-assisted work)

| Measure | Commits | Share of 4,642 |
|---|---|---|
| Authored by `github-actions[bot]` (91) or `dependabot[bot]` (41) | 132 | 2.8% |
| Carry a `Co-authored-by:` trailer | 170 | 3.7% |
| Union of the two | 261 | 5.6% |

This is a **lower bound** on AI-assisted work: it captures only commits where tooling left a formal trace (bot authorship or an explicit trailer). Human-assisted-by-AI commits leave no such marker.

## Complexity

### Average file size by major directory (source trees only, tests excluded)

| Directory | Files | Lines | Avg lines/file |
|---|---|---|---|
| `packages/ai/src` | 52 | 35,986 | 692 |
| `packages/tui/src` | 32 | 14,635 | 457 |
| `packages/coding-agent/src` | 278 | 121,391 | 436 |
| `web/design/src` | 237 | 41,487 | 175 |
| `web/server/src` | 69 | 9,458 | 137 |
| `web/app/src` | 79 | 9,241 | 116 |

Engine code runs 3-6x denser than fleet web code — provider adapters and session cores grow long files, while the web side favors small components.

### Ten largest TypeScript files

| Lines | File |
|---|---|
| 22,331 | `packages/ai/src/models.generated.ts` (generated model catalog) |
| 11,748 | `packages/coding-agent/src/core/agent-session.ts` |
| 10,356 | `packages/coding-agent/test/daemon-mode.test.ts` |
| 10,031 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` |
| 7,262 | `packages/coding-agent/src/modes/daemon/daemon-mode.ts` |
| 5,527 | `packages/coding-agent/src/modes/daemon/daemon-supervisor.ts` |
| 5,499 | `packages/coding-agent/test/interactive-mode-status.test.ts` |
| 4,492 | `packages/coding-agent/test/agent-session-recursion.test.ts` |
| 3,868 | `packages/coding-agent/test/daemon-supervisor-monitor.test.ts` |
| 3,659 | `packages/tui/test/editor.test.ts` |

`models.generated.ts` leads but is machine-generated — the `UPSTREAM` manifest lists it under `generatedPaths` so upstream-sync verification ignores its drift. The largest handwritten file is the session core, `agent-session.ts`, at nearly 11,750 lines.

---

Related: [overview/architecture.md](overview--architecture) · [overview/index.md](overview) · [packages/index.md](packages) · [lore.md](lore)
