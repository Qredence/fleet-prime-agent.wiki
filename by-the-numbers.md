# By the numbers

Data collected on Aug 29, 2026. A snapshot of size, activity, bot attribution, and complexity for Qredence/fleet-prime-agent, measured on `origin/main` at HEAD `135138f5a`. All counts come from git and the working tree. Unless noted, line counts cover tracked source under `web/`, `packages/`, and `scripts/`, excluding `node_modules`, build output, lockfiles, and the generated `web/app/src/routeTree.gen.ts` (656 lines).

## Size

### Lines of code by language

| Language | Files | Lines |
| --- | --- | --- |
| TypeScript (`.ts`) | 235 | 32,947 |
| TSX (`.tsx`) | 198 | 40,478 |
| Node scripts (`.mjs`) | 16 | 3,900 |
| CSS (`.css`) | 4 | 532 |
| Shell (`.sh`) | 3 | 229 |
| **Total** | **456** | **78,086** |

```mermaid
xychart-beta
    title "Lines of tracked source by language (web, packages, scripts)"
    x-axis ["tsx", "ts", "mjs", "css", "sh"]
    y-axis "lines" 0 --> 45000
    bar [40478, 32947, 3900, 532, 229]
```

### Source vs test files

Of the 456 files above, 45 are unit test files (`*.test.ts` / `*.test.tsx`, 8,858 lines) and 411 are non-test source (69,228 lines). Two Playwright e2e specs under `web/app/playwright/` (709 lines) are included in the `.ts` totals and counted as source. The repo tracks 528 files overall, the remainder being configs, docs, workflows, and JSON fixtures.

| Package | Test files | Notes |
| --- | --- | --- |
| `web/app` | 20 | plus 2 Playwright specs (smoke, workspace-file-tree) |
| `web/server` | 25 | includes the 1,581-line event-mapper suite |
| `web/design` | 0 | contract-check scripts run instead (`scripts/*-check`) |
| `web/protocol` | 0 | zod schemas act as the contract |
| `packages/fleet-prime` | 0 | thin launcher, 44-line bin |

### Package count

5 packages total: 1 in the root npm workspace (`packages/fleet-prime`) and 4 in the `web/` pnpm workspace (`app`, `design`, `protocol`, `server`).

## Activity

### Commits per month

4,665 commits on `origin/main`, from 2025-08 through 2026-08. Note that the repo carries upstream-derived history (pi-mono, then PrimeIntellect prime-agent) through Jul 2026; only the last 185 commits (since 2026-08-10) are Qredence Fleet work.

```mermaid
xychart-beta
    title "Commits per month, full history on origin/main"
    x-axis ["2025-08", "2025-09", "2025-10", "2025-11", "2025-12", "2026-01", "2026-02", "2026-03", "2026-04", "2026-05", "2026-06", "2026-07", "2026-08"]
    y-axis "commits" 0 --> 1300
    bar [85, 53, 129, 280, 872, 1224, 377, 418, 456, 146, 184, 192, 249]
```

| Period | Commits |
| --- | --- |
| Full history | 4,665 |
| Last 90 days (since 2026-05-31) | 625 |
| Qredence Fleet era (since 2026-08-10) | 185 |

### Churn hotspots, last 90 days

Files under `web/`, `packages/`, `scripts/`, ranked by lines added. The vendored engine packages deleted on 2026-08-27 and lockfiles are excluded so the surviving codebase shows through; see the note below.

| File | Added | Deleted |
| --- | --- | --- |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | 2,496 | 392 |
| `web/server/src/prime-bridge.ts` | 2,416 | 1,013 |
| `web/server/src/event-mapper.ts` | 2,095 | 233 |
| `web/server/src/__tests__/event-mapper.test.ts` | 1,664 | 83 |
| `web/design/src/components/agents/ai-sidebar.tsx` | 1,287 | 222 |
| `web/design/src/components/motion/animated-sidebar.tsx` | 1,217 | 54 |
| `web/protocol/src/openui-schema.generated.json` | 1,071 | 4 |
| `web/protocol/src/openui-signatures.ts` | 912 | 7 |
| `web/app/src/lib/pi/use-pi-chat.ts` | 858 | 117 |
| `web/server/src/__tests__/prime-bridge.test.ts` | 790 | 87 |

The session-sidebar row merges the `fleet/` and `fleet-pi/` paths across the 2026-08-21 namespace fold (rename commits report 0/0 in raw numstat). Aug 2026 churn is dominated by the de-vendor migration regardless: commit `b31d4d8a5` alone touched 1,184 files with +3,970 / -399,684 lines. Without the exclusion above, the entire top-10 churn list would be deleted engine files (e.g. `packages/coding-agent/src/core/agent-session.ts` at +13,139 / -17,626).

## Bot-attributed commits

| Measure | Count | Share of 4,665 |
| --- | --- | --- |
| Commits with a `Co-authored-by:` line mentioning `[bot]` | 42 | 0.9% |
| Commits authored by any `[bot]` identity | 132 | 2.8% |
| Authored by `github-actions[bot]` (upstream-era contributor approvals, 2026-01-18 to 2026-05-04) | 91 | 1.9% |
| Authored by `dependabot[bot]` (2026-06-01 to 2026-08-23) | 41 | 0.9% |

Of the 42 co-authored commits, 41 are dependabot's own and 1 carries a `coderabbitai[bot]` trailer (PR #76, 2026-08-25). These counts are a lower bound: commits produced with inline AI tooling leave no machine-readable trace. The only explicit AI marker in use is the `codex:` subject prefix, found on 14 commits (see [Fun facts](fun-facts)).

## Complexity

### Largest source files (non-test)

| File | Lines |
| --- | --- |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | 2,104 (71,315 bytes, largest source file in the repo) |
| `web/server/src/event-mapper.ts` | 1,862 |
| `web/server/src/prime-bridge.ts` | 1,403 |
| `web/design/src/components/motion/animated-sidebar.tsx` | 1,163 |
| `web/design/src/components/agents/ai-sidebar.tsx` | 1,065 |
| `web/protocol/src/openui-signatures.ts` | 1,009 |
| `web/design/src/components/openui/openui-library.tsx` | 951 |
| `scripts/edit-tool-stats.mjs` | 834 |

### Largest test files

| File | Lines |
| --- | --- |
| `web/server/src/__tests__/event-mapper.test.ts` | 1,581 (52,862 bytes) |
| `web/server/src/__tests__/prime-bridge.test.ts` | 703 |
| `web/app/src/lib/pi/use-pi-chat-messaging.test.tsx` | 630 |
| `web/app/src/lib/pi/chat-stream-state.test.ts` | 473 |

## Related

- [Lore](lore): where the history numbers come from
- [Fun facts](fun-facts): oddities behind these counts
