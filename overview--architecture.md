# Architecture

Active contributors: Zachary BENSALEM, kt, Sebastian Müller

Fleet Prime Agent is three layers: a browser SPA, an adapter server that is the only importer of the Prime Agent runtime, and the pinned engine itself (a daemon plus per-session workers). Between browser and server the contract is HTTP with typed frames defined in `web/protocol/src/chat-protocol.ts`. Between server and engine the contract is the upstream `AgentConnection` seam over the daemon protocol. This page traces both boundaries.

## Layer map

```mermaid
graph TD
    subgraph Browser
        UI[web/app route index.tsx]
        Hooks[lib/pi hooks: use-pi-chat, chat-stream-state]
        Design[web/design components: chat shell, tool cards, panels]
    end
    subgraph ServerProcess [Node process - TanStack Start server]
        Routes[web/app routes/api/** thin wrappers]
        Handlers[web/server handlers/*.ts]
        Bridge[PrimeBridge singleton]
        Mapper[event-mapper.ts pure functions]
        Config[prime-config.ts singletons]
    end
    subgraph Engine [Pinned prime-agent runtime]
        Daemon[prime-agent daemon on unix socket]
        Worker[resident AgentSession worker]
        Kernel[managed IPython kernel]
    end
    UI --> Hooks
    Hooks -->|NDJSON turn POST /api/chat| Routes
    Hooks -->|SSE GET /api/chat/events| Routes
    Routes --> Handlers
    Handlers --> Bridge
    Bridge --> Mapper
    Handlers --> Config
    Bridge -->|DaemonAgentConnection attach| Daemon
    Daemon --> Worker
    Worker --> Kernel
    Worker -->|AgentConnectionEvent stream| Bridge
    Bridge -->|ChatStreamEvent frames| Handlers
```

## The browser boundary

`web/app/src/routes/index.tsx` is the only page route; everything is one workspace shell with a session sidebar, chat panel, and right panels (workspace tree, artifacts, resources, session insights). API access is centralized in two client modules:

- `web/app/src/lib/pi/chat-client.ts` — typed fetch wrappers for every endpoint, with zod schema validation of responses.
- `web/app/src/lib/pi/chat-fetch.ts` — low-level request plumbing and the `ChatRequestError` type.

Two transports carry agent events:

1. **NDJSON turn stream** — `POST /api/chat` returns `application/x-ndjson`, one `ChatStreamEvent` JSON object per line, for the active turn. The `start` frame advertises `adapterCapabilities` (currently `reasoning-summary-v1`).
2. **SSE replay channel** — `GET /api/chat/events?sessionId=` is an `EventSource` for out-of-turn pushes. It replays the per-session ring buffer using `Last-Event-ID`, and emits a `connected` frame that re-advertises capabilities on every (re)connect.

When the ring buffer overflows (capacity 500), the server emits a `state: resync-required` frame and the client rehydrates from `GET /api/chat/session`. The reducer in `web/app/src/lib/pi/chat-stream-state.ts` applies frames idempotently by message/tool identity, and `web/app/src/lib/pi/use-pi-chat.ts` keeps at most one authoritative stream per session: during an active turn the NDJSON stream wins and SSE frames are skipped.

`VITE_FLEET_PI_CHAT_RUNTIME_URL` can point the browser at a remote runtime, which is why every handler is a process-agnostic `Request → Response` function.

## The adapter boundary

`web/server` is the only package allowed to import `prime-agent`. Its responsibilities:

| Module | Role |
| --- | --- |
| `web/server/src/prime-bridge.ts` | `PrimeBridge` class: per-session map, event dispatch to ring buffers + listeners, pending-dialog wiring, kernel readiness gate, presentation persistence, OpenUI prompt state |
| `web/server/src/daemon-runtime.ts` | Connection factory: ensures the pinned daemon is running, validates the protocol identity, attaches `DaemonAgentConnection` with resident lifecycle |
| `web/server/src/event-mapper.ts` | Pure functions `AgentConnectionEvent`/`AgentSessionEvent` → `ChatStreamEvent[]`; tool categorization; error envelopes; RLM tree computation; question normalization |
| `web/server/src/prime-config.ts` | Process-wide config singletons: `AuthStorage`, `ModelRegistry`, per-cwd `SettingsManager`, `DefaultResourceLoader`, `ProjectRegistry` |
| `web/server/src/handlers/*.ts` | 28 route handlers for chat, projects, workspace, providers, settings, health |

