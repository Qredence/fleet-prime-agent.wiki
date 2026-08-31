# web-server: the HTTP and SSE bridge package

## Active contributors

- Zachary BENSALEM

## Purpose

`@prime-agent/web-server` is the private workspace package that turns HTTP requests from the browser into operations on the upstream Prime Agent engine, and turns engine events back into the [chat protocol](packages--web-protocol) frames the browser understands. It is the only place in the Fleet workspace allowed to import `prime-agent` and the pinned `@earendil-works/pi-agent-core` / `@earendil-works/pi-ai` tarballs; browser code (`web/app`, `web/design`) talks HTTP only.

The package is not a standalone HTTP server. It exports pure handler functions (`Request => Promise<Response>`) plus the [PrimeBridge](packages--web-server--prime-bridge) coordinator, and `web/app` mounts them as TanStack Start server routes under `web/app/src/routes/api/` (dev: `vite dev --port 3000`; release: client build + esbuild-bundled server via `packages/fleet-prime/scripts/build-web-release.mjs`). Engine sessions never run in the web process: every session is a worker owned by the shared Prime daemon, spawned and attached through [daemon-runtime](packages--web-server--daemon-runtime).

## Directory layout

Full paths under `web/server/src/`:

- `index.ts` — public barrel: all handler exports, `PrimeBridge`, `PrimeConfig`, and the bridge singleton accessors.
- `prime-bridge.ts` — `PrimeBridge`, the central session coordinator (sessions, streaming dispatch, dialogs, forks, presentation sidecars).
- `daemon-runtime.ts` — daemon spawn/probe/attach, `createDaemonWebAgentConnection`, session catalog calls.
- `event-mapper.ts` — pure translation from daemon `AgentConnectionEvent` to `ChatStreamEvent`.
- `singleton.ts` — `getBridge()` / `setBridgeForTests()` / `resetBridgeForTests()`.
- `prime-config.ts` — `getPrimeConfig()`: process-wide `AuthStorage`, `ModelRegistry`, `SettingsManager`, `ProjectRegistry`.
- `connection-runtime.ts` — `AgentSessionRuntime` shim for in-process connections.
- `in-process-test-connection.ts` — explicit test-only connection factory (`createInProcessTestAgentConnection`).
- `wrap-api-handler.ts` — `wrapApiHandler`, `chatErrorEnvelope`, `safeErrorMessage`: one error envelope for every route.
- `ring-buffer.ts` — `RingBuffer`: per-session replay storage for SSE.
- `sse-replay.ts` — replay filtering (`shouldReplaySseEvent`, `normalizeSseReplayEvent`).
- `pending-dialogs.ts` — `PendingDialogRegistry`: dialog promises decoupled from SSE connection lifetimes.
- `session-commands.ts` — backend slash-command parsing (`/compact`, `/refine`, `/goal`, `/autonomous`).
- `session-list.ts` — `normalizeSessionListRow`: normalize `SessionInfo`/`SessionSummary` rows across an HMR boundary.
- `project-registry.ts` — `ProjectRegistry` persisted at `~/.prime/agent/fleet-projects.json` (projects, session-to-project assignments, directory tokens).
- `project-request.ts` — `cwdForRequest`/`projectIdFromRequest`: resolve a request's project to a server-owned cwd.
- `prime-agent-presentation.ts` — `PrimeAgentSessionPresentation` persistence (`session-artifacts/<session>/presentation.json`), `stablePresentationId`, `upsertArtifact`.
- `managed-attachments.ts` — per-session attachment storage under `session-attachments/` with validation limits.
- `managed-plan-presentations.ts` — per-session plan presentation sidecars (`session-plan-presentations/`) and fork copying.
- `custom-provider-store.ts` — read/write of custom providers in `~/.prime/agent/models.json`.
- `prime-provider-env-map.ts` — mirrored env-var names for builtin provider credential fields.
- `workspace-root.ts` / `workspace-paths.ts` / `workspace-tree.ts` / `workspace-file.ts` / `workspace-browse.ts` — workspace root resolution, path containment, tree/file reads, directory browsing.
- `handlers/` — the 26 HTTP handler modules (see [HTTP handlers](packages--web-server--http-handlers)).

## Key abstractions

