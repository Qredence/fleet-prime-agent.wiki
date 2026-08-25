# Lore

A narrative history of Fleet Prime Agent. Every date below is taken from git history (commit dates, tag creation dates) or from files in this repository. Quantitative backing lives in [by-the-numbers.md](by-the-numbers); the current shape of the system is in [overview/architecture.md](overview--architecture).

## Prehistory: the pi-mono lineage

Before any of this repository existed, the engine's ancestry traces to Mario Zechner's [pi-mono](https://github.com/badlogic/pi-mono). The README acknowledges it directly: "Fleet Prime Agent is powered by [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent), whose lineage includes pi-mono by Mario Zechner." The `pi-` prefix survives everywhere in the code — packages are published as `@earendil-works/pi-ai`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-tui`, and `@earendil-works/pi-coding-agent` — so the founding name outlived three ownership changes.

## The monorepo bootstrap (2025-08-09)

The first commit, on 2025-08-09, is `a74c5da11 "Initial monorepo setup with npm workspaces and dual TypeScript configuration"`. It laid down 63 files: npm workspaces, a Biome config, and the seeds of `packages/agent`, `packages/tui`, and `packages/coding-agent`. Five of that commit's TypeScript files survive to this day essentially in place, including `packages/agent/src/agent.ts` and `packages/tui/src/autocomplete.ts`.

The early months were slow. Monthly commits ran at 53-129 through October 2025 while `packages/ai` appeared on 2025-08-17 ("unified AI package with OpenAI, Anthropic, and Gemini support") and `docs/` on 2025-10-12.

## Engine growth under Prime Intellect (late 2025 - mid 2026)

The curve bends sharply upward from November 2025: 280 commits in November, then the two heaviest months in repo history — 872 in December 2025 and 1,224 in January 2026. This is when the coding-agent core took shape; the daemon mode, session management, and provider surface (`packages/ai` is still, per line count, the second-largest package) all date from this push.

Two naming events anchor the era:

- **2026-05-07** — commit `3e5ad67e0 "chore: migrate pi packages to earendil works scope"` renamed the npm namespace to `@earendil-works`. Why "Earendil" appears to be deliberate: Eärendil is Tolkien's mariner who carries a Silmaril across the sky — a light-bearer motif that fits an agent product. The repository itself records only the migration date, not the reasoning.
- **2026-05-08** — commit `8bfef71c4 "add rlm recursion bridge (#16)"` created what is now `prime-agent-runtime/`, the Python shim exposing the recursive-language-model harness (`src/rlm/`: harness, skills, MCP glue) to the agent loop.

Then came release cadence as a way of life. The first tag, `v0.0.1-demo.1`, landed 2026-05-14, followed by six more demo tags the same day. From there releases never stopped: v0.0.x through May-June, v0.1.x in mid-June, v0.2.x into July, v0.3.x and `v0.4.0` (2026-07-31) — **55 tags in 99 days**.

### The v0.5 to v0.8 sprint (August 2026)

August 2026 compressed four minor releases into eighteen days:

| Tag | Date |
|---|---|
| v0.5.0 | 2026-08-03 |
| v0.5.1 / v0.6.0 | 2026-08-04 |
| v0.6.1 / v0.7.0 | 2026-08-05 |
| v0.7.1 | 2026-08-07 |
| v0.7.2 | 2026-08-11 |
| v0.7.3 | 2026-08-17 |
| v0.7.4 | 2026-08-19 |
| v0.8.0 | 2026-08-21 |

v0.8.0 (`8d7deeab5 "chore(release): prepare v0.8.0 (#1618)"`) is the exact upstream snapshot vendored into this repo today, pinned by the root `UPSTREAM` manifest.

## The Fleet web product (2026-08-10 onward)

On **2026-08-10**, commit `e020c504b "feat: merge fleet-pi web frontend into prime-agent monorepo"` brought Qredence's separate web frontend into the tree. Three days later, on **2026-08-13**, commit `f3cd0215f "feat(web): isolate the Qredence UI under a pnpm workspace"` performed the major rewrite that defines today's layout: the UI moved under `web/` with its own pnpm workspace (`app`, `design`, `protocol`, `server`), deliberately excluded from the root npm workspaces. Same day, `8a9fe581e` rebranded it "Fleet Prime" and added the launcher script.

The boundary rules hardened over the following week:

- **2026-08-15** — `e13a1882f` added the `fleet-prime` bin entry (backed by `fleet-prime.sh`) to launch the web interface; the same day the fleet product cut its first independent tags, `v0.1.0` and later `v0.2.0-origin` (2026-08-19), running alongside the upstream version line.
- **2026-08-11** — the ADR campaign against the seam backdoor (below) ran in three PRs, ending with protocol bump to v8.
- **2026-08-23** — CodeQL scanning was scoped to Fleet-owned code, acknowledging that `packages/` is not locally maintained.
- **2026-08-25** — the presentation-stream arc landed: PRs #76-#79, all merged the same day, wired Prime Agent activity into the web stack end to end:
  - `afcff74ea feat(web-protocol): add Prime Agent presentation contracts (#76)`
  - `789d9dc2b feat(web-server): persist Prime Agent session presentation (#77)`
  - `60071ef36 feat(web-design): render Prime Agent activity and artifacts (#78)`
  - `342d084ec feat(web-app): integrate Prime Agent presentation streams (#79)`

That is the contract-first pattern in miniature: protocol, server persistence, design-system rendering, app integration — one layer per PR.

## Longest-standing features

Five TS files from the 2025-08-09 bootstrap commit still exist at their original paths, making them the oldest surviving code:

- `packages/agent/src/agent.ts`
- `packages/tui/src/autocomplete.ts`
- `packages/tui/src/index.ts`

Blame on these files shows lines dated 2025-08-09, the repo's first day. Tab-completion in the TUI has therefore been alive, in place, for the entire life of the project.

## Deprecated and removed

- **InteractiveModeLocalSessionHost** — the big one. It was a documented "legacy" backdoor handing terminal UI code raw `AgentSession`, `SessionManager`, and `ExtensionRunner` handles whenever the connection was in-process. [docs/adr/0001-kill-interactivemode-localsessionhost.md](../docs/adr/0001-kill-interactivemode-localsessionhost.md) records why it died: every feature built through it silently became daemon-incompatible, undercutting the `AgentConnection` contract from the inside. Removal ran across three PRs on 2026-08-11 (`97eb62a13` migrated InteractiveMode off the host, `5084a2319` deleted it and bumped the daemon protocol to v8 for `seedMessages`). `CONTEXT.md` now lists "local host", "host services", and "legacy bridge" as banned vocabulary.
- **`@deprecated` markers** — 14 remain in source. In `packages/ai/src/utils/oauth/types.ts` and `index.ts`, old OAuth type/function names point to `OAuthProviderId` and `getOAuthProviders()`; in `web/design/src/components/agents/input-bar.tsx`, the standalone `onAttach`/`attachedImages` props cede to an `attachments` object. These look like ordinary API evolution rather than a removal program.
- **fleet-pi, pre-isolation** — the web frontend lived one week inside the monorepo proper before being quarantined into its own pnpm workspace; its earlier name survives only in the merge-commit subject of 2026-08-10.

## Growth trajectory

Monthly commit velocity tells the shape of the whole story:

```mermaid
---
config:
  theme: neutral
---
xychart-beta
    title "Commits per month"
    x-axis ["Aug25", "Sep25", "Oct25", "Nov25", "Dec25", "Jan26", "Feb26", "Mar26", "Apr26", "May26", "Jun26", "Jul26"]
    y-axis "Commits" 0 --> 1300
    bar [85, 53, 129, 280, 872, 1224, 377, 418, 456, 146, 184, 192]
```

(August 2026 stands at 226 through the 25th.) Package birthdays summarize the same arc: `packages/agent` and `packages/tui` on day one, `packages/ai` on 2025-08-17, `packages/coding-agent` on 2025-10-17, the Python bridge on 2026-05-08, and the entire `web/` workspace on 2026-08-13. The engine grew for a year before the product around it existed.

---

Related: [by-the-numbers](by-the-numbers) · [Overview](overview) · [Architecture](overview--architecture)
