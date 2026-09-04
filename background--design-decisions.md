# Design decisions

**Active contributors:** Zachary BENSALEM, Mario Zechner

These decisions explain why the current Fleet code is split across packages
and why several boundaries are enforced by scripts and schemas.

## Framework-free handlers mounted by client routes

**Decision.** `web/server` exports `Request`-to-`Response` handlers, while
TanStack Start route files in `web/app/src/routes/api/` only mount those
handlers.

**Alternatives.** Run a separate Express/Fastify service, or implement HTTP
logic directly in the app package.

**Trade-off.** The same handlers run under Vite, the packaged Node launcher,
and deterministic tests. The cost is one thin route file per endpoint and a
strict rule that browser code cannot import the execution runtime.

## Stock runtime tarball instead of a vendored fork

**Decision.** Fleet consumes the stock Prime Agent release tarball recorded in
`PRIME_AGENT_RUNTIME.json`. The current pin is `prime-agent` 0.9.1. The
manifest, package dependencies, and lockfile are checked together.

**Alternatives.** Copy the engine source into Fleet, or depend on a mutable
npm version.

**Trade-off.** The tarball and checksum make the engine byte-specific and keep
ownership clear. A runtime fix still requires a Fleet pin upgrade, and
upstream advisories cannot be repaired by patching an engine copy here.

The change that ended the vendored-runtime era was
`b31d4d8a5` on 2026-08-27. The upgrade procedure is in
`docs/guides/upstream-runtime.md`.

## HTTP-only browser boundary

**Decision.** `web/app` and `web/design` communicate with the server through
Fleet's HTTP, NDJSON, SSE, and protocol types. Only `web/server` imports
`prime-agent`, `@earendil-works/pi-agent-core`, or `@earendil-works/pi-ai`.

**Trade-off.** The browser bundle stays independent of daemon objects and
runtime changes. The cost is maintaining `web/protocol` and mapping every
browser-visible event explicitly.

`scripts/check-web-boundaries.mjs` enforces the import direction.

## NDJSON for turns and SSE for session events

**Decision.** `POST /api/chat` owns the request-scoped active-turn stream.
`GET /api/chat/events` owns session-wide pushes, pending dialogs, child-agent
streams, and replay.

**Alternatives.** Use one WebSocket, SSE for everything, or NDJSON for
everything.

**Trade-off.** Two transports add protocol surface, but an active turn has a
clear request/response lifecycle while dialogs and reconnects have a durable
session channel. The browser can reconnect without re-running a turn.

## Bounded replay and explicit resync

**Decision.** `web/server/src/ring-buffer.ts` keeps up to 500 in-memory frames
per channel with monotonically increasing sequence numbers. If a cursor falls
behind the retained range, `web/server/src/handlers/chat-events.ts` emits
`resync-required` and the browser hydrates the session snapshot.

**Alternatives.** Persist every event to disk, or replay the turn by executing
it again.

**Trade-off.** The process has little state to maintain and never repeats
model work. The buffer cannot promise cross-restart or unbounded history, so
hydration and sidecars remain the recovery path. The durable contract is in
`docs/reference/adapter-contract.md`.

## Managed kernels run server-side

**Decision.** The server provisions and prewarms the managed IPython kernel.
`/api/health` reports readiness, and first tool use can await a kernel that is
still starting.

**Alternatives.** Launch kernels from the browser, or block session creation
until the kernel is ready.

**Trade-off.** Background prewarming avoids putting kernel startup in front of
the first screen. Server ownership also lets the bridge manage cleanup and
per-workspace lifecycle.

## Schema-validated OpenUI artifacts

**Decision.** OpenUI signatures and artifact validation live in
`web/protocol/src/`. The server validates before storage, and the renderer
validates again before placing HTML in a sandboxed iframe.

**Alternatives.** Hand-write a component for each artifact, or render free-form
HTML directly.

**Trade-off.** The schema and rendering checks prevent drift between the model
contract and UI. The cost is maintaining generated signatures and running
rendering checks on every change. The security constraints are documented in
[security](security).

## One pnpm workspace

**Decision.** The five packages are resolved by one root `pnpm-lock.yaml`.
`pnpm-workspace.yaml` owns the release-age, trust, install-script, and
override policy.

**Alternatives.** Keep separate npm and pnpm installations, or give every
package its own lockfile.

**Trade-off.** One workspace gives CI and developers the same dependency graph
and keeps the runtime pin synchronized between the server and launcher. The
cost is that root `npm install` is unsupported and can create a conflicting
layout.

## CircleCI validation and package-first publication

**Decision.** `.circleci/config.yml` runs validation and package verification.
After `ci-success`, release preparation and publication jobs run on `main`.
Changesets opens a release pull request; publication consumes the verified
package artifact after that pull request is merged.

**Alternatives.** Publish from a tag-only job, publish directly from GitHub
Actions, or let each package publish independently.

**Trade-off.** The release path has one package artifact, one verification
chain, and one npm publisher. The current GitHub Actions directory contains
the changelog-fragment check; CircleCI owns the build, tests, package
verification, and publish jobs.

## Product package renamed to `fleet-web`

**Decision.** The public package is `@qredence/fleet`, stored in
`packages/fleet-web`. Its binary names remain `fleet-agent` and
`fleet-prime`.

**Trade-off.** The directory name now matches its role as the web launcher
distribution, while retaining the existing command names for users. Package
metadata, scripts, and docs must use `packages/fleet-web`; `fleet-prime` is
only the binary and shell-wrapper name.