- `PrimeBridge` — the one stateful object per process; see [prime-bridge](packages--web-server--prime-bridge).
- `BridgeSession` — one live session: `connection` (`AgentConnection`), `projectId`, `cwd`, `sessionPath`, cached `isStreaming`, `mapperState`, `uiContext`.
- `WebAgentConnection` / `WebAgentConnectionFactory` — the daemon-backed connection seam created by `createDaemonWebAgentConnection`.
- `AgentConnection` / `DaemonAgentConnection` — upstream engine seam imported from `prime-agent`; the bridge is a headless client of it.
- `EventMapperState` / `mapAgentConnectionEvent` — the per-session event translator; see [event-mapper](packages--web-server--event-mapper).
- `RingBuffer` / `replaySince` — SSE replay memory; see [streaming chat](features--streaming-chat).
- `PendingDialogRegistry` — pending question/confirm/select/input dialogs keyed by `toolCallId`.
- `PrimeConfig` — `authStorage`, `modelRegistry`, `settingsFor(cwd)`, `resourceLoaderFor(cwd)`, `projectRegistry`, `setDefaultCwd`, `reloadAuth`.
- `ProjectRegistry` — projects and session assignments persisted next to the engine state.
- `wrapApiHandler` — uniform `FleetErrorEnvelope` JSON errors (including `NETWORK_DISCONNECTED` daemon detection).

## How it works

### Server lifecycle: startup, singleton, shutdown

There is no boot script. The first request lazily builds the singletons, and they are pinned on `globalThis` so Vite's SSR full-module restarts (HMR of any route file) cannot wipe live sessions, open dialog promises, or caches:

- `getBridge()` (`singleton.ts`) constructs `PrimeBridge({ kernelTimeoutMs: 30_000, ringBufferCapacity: 500, dialogTimeoutMs: 60_000 })` once and stores it as `globalThis.__primeBridge`.
- `getPrimeConfig()` (`prime-config.ts`) constructs `AuthStorage`, `ModelRegistry`, `ProjectRegistry`, and the default `SettingsManager` once, rooted at `resolveDefaultWorkspaceRoot(process.cwd())` — the `PRIME_AGENT_WORKSPACE_ROOT` env override, else the nearest ancestor with a `.git`, else the start dir.
- The daemon is also lazy: the first session create/list/delete connects (or spawns) the shared daemon, and the startup promise is memoized per socket path.

Shutdown is deliberately passive. The daemon is spawned `detached` with `stdio: "ignore"` and `unref()`, so it — and every resident session worker — outlives the web process. Sessions keep streaming while Fleet restarts; the next process re-attaches by session path. Only explicit session deletion (`deleteSession`) kills a daemon worker. Tests use `resetBridgeForTests` / `setBridgeForTests` / `resetPrimeConfigForTests` instead of process shutdown.

### The HTTP surface

Roughly 30 endpoints under `/api`, mounted by `web/app/src/routes/api/`: chat turns (`POST /api/chat` as an NDJSON stream), SSE (`GET /api/chat/events`), session CRUD, slash commands, models, providers (incl. OAuth), questions, settings, resources, OpenUI artifacts, plan presentations, attachments, projects, and workspace browsing. The full wire contract lives in [web API](api--web-api); handler-by-handler detail in [HTTP handlers](packages--web-server--http-handlers).

### SSE plus ring buffer replay

Every frame the bridge dispatches is appended to a per-session `RingBuffer` (capacity 500, monotonically increasing `seq`). `GET /api/chat/events?sessionId=...` attaches a live listener and replays entries with `seq > Last-Event-ID`. On overflow (the requested cursor fell behind the oldest retained entry) the route emits an `agent_settled` "resync-required" state frame so the client refetches `GET /api/chat/session`. First-time clients (cursor 0) get still-pending `tool-Question` frames only — answered questions are filtered by `shouldReplaySseEvent`. A 15-second `: heartbeat` comment keeps proxies from closing idle streams.

