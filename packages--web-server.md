# Web server

Active contributors: Zachary BENSALEM

`@prime-agent/web-server` (`web/server`) is the single adapter layer between
the Fleet web UI and the pinned Prime Agent runtime. It is the only package in
the repo allowed to import `prime-agent`; `web/app` and `web/design` never do.
The package exposes plain `Request → Response` handler functions that
`web/app` mounts under its TanStack Start `/api` routes, plus the
`PrimeBridge` session coordinator those handlers delegate to.

## Purpose

- Translate the browser's HTTP surface (NDJSON turn stream + SSE replay) into
  calls on the upstream `AgentConnection` seam, and back into
  `ChatStreamEvent` wire frames.
- Own all runtime integration with the pinned `prime-agent` package: daemon
  probing/spawning, session attach/resume/fork, provider auth and settings,
  slash-command parity.
- Keep Fleet-only concerns out of the engine: session presentation sidecars,
  project registry, pending dialogs, ring buffers, managed attachments, OpenUI
  prompt state.

The wire contract itself lives in [web-protocol](packages--web-protocol)
(`@prime-agent/web-protocol`); endpoint semantics are documented in the
[web API reference](api--web-api).

## Directory layout

```text
web/server/
├── package.json            # deps: prime-agent + pi-agent-core + pi-ai tarballs (pinned), web-protocol, zod
└── src/
    ├── index.ts            # public exports: all handlers, PrimeBridge, getPrimeConfig, getBridge
    ├── prime-bridge.ts     # PrimeBridge: session registry + event dispatch (see prime-bridge.md)
    ├── event-mapper.ts     # pure AgentConnectionEvent → ChatStreamEvent mapping (see event-mapper.md)
    ├── daemon-runtime.ts   # daemon probe/spawn/attach + connection factory (see daemon-runtime.md)
    ├── singleton.ts        # globalThis-pinned getBridge() + test seams
    ├── prime-config.ts     # globalThis-pinned PrimeConfig: AuthStorage, ModelRegistry, SettingsManager, ProjectRegistry
    ├── wrap-api-handler.ts # wrapApiHandler + safeErrorMessage (redacts local paths from API errors)
    ├── pending-dialogs.ts  # PendingDialogRegistry (confirm/select/input/questions, 60s timeout)
    ├── ring-buffer.ts      # seq-numbered frame buffer (capacity 500) for SSE replay
    ├── sse-replay.ts       # replay filtering for first-time SSE clients + legacy frame unwrap
    ├── session-list.ts     # normalizeSessionListRow across SessionInfo/SessionSummary shapes
    ├── session-commands.ts # /compact /refine /goal /autonomous parsing + result text
    ├── project-registry.ts # fleet-projects.json, session assignments, directory tokens
    ├── project-request.ts  # ?projectId= → canonical cwd resolution
    ├── prime-agent-presentation.ts      # presentation.json load/write, stablePresentationId, upsertArtifact
    ├── managed-plan-presentations.ts    # plan presentation sidecar (session-plan-presentations/)
    ├── managed-attachments.ts           # session-attachments/ store, 25 MiB/file + 100 MiB/turn caps
    ├── custom-provider-store.ts         # models.json read/upsert for custom + OCC providers
    ├── prime-provider-env-map.ts        # builtin provider → env var hint mirror
    ├── workspace-root.ts                # repo-root resolution (PRIME_AGENT_WORKSPACE_ROOT or nearest .git)
    ├── workspace-paths.ts               # path containment for workspace reads
    ├── workspace-tree.ts / workspace-file.ts / workspace-browse.ts
    ├── connection-runtime.ts            # test shim: AgentSessionRuntime host for a live AgentSession
    ├── in-process-test-connection.ts    # explicit test-only InProcessAgentConnection factory
    ├── handlers/                        # 26 handler modules (see http-handlers.md)
    └── __tests__/                       # 25 vitest suites
```

## Key abstractions

