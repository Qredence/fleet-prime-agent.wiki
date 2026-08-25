# Architecture

Fleet Prime Agent is a layered system: a browser UI talks HTTP to a Node server, which drives the engine's `AgentSession` in-process. A parallel terminal path (TUI and daemon) reaches the same session runtime through `AgentConnection`. This page maps the layers and the seams between them.

## Bird's-eye view

```mermaid
graph TD
    subgraph Browser["Browser (web/app + web/design)"]
        Routes["TanStack Start routes"]
        Chat["use-pi-chat hooks"]
    end
    subgraph Server["web/server (Node)"]
        Handlers["HTTP handlers"]
        Bridge["PrimeBridge singleton"]
        Mapper["event-mapper"]
    end
    subgraph Engine["packages/coding-agent"]
        Session["AgentSession"]
        Tools["Tools: IPython, bash, edit..."]
        Kernel["IPython kernel (Python)"]
        SM["SessionManager (JSONL)"]
    end
    Routes -->|"NDJSON POST / SSE GET"| Handlers
    Handlers --> Bridge
    Bridge -->|"createAgentSession()"| Session
    Session --> Tools
    Tools --> Kernel
    Session --> SM
    Mapper -->|"AgentSessionEvent → ChatStreamEvent[]"| Handlers
```

## Layers

### 1. Browser: `web/app` + `web/design`

`web/app/src/routes/` defines TanStack Start pages and `/api/*` route handlers that delegate to `web/server`. Client state lives in `web/app/src/lib/pi/`: `use-pi-chat.ts` manages the turn loop over NDJSON, one `EventSource` per session carries out-of-turn pushes, and `chat-stream-state.ts` reduces `ChatStreamEvent` frames into message state.

`web/design` is the component library: shadcn primitives, the chat shell under `src/components/fleet-pi/`, tool cards under `src/components/agents/tools/`, and OpenUI generative components under `src/components/openui/`. Browser packages import only `@prime-agent/web-protocol` types, never engine code.

### 2. Protocol: `web/protocol`

The contract between browser and server: `ChatStreamEvent`, request/response schemas (Zod), provider catalog, plan-presentation contracts (`fleet-contract.ts`). Both sides validate against it; `event-mapper.ts` output is typed as protocol events.

### 3. Server adapter: `web/server`

Handlers in `src/handlers/` are process-agnostic `Request → Response` functions; `web/app/src/routes/api/*` are thin wrappers around them. The core is `PrimeBridge` (`src/prime-bridge.ts`): one instance per process (enforced by `singleton.ts`) holding sessions, 500-frame ring buffers per session for SSE replay, pending-dialog promises with 60s timeout, and kernel readiness.

`src/event-mapper.ts` translates engine `AgentSessionEvent`s into protocol events. Tool names become PascalCase frame types (`tool-IPython`, `tool-Bash`, `tool-Edit`). Presentation state (plans, artifacts) persists via `managed-plan-presentations.ts` and `prime-agent-presentation.ts`.

### 4. Engine: `packages/coding-agent`

The vendored Prime Agent release. `createAgentSession({cwd})` builds an `AgentSession` from `src/core/agent-session.ts`, wiring tools (`src/core/tools/`), skills, extensions, MCP clients, and the model registry. Sessions persist as JSONL transcripts through `SessionManager` (`src/core/session-manager.ts`). The IPython subsystem (`src/core/kernel/`) boots a Jupyter kernel in worker processes.

### 5. Python runtime: `prime-agent-runtime/`

Kernel-side shim (`src/rlm/harness.py`, `skill.py`, `mcp.py`) that lets recursive subagents execute inside the Jupyter kernel. Installed into the kernel venv by `scripts/setup-kernel-venv.sh`.

## Two front doors, one runtime

```mermaid
graph LR
    TUI["TUI (packages/tui)"] -->|"in-process"| AC["AgentConnection seam"]
    Daemon["Daemon (modes/daemon)"] -->|"RPC socket"| AC
    WebSrv["web/server PrimeBridge"] -->|"createAgentSession in-process"| Runtime["AgentSession runtime"]
    AC --> Runtime
```

Terminal clients reach the runtime through `AgentConnection` (see `CONTEXT.md` for the connection-seam language). The web path skips the daemon and binds sessions directly in-process; the ARCHITECTURE doc lists this as a known gap ("No daemon-backed attach").

## Data flow of a turn

1. Browser POSTs user text to `/api/chat`; handler calls `session.prompt(...)`.
2. Engine streams `AgentSessionEvent`s; `event-mapper.ts` converts each to zero or more `ChatStreamEvent` frames.
3. Frames go back over the POST response as NDJSON and land in the session ring buffer.
4. Browser reducer applies frames to message state; tool parts render as cards.
5. Out-of-turn events (questions from `confirm/select/input` dialogs, status) arrive via SSE with ring-buffer replay using `Last-Event-ID`.
6. Transcript writes happen engine-side to JSONL; resume re-reads them via `SessionManager`.

## Cross-cutting systems

- **Providers and models**: `packages/ai` normalizes ~20 providers behind streaming interfaces; `ModelRegistry` (`src/core/model-registry.ts`) aggregates catalogs including custom OpenAI-compatible endpoints.
- **Skills**: markdown files with executable blocks loaded by `src/core/skills.ts`.
- **Extensions**: JS modules hooking the agent loop, loaded by `src/core/extensions/loader.ts`.
- **MCP**: client integration under `src/core/mcp/`.
- **Refinement**: `/refine` self-improvement workflow under `src/core/refinement/`.

Details live on the package pages: [packages](packages).

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/ARCHITECTURE.md` | Authoritative web-stack architecture doc |
| `web/server/src/prime-bridge.ts` | Session bridge singleton, ring buffers, dialogs |
| `web/server/src/event-mapper.ts` | Pure event translation layer |
| `web/protocol/src/chat-protocol.ts` | Wire contract shared by browser and server |
| `packages/coding-agent/src/core/agent-session.ts` | Engine session orchestration |
| `packages/agent/src/agent-loop.ts` | Core LLM agentic loop |
| `CONTEXT.md` | Connection-seam language rules |

## Related pages

- [Web app](packages--web-app), [Web server](packages--web-server) — layer details
- [Streaming chat](features--streaming-chat) — the wire protocol in depth
- [Daemon](packages--coding-agent--daemon) — the RPC alternative path
