# Architecture

Fleet Prime is a product and adapter layer over a pinned stock Prime Agent
runtime. The browser communicates with Fleet through typed HTTP, NDJSON, and
SSE. Runtime-specific objects, daemon operations, and executable callbacks
stay in `web/server`, as required by `ARCHITECTURE.md`.

## System shape

```mermaid
graph LR
    Browser["Browser React UI<br/>web/app"] -->|"HTTP / NDJSON / SSE"| Routes["TanStack Start API routes<br/>web/app/src/routes/api"]
    Routes -->|"typed handler delegation"| Server["Fleet server adapter<br/>web/server"]
    Server -->|"AgentConnection / daemon API"| Runtime["Pinned Prime Agent runtime"]
    Server -->|"ChatStreamEvent"| Protocol["Browser-safe protocol<br/>web/protocol"]
    Protocol --> Browser
    Browser -->|"presentation components"| Design["Fleet design system<br/>web/design"]
    Design --> Browser
    Launcher["@qredence/fleet launcher<br/>packages/fleet-web"] -->|"starts"| Runtime
```

`web/app` and `web/design` must not import `prime-agent`,
`@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, or
`@earendil-works/pi-tui`. The executable boundary is checked by
`scripts/check-web-boundaries.mjs`.

## Ownership boundaries

### Browser application

`web/app/src/routes/index.tsx` mounts the chat workspace at `/`.
`web/app/src/routes/__root.tsx` creates the document shell, React Query
provider, motion runtime, toaster, and not-found page. Files under
`web/app/src/routes/api/` are server-only route wrappers; browser feature code
uses `web/app/src/lib/pi/chat-client.ts` and `web/app/src/lib/pi/chat-fetch.ts`
instead of runtime imports.

### Server adapter

`web/server/src/prime-bridge.ts` owns live session coordination, connection
listeners, stream dispatch, dialogs, forks, and Fleet presentation sidecars.
`web/server/src/daemon-runtime.ts` starts or attaches to the local daemon and
creates the supported connection. `web/server/src/event-mapper.ts` converts
upstream events into protocol frames and sanitizes fields at the browser
boundary.

### Protocol

`web/protocol/src/chat-protocol.ts` and
`web/protocol/src/fleet-contract.ts` define the wire vocabulary.
`web/protocol/src/schemas/` contains the request and response schemas. The
protocol package is shared by the server and browser so that those layers do
not recreate event shapes independently.

### Presentation

`web/design/src/components/product/fleet-pi/` contains the Fleet workspace
surface. It renders chat, the session sidebar, right panels, settings, tool
cards, and OpenUI artifacts. It consumes protocol projections and callbacks;
it does not own Prime Agent lifecycle semantics.

### Distribution

`packages/fleet-web/bin/fleet-prime.mjs` resolves the installed runtime and
bundled web launcher. `packages/fleet-web/package.json` exposes the
`fleet-agent` and `fleet-prime` commands. The release pin is defined only by
`PRIME_AGENT_RUNTIME.json` and synchronized package references.

## Request and event flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as API route
    participant H as web/server handler
    participant P as PrimeBridge
    participant D as Prime daemon
    B->>R: HTTP request or EventSource connection
    R->>H: dispatch method to handle* function
    H->>P: resolve session and validate input
    P->>D: create, resume, prompt, steer, abort, or catalog request
    D-->>P: upstream connection events
    P-->>H: mapped ChatStreamEvent frames
    H-->>B: NDJSON response or SSE event
    B->>B: reduce frames into chat and panel state
```

An active `POST /api/chat` response is authoritative for the submitted turn.
`GET /api/chat/events` carries out-of-turn updates, pending interactions,
presentation changes, and replay. `web/server/src/ring-buffer.ts` bounds
replay; `web/server/src/sse-replay.ts` filters frames that should be replayed.
If a cursor is too old, the server sends a resync state and the browser
rehydrates the session.

## Session and presentation ownership

Prime Agent owns the runtime session, transcript, provider state, queue, and
daemon worker. Fleet owns project registration, live bridge state, pending
dialogs, bounded replay, and validated presentation sidecars. The general
presentation record is persisted by
`web/server/src/prime-agent-presentation.ts`; plan cards use
`web/server/src/managed-plan-presentations.ts`.

Presentation state is not a second transcript. It is joined to hydrated
messages by the browser. Raw detailed model reasoning is not emitted as a
normal message part, copied, exported, or used as an assistant-text fallback.
The mapper emits only controlled, typed lifecycle summaries. The privacy and
compatibility rules are detailed in `docs/reference/adapter-contract.md`.

## Runtime pin

`PRIME_AGENT_RUNTIME.json` records the Prime Agent tarball and SHA-256. Direct
references in `web/server/package.json`,
`packages/fleet-web/package.json`, `pnpm-workspace.yaml`, and
`pnpm-lock.yaml` must stay aligned. The runtime check in
`scripts/check-prime-agent-runtime.mjs` enforces this relationship.

## Further reading

- [Getting started](overview--getting-started) covers the supported local commands.
- [Packages](packages) maps code ownership.
- [Streaming chat](features--streaming-chat) explains the two transports.
- [The adapter contract](api) links to endpoint and compatibility
  details.