| Name | File path | Description |
| --- | --- | --- |
| `PrimeBridge` | `web/server/src/prime-bridge.ts` | Session registry, frame dispatch, dialog wiring, kernel gate, presentation persistence |
| `BridgeSession` | `web/server/src/prime-bridge.ts` | Per-session record: connection, mapper state, UI context, OpenUI prompt state |
| `getBridge()` | `web/server/src/singleton.ts` | `globalThis`-pinned singleton so Vite SSR HMR restarts do not drop live sessions |
| `getPrimeConfig()` | `web/server/src/prime-config.ts` | Process-wide config seam: auth, models, settings, resource loaders, project registry |
| `mapAgentConnectionEvent` | `web/server/src/event-mapper.ts` | Pure mapper from `AgentConnectionEvent` to zero-or-more `ChatStreamEvent` frames |
| `createDaemonWebAgentConnection` | `web/server/src/daemon-runtime.ts` | Production connection factory over the shared Prime daemon |
| `PendingDialogRegistry` | `web/server/src/pending-dialogs.ts` | Dialog promises decoupled from any SSE connection lifetime |
| `RingBuffer` | `web/server/src/ring-buffer.ts` | Seq-numbered frame buffer backing `Last-Event-ID` replay |
| `ProjectRegistry` | `web/server/src/project-registry.ts` | Multi-project store (`fleet-projects.json`) with session assignment and browse tokens |
| `wrapApiHandler` | `web/server/src/wrap-api-handler.ts` | Error-to-JSON wrapper; `safeErrorMessage` redacts local filesystem paths |

Detailed pages: [PrimeBridge](packages--web-server--prime-bridge), [event mapper](packages--web-server--event-mapper),
[daemon runtime](packages--web-server--daemon-runtime), [HTTP handlers](packages--web-server--http-handlers).

## How it works

Every browser request enters through a thin route in `web/app` that forwards
to one of this package's handler functions. Handlers obtain the singleton
bridge (or config) and translate to/from the `AgentConnection` seam. The
daemon remains the sole writer of session transcripts; the bridge is a
headless client of the connection.

```mermaid
sequenceDiagram
    participant B as Browser (web/app)
    participant H as Handler (handlers/*.ts)
    participant Br as PrimeBridge (singleton)
    participant M as event-mapper
    participant D as Prime daemon (DaemonAgentConnection)

    B->>H: POST /api/chat {sessionId, message}
    H->>Br: getSession/resumeSessionById
    H->>Br: prompt(sessionId, text)
    Br->>D: connection.promptAndWait
    D-->>Br: AgentConnectionEvent stream
    Br->>M: mapAgentConnectionEvent(state, event)
    M-->>Br: ChatStreamEvent[]
    Br->>Br: ring buffer push + listener dispatch
    Br-->>H: frames via addEventListener
    H-->>B: NDJSON frames (start/delta/tool/done)
    B->>H: GET /api/chat/events (SSE)
    H->>Br: replaySince + addEventListener
    H-->>B: SSE frames with seq ids
```

Two singletons are pinned on `globalThis` — the bridge
(`web/server/src/singleton.ts`) and the prime config
(`web/server/src/prime-config.ts`) — so Vite SSR full-module restarts during
HMR do not destroy active sessions, open dialog promises, NDJSON
subscriptions, or auth caches. In production the modules never reload, making
the pinning a no-op.

Handler convention: each export is a process-agnostic
`(request: Request) => Promise<Response>` function wrapped in
`wrapApiHandler`, which converts thrown errors to JSON
`{ message }` responses and preserves numeric `status` fields in the 4xx/5xx
range. `safeErrorMessage` scrubs absolute paths before a message reaches the
browser. There is no HTTP framework and no React anywhere in the package.

### Turn and replay channels

- `POST /api/chat` streams one turn as NDJSON `ChatStreamEvent` frames. The
  first `start` frame advertises `FLEET_ADAPTER_CAPABILITIES`
  (`reasoning-summary-v1`); the stream closes on the first terminal `done`
  or `error` frame. Backend session commands (`/compact`, `/refine`, `/goal`,
  `/autonomous`) get a synthetic request-scoped `done` frame instead of
  relaying live frames.
- `GET /api/chat/events?sessionId=` is the SSE channel for out-of-turn pushes.
  The POST `start` frame is never ring-buffered, so the SSE `connected` frame
  re-advertises capabilities. Clients reconnect with `Last-Event-ID`; replay
  from cursor 0 only re-emits `tool-Question` frames that are still pending.
  Buffer overflow emits `state: resync-required` so the client refetches
  `/api/chat/session`.

