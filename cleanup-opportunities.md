# Cleanup opportunities

Active contributors: Zachary BENSALEM, Sebastian Müller, Seth Karten, kt

Verified leftovers from the vendored-engine era (deleted 2026-08-27, commit
`b31d4d8a5`) plus a few other observations. Every item below was checked
against the current tree at `main`. Nothing here is broken-by-design; these
are dead references, stale defaults, and vacuous gates.

## Vendored-era dead ends

These files reference `UPSTREAM`, `packages/{agent,ai,tui,coding-agent}`, or
`prime-agent-runtime/`, none of which exist anymore.

### CI and sync tooling

| File | Problem |
| --- | --- |
| `.github/workflows/upstream-sync.yml` | Daily 04:17 cron job that reads the root `UPSTREAM` manifest (deleted) in its detect step, runs `scripts/sync-upstream.mjs`, and commits `UPSTREAM packages prime-agent-runtime package-lock.json` (all deleted paths). Its scheduled runs can only fail. Replace with a runtime-pin watch or delete. |
| `scripts/sync-upstream.mjs` | "Sync the vendored upstream engine (packages/, prime-agent-runtime/) with the release pinned in the root UPSTREAM manifest." Reads `UPSTREAM` at repo root; the manifest and both target trees are gone. |
| `.github/dependabot.yml` | Four `package-ecosystem: npm` entries for deleted directories `/packages/ai`, `/packages/agent`, `/packages/tui`, `/packages/coding-agent` (each with `open-pull-requests-limit: 0`), and a comment block that still describes the vendored model: "pinned by the root UPSTREAM manifest", "check:upstream fails CI", "updates arrive via node scripts/sync-upstream.mjs --apply". Neither `UPSTREAM` nor a `check:upstream` script exists anymore. The root ignore list (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`) still serves a purpose — all five remain in `package-lock.json` as transitive dependencies of the pinned runtime tarball, so they are engine-owned and should not get root-level bump PRs — but its comment justification ("declared in vendored packages/* manifests", "updated only via sync-upstream.mjs", "fail check:upstream") describes a world that no longer exists and needs rewriting. |

### Scripts

| File | Status | Evidence |
| --- | --- | --- |
| `scripts/build-binaries.sh` | Stale | Header says it mirrors `.github/workflows/build-binaries.yml` (deleted) and outputs to `packages/coding-agent/binaries/` (deleted). |
| `scripts/setup-kernel-venv.sh` | Stale | Runs `npx tsx packages/coding-agent/src/core/kernel/bootstrap-cli.ts`; that file no longer exists. |
| `scripts/profile-coding-agent-node.mjs` | Stale | Targets `packages/coding-agent/dist/cli.js` and `src/cli.ts`, plus `PI_CODING_AGENT_DIR`-era profiling of the deleted TUI/RPC startup. |
| `scripts/session-transcripts.ts` | Stale | Imports `../packages/coding-agent/src/core/session-manager.js` (deleted); cannot run. |
| `scripts/bench-attach-bytes.mjs` | Stale | Spawns the daemon from `packages/coding-agent/dist/cli.js` (deleted). |
| `scripts/bench-daemon-startup.mjs` | Stale | Spawns the daemon from `packages/coding-agent/dist/bundle/cli.js` (deleted). The benchmark target now lives at `node_modules/prime-agent/dist/bundle/cli.js` (see `daemonCliEntrypoint()` in `web/server/src/daemon-runtime.ts`). |
| `scripts/boot-bench.mjs` | Stale | Imports `packages/coding-agent/dist/core/kernel/{index,bootstrap,boot-gate}.js` (deleted). |
| `scripts/session-context-stats.mjs` | Stale | Defaults to `~/.pi/agent/sessions` and reads `packages/ai/src/models.generated.ts` (deleted). |
| `scripts/sync-versions.js` | Effectively stale | Syncs version lockstep across `packages/*`; only `packages/fleet-prime` remains, and its version is stamped by the release workflow (`npm --prefix packages/fleet-prime version ...`). Not referenced by any npm script or CI job. |
| `scripts/read-tool-stats.mjs` | Stale paths | Defaults to `~/.pi/agent/sessions` (legacy; the runtime uses `~/.prime/agent/sessions`) and to `packages/coding-agent/src/core/tools/read.ts` (deleted) as the active-tool source. Accepts `--sessions-dir`, so it still works against real data if pointed there. |
| `scripts/edit-tool-stats.mjs` | Stale paths | Same `~/.pi/agent/sessions` default plus `~/.pi/agent/extensions/edit.ts`. |
| `scripts/cost.ts` | Stale paths | Hardcodes `~/.pi/agent/sessions` with no override flag. |
| `scripts/stats.ts` | Stale paths | Defaults to `~/.pi/agent/sessions`; `--sessions-base` override exists. |
| `scripts/tool-stats.ts` | Stale paths | Defaults to `~/.pi/agent/sessions`; `--sessions-dir` override exists. |
| `scripts/check-browser-smoke.mjs` + `scripts/browser-smoke-entry.ts` | Still valid | Entry imports `@earendil-works/pi-ai`, which remains a pinned tarball dependency. Exposed as `npm run check:browser-smoke` but not part of `npm run check` or any CI job; wiring it in or dropping it are both reasonable. |
| `scripts/install-shim-test.sh` | Still valid | Standalone shim smoke test for the current installer (prime-agent preservation, shim location, exec target). |
| `scripts/lib/changelog-fragments.mjs` | Orphaned | Not imported by any script or workflow; fragment tooling for a changelog assembly that nothing invokes. |
| `scripts/render-logo.py` | Still valid | Asset tooling, only referenced by itself. |

### QA skill config

`.factory/skills/qa/config.yaml` (untracked agent-tooling directory, git-
ignored) defines three apps: `web-app` is correct, but `cli` and `tui`
`path_patterns` point at deleted trees (`packages/coding-agent/src/cli/**`,
`packages/coding-agent/src/core/sdk/**`, `packages/tui/**`) with a
`build_command: npm run build` that now builds the web release instead. The
`admin` persona describes permissions that do not exist in an auth-less
single-user app. Stale against the product; only relevant if the QA skill is
re-run.

## TODO/FIXME inventory

`rg "TODO|FIXME"` (case-sensitive, excluding `node_modules`, `dist`, and
lockfiles) returns **0 matches** across the repo. Case-insensitive scanning
only surfaces product vocabulary (the Todo tool, `ChatPlanTodo`, OpenUI
`Todo` signature), not outstanding work markers.

## Complexity hotspots

| File | Lines | Note |
| --- | --- | --- |
| `web/design/src/components/fleet-pi/session-sidebar.tsx` | 2,104 (71 KB on disk) | Largest UI component by far; combines session list, project tree, and workspace navigation in one file. |
| `web/server/src/event-mapper.ts` | 1,862 | Pure mapping layer; its size is matched by a ~52k-line test suite in `web/server/src/__tests__/event-mapper.test.ts`, which is what keeps it safe to refactor. |
| `web/server/src/prime-bridge.ts` | 1,403 | Session registry, kernel gate, presentation persistence, OpenUI prompt transitions. |

No action required, but these are the three files where future growth will
hurt most.

## Housekeeping

- **`.DS_Store`**: none tracked (`git ls-files` is clean). Nothing to do.
- **Untracked scratch directories**: `.agents/`, `.chunk/`, `.factory/`,
  `.remember/`, and `docs/superpowers/` are git-ignored agent-tooling scratch
  (the latter holds three dated planning docs from 2026-08-11). They are not
  product code; the only tracked agent configs are `.codex/config.toml`,
  `.codex/setup.sh`, and `.cursor/BUGBOT.md`, none of which carry
  vendored-era references.
- **`plans/`**: gitignored working plans (013–015) used as source material
  for [Design decisions](background--design-decisions); intentionally not
  shipped.
- **Vacuous changelog gate**: the changelog-fragment workflow checks
  `packages/fleet-prime/src/**`, but the launcher package has no `src/`
  directory (only `bin/` and gitignored `dist/`). The gate passes
  vacuously for every PR today; either point it at `bin/` or drop it until
  the package grows source again.

## Related

- [Design decisions](background--design-decisions) — the de-vendor plan
  that orphaned the files above
- [Release pipeline](deployment--release-pipeline) — the workflows that
  replaced the vendored sync model
- [Deployment](deployment) — runtime pin and its checks