```mermaid
graph TD
    Browser["Browser web/app"] -->|"fetch /api/*"| Routes["TanStack Start server routes<br/>web/app/src/routes/api"]
    Routes --> Handlers["handlers/*<br/>web/server"]
    Handlers --> Bridge["PrimeBridge singleton"]
    Bridge -->|"create / prompt / steer / abort"| Daemon["Prime daemon process<br/>(pinned prime-agent CLI)"]
    Daemon -->|"worker events"| Bridge
    Bridge -->|"mapAgentConnectionEvent"| Frames["ChatStreamEvent frames"]
    Frames --> RB["RingBuffer per session"]
    Frames -->|"listeners"| NDJSON["POST /api/chat NDJSON stream"]
    RB -->|"replaySince"| SSE["GET /api/chat/events SSE"]
    NDJSON --> Browser
    SSE --> Browser
```

### Enforcing the only-server-imports-engine boundary

The boundary is structural, not just a convention in `AGENTS.md`:

- Only `web/server/package.json` and the launcher `packages/fleet-prime/package.json` declare the pinned engine tarballs (`prime-agent`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-ai` at the `PRIME_AGENT_RUNTIME.json` versions, served from Qredence's R2 mirror).
- `web/app` and `web/design` depend on `@prime-agent/web-server` / `@prime-agent/web-protocol` only; `index.ts` exports handler functions and bridge/config accessors — never engine types beyond what the handlers already re-export as protocol types.
- Anything engine-specific (daemon protocol, session JSONL, `SessionManager`) is contained here; the browser sees only `ChatStreamEvent` and the fleet contract.

## Integration points

- [web-app](packages--web-app) — mounts every handler via `createFileRoute("/api/...")({ server: { handlers } })` in `web/app/src/routes/api/`; declares the route-to-path mapping this package deliberately does not.
- [chat protocol](packages--web-protocol) — `ChatStreamEvent`, `ChatRequestSchema`, `FLEET_ADAPTER_CAPABILITIES`, project/fleet-contract schemas validated with zod on every request.
- [daemon protocol](api--daemon-protocol) — `DaemonClient` requests (`create`, `list`, `kill`, `delete_saved_session`) and `DaemonAgentConnection.attach` from [daemon-runtime](packages--web-server--daemon-runtime).
- [streaming chat](features--streaming-chat) — NDJSON turn stream + SSE replay behavior this package implements.
- [projects and sessions](features--projects-and-sessions) — `ProjectRegistry` and session listing/backing store.
- [managed kernels](features--managed-kernels) — `IpythonKernelProvisioner` readiness gate (`ensureKernelReady`, surfaced by `GET /api/health`).
- [fleet-prime](packages--fleet-prime) — bundles this package's source (esbuild) into the released `dist/web` server and ships the daemon CLI entrypoint the runtime resolves.

## Entry points for modification

- New endpoint: add a handler module under `web/server/src/handlers/`, export it from `web/server/src/index.ts`, and mount it in a route file under `web/app/src/routes/api/`. Wrap the body in `wrapApiHandler`.
- Session behavior changes (forking, prompts, dialogs): start at `web/server/src/prime-bridge.ts`.
- Event/frame changes: `web/server/src/event-mapper.ts` plus the protocol types in `web/protocol/src/chat-protocol.ts`.
- Daemon connectivity or startup: `web/server/src/daemon-runtime.ts`; the pinned runtime itself is described in [daemon protocol](api--daemon-protocol).
- Tests live in `web/server/src/__tests__/` (vitest, deterministic doubles — `setBridgeForTests`, `createInProcessTestAgentConnection`); run from the package root.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/index.ts` | Public barrel: handlers, `PrimeBridge`, config/singleton exports. |
| `web/server/src/prime-bridge.ts` | Central session coordinator and streaming dispatch. |
| `web/server/src/daemon-runtime.ts` | Daemon spawn/probe/attach and catalog operations. |
| `web/server/src/event-mapper.ts` | Daemon events to chat protocol frames. |
| `web/server/src/singleton.ts` | `getBridge()` globalThis-pinned singleton. |
| `web/server/src/prime-config.ts` | Process-wide engine configuration surface. |
| `web/server/src/ring-buffer.ts` | Bounded per-session replay buffer for SSE. |
| `web/server/src/pending-dialogs.ts` | Dialog registry decoupled from SSE connections. |
| `web/server/src/wrap-api-handler.ts` | Uniform error envelopes for all routes. |
| `web/server/src/handlers/` | The 26 HTTP handler modules. |
| `web/server/package.json` | Package manifest; pins the engine tarballs and declares `vitest`/`typecheck` scripts. |
