# Debugging

Active contributors: Mario Zechner, Zachary BENSALEM, kt

## Client tier

Client bugs are reproduced in vitest first: `web/app/vitest.config.ts` runs under happy-dom with globals enabled, with `@testing-library/react` for component state assertions. Reproduce the failure as a test (`pnpm exec vitest run <file>` from `web/app`), then fix the component or hook. For React quality regressions, the `react-doctor` skill scans lint, accessibility, bundle size, and architecture; its waiver registry is `doctor.config.jsonc`. Before "fixing" a flagged pattern, check the waiver list — each entry documents why the pattern is intentional (for example the `WorkspacePanel` controlled/uncontrolled selection owner, or the `React.lazy` boundary in the OpenUI static-render harness). If a new flag is genuinely wrong, fix the code; if it is a documented trade-off, add a scoped waiver with evidence rather than contorting the code.

## Server tier

`web/server/src/__tests__/` covers the bridge, event mapper, daemon runtime, HTTP handlers, and the session/workspace registries. Tests run against the in-process adapter (`web/server/src/in-process-test-connection.ts`), so a failing server test never needs a user daemon, a provider account, or network access. When a pinned runtime upgrade changes the daemon protocol, `docs/guides/upstream-runtime.md` requires the daemon-runtime and bridge parity tests to run in the same PR.

## The running app

- Serve the production bundle locally with `fleet-agent --host 127.0.0.1 --port 3000`. The launcher accepts loopback hosts only (`127.0.0.1`, `localhost`, `::1`; default `127.0.0.1:3000`) and rejects non-loopback binds and origins. In a source checkout without a built bundle, it falls back to `vite dev` for `web/app`.
- Drive the TUI through tmux per `docs/guides/tmux-testing.md` — dedicated session, `send-keys`, `capture-pane`.
- Stale daemon: the web server attaches to `$TMPDIR/prime-agent-<UID>/daemon.sock` whenever the daemon there answers the protocol probe. A daemon left running from a previous install layout accepts connections but cannot spawn session workers — every chat send fails after 30 s with `Timed out after 30000ms waiting for the Prime Agent daemon response to "create"`. Check attached clients with `lsof` on the socket, stop the orphaned daemon, and let the next request spawn a fresh one; sessions persist in `~/.prime/agent/sessions`.

## Bundle-contract failures

`pnpm --filter @prime-agent/web run check:bundle` runs `web/app/scripts/check-bundle-budget.mjs`, also wired into `pnpm run build`. It requires a fresh production build and enforces:

- exactly one `routes-*.js` client entry;
- at least 30% route-entry gzip reduction against the 1,058,534-byte baseline;
- eager graph at most 450 KiB gzip, and no more than 5% growth over the 352,192-byte accepted baseline;
- no forbidden chunks in the eager graph (`openui-renderer`, `settings-dialog`, `markdown-code`, `artifacts-panel`, `resources-panel`, `session-insights-panel`, `workspace-panel`) and no eager Recharts or Shiki implementation code.

Case study: rolldown 1.2.5 (Vite 8's bundler) re-chunked the client graph — the app shell merged into one eager chunk and the eager graph grew 24%, tripping `check:bundle`. The response was pinning `rolldown: 1.2.4` in `pnpm-workspace.yaml` until upstream chunking settles, keeping code-split boundaries behind `lazy(() => import(...))`. Agents cannot run production builds locally (`AGENTS.md` reserves `pnpm run build` for authorized release builds), so bundle failures are diagnosed from the failing CI or release job's output, which names each violation.

## Runtime pin verification

`pnpm run check` starts with `check:runtime` (`scripts/check-prime-agent-runtime.mjs`). It validates `PRIME_AGENT_RUNTIME.json` (package name, semver, versioned tarball URL, lowercase SHA-256) and cross-checks both consumers: `packages/fleet-prime/package.json` and `web/server/package.json` must pin the exact tarball, and `pnpm-lock.yaml` must carry the matching specifier and integrity. `PRIME_RUNTIME_VERIFY_TARBALL=1` — set in the CircleCI release job — additionally downloads the tarball and verifies its SHA-256 against the manifest and SHA-512 against the lockfile. A failure here after an upgrade means the manifest, package pins, and lockfile have drifted; fix `PRIME_AGENT_RUNTIME.json` and re-run `pnpm install`.

## doctor.config.jsonc

The react.doctor scan configuration: ignore globs plus per-file rule overrides, every waiver carrying its rationale and decision date. Treat it as the registry of intentional exceptions — new waivers need evidence, and a waiver that no longer matches reality gets removed rather than broadened. See also [patterns and conventions](how-to-contribute--patterns-and-conventions) and [dependencies](reference--dependencies).