Browser-side consumption of these frames is covered in
[streaming chat](features--streaming-chat); daemon protocol
compatibility in [daemon protocol](api--daemon-protocol).

## Integration points

| Neighbor | Relation |
| --- | --- |
| [web app](packages--web-app) | Mounts every handler export as a `/api` route; never imports `prime-agent` itself |
| [web protocol](packages--web-protocol) | All wire types (`ChatStreamEvent`, `ChatMessage`, `FleetErrorEnvelope`, presentation types) plus zod request schemas |
| `prime-agent` (pinned tarball) | Engine imports: `AgentConnection`, `DaemonAgentConnection`, `DaemonClient`, `SessionManager`, `AuthStorage`, `ModelRegistry`, `SettingsManager`, `DefaultResourceLoader`, `IpythonKernelProvisioner` |
| [fleet-prime launcher](packages--fleet-prime) | Packs this bundle into the production release served by `scripts/prime-agent-web-launcher.mjs` |
| Adapter contract v1 | `web/docs/architecture/fleet-adapter-contract-v1.md` pins the audited baseline, event mapping ledger, and reasoning privacy policy |
| Runtime pin | `PRIME_AGENT_RUNTIME.json` — the tarball URL and SHA-256 must match this package's dependencies |
| Filesystem sidecars | `~/.prime/agent/fleet-projects.json`, plus per-session-store `session-artifacts/`, `session-attachments/`, `session-plan-presentations/` directories next to the transcript |

## Entry points for modification

- **New endpoint:** add a handler under `web/server/src/handlers/`, export it
  from `web/server/src/index.ts`, and mount a thin route in `web/app`
  (see [web app routes](packages--web-app)). Validate request bodies with the
  zod schemas in web-protocol.
- **New upstream event:** extend `mapAgentConnectionEvent` /
  `mapSessionSpecificEvent` in [event-mapper](packages--web-server--event-mapper); the mapper is
  pure and fully covered by `web/server/src/__tests__/event-mapper.test.ts`.
- **New presentation field:** add the type and zod schema in web-protocol,
  emit it through `emitPresentation` in the mapper, and persistence follows
  automatically via `#persistPresentation` in the bridge.
- **Runtime upgrade:** update `PRIME_AGENT_RUNTIME.json` and the tarball URLs
  in `web/server/package.json`, then run `npm run check` and the parity
  suites (`daemon-runtime.test.ts`, `prime-bridge.test.ts`,
  `event-mapper.test.ts`, `fleet-contract.test.ts`). Engine behavior changes
  belong upstream, never patched here.
- **Test doubles:** bridge tests inject `connectionFactory` /
  `sessionLister` options or `setBridgeForTests`; the explicit in-process
  adapter lives in `web/server/src/in-process-test-connection.ts`. Tests use
  no real provider APIs or keys.

## Key source files

| File | Notes |
| --- | --- |
| `web/server/package.json` | Pinned `prime-agent` 0.8.1 tarball deps, vitest typecheck/test scripts |
| `web/server/src/index.ts` | Public export surface (handlers + bridge + config) |
| `web/server/src/prime-bridge.ts` | 1403 lines; see [prime-bridge](packages--web-server--prime-bridge) |
| `web/server/src/event-mapper.ts` | 1862 lines; see [event-mapper](packages--web-server--event-mapper) |
| `web/server/src/daemon-runtime.ts` | 415 lines; see [daemon-runtime](packages--web-server--daemon-runtime) |
| `web/server/src/singleton.ts` | Bridge singleton pinned on `globalThis` |
| `web/server/src/prime-config.ts` | Process-wide config singletons |
| `web/server/src/handlers/chat.ts` | NDJSON turn stream; see [http-handlers](packages--web-server--http-handlers) |
| `web/server/src/handlers/chat-events.ts` | SSE replay endpoint |
| `web/docs/architecture/fleet-adapter-contract-v1.md` | Audited adapter contract |

See also: [system architecture](overview--architecture),
[glossary](overview--glossary).