Both long-lived singletons (`PrimeBridge`, `PrimeConfig`) are pinned on `globalThis` (`web/server/src/singleton.ts`, `web/server/src/prime-config.ts`) so Vite SSR module restarts during development do not drop live sessions, dialog promises, or NDJSON subscriptions.

### Session lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as web/server handlers
    participant P as PrimeBridge
    participant D as prime-agent daemon
    participant M as Event mapper

    B->>H: POST /api/chat/new {cwd}
    H->>P: createSession(cwd)
    P->>D: ensureFleetDaemonRunning + request create (resident)
    D-->>P: SessionSummary
    P->>D: DaemonAgentConnection.attach(sessionId)
    D-->>P: connection ready
    P-->>H: BridgeSession {sessionId}
    H-->>B: {sessionId}

    B->>H: POST /api/chat {sessionId, message}
    H->>P: prompt(sessionId, message)
    P->>D: connection.prompt
    D-->>P: AgentConnectionEvent stream
    P->>M: mapAgentConnectionEvent(state, event)
    M-->>P: ChatStreamEvent[]
    P->>P: ringBuffer.push + listeners
    P-->>H: frames via addEventListener
    H-->>B: NDJSON frames (delta/tool/done)
```

The daemon socket is shared with the CLI (`defaultDaemonSocketPath()`). Before attaching, `daemon-runtime.ts` probes the socket and only accepts a daemon whose hello reports the exact `DAEMON_PROTOCOL_NAME@DAEMON_PROTOCOL_VERSION` of the pinned runtime; a foreign daemon is refused with a clear error rather than misused.

### Engine sessions vs Fleet projects

Prime Agent owns session transcripts as JSONL under `~/.prime/agent/sessions/` (or a cwd-scoped session dir). Fleet layers a **project registry** on top: `web/server/src/project-registry.ts` persists `~/.prime/agent/fleet-projects.json` mapping opaque `ProjectId`s to canonical paths and session assignments. The browser never sees real paths except as display labels; directory browsing uses expiring 10-minute tokens.

## The runtime pin

The engine is consumed exactly as distributed upstream. `PRIME_AGENT_RUNTIME.json` records the tarball URL and SHA-256; `scripts/check-prime-agent-runtime.mjs` verifies the manifest against `package-lock.json` and `web/pnpm-lock.yaml` and runs first inside `npm run check`. `web/server/src/daemon-runtime.ts` spawns the pinned CLI bundle (`node .../prime-agent/dist/bundle/cli.js --mode daemon --daemon-socket ...`) when no compatible daemon is listening.

## Presentation state

Beyond raw messages, Fleet keeps a per-session **presentation** (`PrimeAgentSessionPresentation` in `web/protocol/src/chat-protocol.ts`): user bash history, RLM child tree, `/refine` refinements, goals, artifact runs, and the controlled reasoning summary. `web/server/src/prime-agent-presentation.ts` persists it next to each transcript as `session-artifacts/<sessionId>/presentation.json` with atomic temp-file writes, and the event mapper rebuilds it from cold transcripts on hydration. Raw `thinking_delta` text is deliberately excluded from every persistence and rendering path; the contract is documented in `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Where things live

- Wire contract and zod schemas: [Web protocol](packages--web-protocol)
- HTTP endpoint reference: [Web API](api--web-api)
- Daemon protocol compatibility rules: [Daemon protocol](api--daemon-protocol)
- Browser state management: [Streaming chat](features--streaming-chat)
- Component layer: [Web design](packages--web-design)
