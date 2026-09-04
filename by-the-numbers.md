# By the numbers

Data collected on 2026-09-04 from the tracked `main` checkout at
`dda4bb51038be47b1c3d4c1472e2446baa95eac7`. Source counts cover the `src/`
directories under `web/app`, `web/design`, `web/protocol`, and `web/server`,
plus `packages/fleet-web/bin` and `scripts`. Generated files and tests are
counted separately.

## Size

| Metric | Value |
| --- | --- |
| Production code files | 446 |
| Production code lines | 74,512 |
| Test files | 58 |
| Test lines | 11,957 |
| All counted TypeScript, TSX, JavaScript, and MJS lines | 86,469 |
| Workspace packages | 5 |
| Tracked repository files | 599 |
| Root lockfile lines | 12,000+ |
| Node runtime floor | `>=22.12.0` |
| Pinned Prime Agent runtime | `0.9.1` |

Production lines by language:

```mermaid
xychart-beta
    title "Production lines by language"
    x-axis ["TypeScript", "TSX", "MJS", "JavaScript"]
    y-axis "Lines" 0 --> 45000
    bar [28577, 40355, 5490, 90]
```

| Area | Production files | Production lines | Test files | Average production file |
| --- | ---: | ---: | ---: | ---: |
| `web/app/src` | 70 | 8,848 | 27 | 126 lines |
| `web/design/src` | 276 | 45,533 | 0 | 165 lines |
| `web/protocol/src` | 17 | 4,487 | 0 | 264 lines |
| `web/server/src` | 53 | 9,000 | 28 | 170 lines |
| `packages/fleet-web/bin` | 1 | 48 | 0 | 48 lines |
| `scripts` | 29 | 6,596 | 3 | 227 lines |

The design package contains 61% of the counted production lines. The server
and app packages carry most of the focused behavioral tests; protocol and
design contracts are also checked by package scripts and rendering checks.

## Activity

The repository has 4,685 commits on `origin/main`, from the initial
2025-08-09 monorepo commit through 2026-09-04. The latest 90 days contain 623
commits. The monthly totals below include the current partial month.

| Month | Commits |
| --- | ---: |
| 2025-12 | 872 |
| 2026-01 | 1,224 |
| 2026-02 | 377 |
| 2026-03 | 418 |
| 2026-04 | 456 |
| 2026-05 | 146 |
| 2026-06 | 184 |
| 2026-07 | 192 |
| 2026-08 | 258 |
| 2026-09, through 09-04 | 11 |

Recent commit counts by area, measured over the same 90-day window:

| Area | Commits touching the area |
| --- | ---: |
| `web/app` | 49 |
| `web/design` | 48 |
| `web/server` | 39 |
| `scripts` | 38 |
| `web/protocol` | 31 |
| `packages/fleet-web` | 2 |

The largest current production files are:

| Lines | File |
| ---: | --- |
| 2,151 | `web/server/src/prime-bridge.ts` |
| 2,007 | `web/server/src/event-mapper.ts` |
| 1,290 | `web/design/src/components/registry/beui/agents/ai-sidebar.tsx` |
| 1,186 | `web/design/src/components/registry/beui/motion/animated-sidebar.tsx` |
| 1,009 | `web/protocol/src/openui-signatures.ts` |
| 951 | `web/design/src/components/openui/openui-library.tsx` |
| 856 | `web/app/src/lib/pi/use-pi-chat.ts` |
| 834 | `scripts/edit-tool-stats.mjs` |

## Bot-attributed commits

At least 132 of the 4,685 `origin/main` commits, or 2.8%, have a bot-like
author identity: 91 from `github-actions[bot]` and 41 from
`dependabot[bot]`. This is a lower bound. Inline coding assistants and
human-authored commits produced with AI help leave no reliable marker in Git
history.

## Complexity

The average-file column above shows where code is concentrated. Import-depth
analysis is not a repository quality gate, so this snapshot uses the
largest-file list and the package boundaries as practical complexity signals.
The two largest files, `prime-bridge.ts` and `event-mapper.ts`, are the main
places where runtime lifecycle, event normalization, and browser presentation
meet. Changes in those files should include focused server tests and, when
the wire contract changes, browser validation.

For the architectural explanation behind these numbers, read
[architecture](overview--architecture). The maintenance implications of
the largest files and stale contracts are listed in
[cleanup opportunities](cleanup-opportunities).
