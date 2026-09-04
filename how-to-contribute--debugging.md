# Debugging

Active contributors: Zachary BENSALEM, Mario Zechner, kt

Debug from the boundary that owns the failure. Browser state and rendering
live in `web/app` and `web/design`; runtime attachment and event mapping live
in `web/server`; shared shapes live in `web/protocol`.

## Client tier

Start with a focused Vitest test under `web/app/src/lib/pi/` or the relevant
component test. The app Vitest configuration uses happy-dom and Testing
Library. Stream and reducer problems usually involve
`web/app/src/lib/pi/chat-fetch.ts`, `web/app/src/lib/pi/chat-stream-state.ts`,
or `web/app/src/lib/pi/use-pi-chat.ts`.

For rendering or architecture findings, inspect the matching waiver in
`web/doctor.config.jsonc` before changing code. The React Doctor setup is
described in `docs/guides/react-doctor.md`.

## Server tier

Server tests use the deterministic connection factory in
`web/server/src/in-process-test-connection.ts`; they do not need a real
provider, user credential, or daemon. Useful focused suites include
`web/server/src/__tests__/prime-bridge.test.ts`,
`web/server/src/__tests__/event-mapper.test.ts`,
`web/server/src/__tests__/daemon-runtime.test.ts`,
`web/server/src/__tests__/chat-events.test.ts`, and
`web/server/src/__tests__/sse-replay.test.ts`.

## Daemon attachment

`web/server/src/daemon-runtime.ts` probes the per-user socket
`$TMPDIR/prime-agent-<UID>/daemon.sock`. It accepts only the protocol identity
exported by the pinned runtime. If the socket belongs to an incompatible
daemon, stop that daemon and retry; Fleet will not attach to a different
protocol. If a previously installed daemon is stale, inspect the socket
owner before stopping anything.

## Running the app

For development:

```bash
pnpm run dev:web
```

For a built launcher:

```bash
fleet-agent --host 127.0.0.1 --port 3000
```

The launcher accepts loopback hosts only. Terminal-mode behavior can be
checked with the dedicated tmux procedure in `docs/guides/tmux-testing.md`.

## Bundle-contract failures

`pnpm --filter @prime-agent/web run check:bundle` requires a fresh build and
runs `web/app/scripts/check-bundle-budget.mjs`. It checks the single route
entry, its 30% gzip reduction from the 1,058,534-byte baseline, the 450 KiB
eager-graph cap and 5% growth limit over 352,192 bytes, forbidden eager
chunks, and eager Recharts/Shiki implementation imports.

Dependency chunking can change this result. The current `rolldown` override in
`pnpm-workspace.yaml` is pinned to 1.2.4 until a newer chunk graph passes the
contract.

## Runtime-pin failures

`pnpm run check:runtime` runs
`scripts/check-prime-agent-runtime.mjs`. It checks the package name, version,
tarball URL, SHA-256, both package manifests, and the lockfile. Set
`PRIME_RUNTIME_VERIFY_TARBALL=1` to download the archive and compare both
SHA-256 and lockfile SHA-512. After a runtime upgrade, follow
`docs/guides/upstream-runtime.md` and run the focused daemon/bridge suites.

See [patterns and conventions](how-to-contribute--patterns-and-conventions) for the
browser/runtime boundary and [dependencies](reference--dependencies) for
the supply-chain checks.
