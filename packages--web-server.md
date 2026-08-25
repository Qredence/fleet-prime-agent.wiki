# Web server

Active contributors: Zachary BENSALEM

## Purpose

`web/server` (`@prime-agent/web-server`) is the HTTP adapter between the Qredence web UI and the vendored Prime Agent engine under `packages/`. It is the ONLY web package allowed to import engine code (`@earendil-works/pi-agent-core`, `@earendil-works/pi-ai`, `@earendil-works/pi-coding-agent`). Everything it exposes outward is either plain `Request` -> `Response` functions or types from `@prime-agent/web-protocol`.

Its responsibilities:

- Own live `AgentSession`s (one process-wide `PrimeBridge` singleton) and translate engine `AgentSessionEvent`s into wire-safe `ChatStreamEvent` frames.
- Serve the NDJSON turn stream (`POST /api/chat`), the SSE replay channel (`GET /api/chat/events`), and the surrounding REST surface (projects, workspace, providers, settings, resources, commands, attachments, plans).
- Decouple agent dialogs (`confirm`/`select`/`input`) from any particular browser tab via `PendingDialogRegistry`.
- Persist Fleet-owned sidecars next to engine session files: attachments, plan presentations, and the Prime Agent session presentation.

The adapter contract lives in `web/docs/architecture/fleet-adapter-contract-v1.md`: `web/server` may consume only the audited engine exports — `createAgentSession` (via `createAgentSessionServices`/`createAgentSessionFromServices`), `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, and `SessionManager` (plus the configuration surface `AuthStorage`, `ModelRegistry`, `SettingsManager`, `DefaultResourceLoader`). Any upstream sync that changes those exports MUST update `web/server` in the same PR; `npm run check` runs `check:upstream` first and fails on vendored drift. Capability negotiation is versioned by `FLEET_ADAPTER_CAPABILITIES` (`protocolVersion: 1`, `schemaRevision: 1`, feature `reasoning-summary-v1`) from `@prime-agent/web-protocol/chat-protocol`.

## Directory layout

```
web/server/
├── package.json              # @prime-agent/web-server; link:-deps on @earendil-works/*
├── vitest.config.ts
└── src/
    ├── index.ts               # Public barrel: all handler exports + PrimeBridge/getPrimeConfig
    ├── singleton.ts           # getBridge(): globalThis-pinned PrimeBridge (HMR-safe)
    ├── prime-config.ts        # getPrimeConfig(): auth/models/settings/loaders/projects seam
    ├── prime-bridge.ts        # Session coordinator (see below)
    ├── event-mapper.ts        # Pure AgentSessionEvent -> ChatStreamEvent[] translator
    ├── ring-buffer.ts         # Per-session replay buffer with monotonic seq
    ├── sse-replay.ts          # Replay filter for still-pending questions
    ├── pending-dialogs.ts     # Dialog promises with 60s timeout
    ├── wrap-api-handler.ts    # Error -> Response.json({message}, status)
    ├── managed-attachments.ts # Upload storage/validation (25 MiB / 100 MiB limits)
    ├── managed-plan-presentations.ts  # Plan-mode sidecar store + fork copy
    ├── prime-agent-presentation.ts    # presentation.json sidecar (atomic writes)
    ├── custom-provider-store.ts       # models.json custom-provider CRUD
    ├── prime-provider-env-map.ts      # Mirrored pi-ai env-var map for UI hints
    ├── project-registry.ts    # fleet-projects.json registry + directory tokens
    ├── project-request.ts     # projectId query param -> canonical cwd
    ├── session-commands.ts    # /compact /refine /goal /autonomous parsing
    ├── workspace-root.ts      # Default workspace root resolution (.git walk-up)
    ├── workspace-paths.ts     # Path containment (symlink-safe realpath checks)
    ├── workspace-{browse,file,tree}.ts
    ├── handlers/              # One file per endpoint (28 handlers)
    └── __tests__/             # 22 test files (~3,550 lines)
```

## Key abstractions

### `PrimeBridge` (`web/server/src/prime-bridge.ts`)

Process-wide session coordinator. Owns:

- `#sessions: Map<string, BridgeSession>` — live sessions keyed by the engine session id. A `BridgeSession` carries `sessionId`, `projectId`, `cwd`, `sessionPath`, the `AgentSession`, the per-session OpenUI prompt state, the mapper state (`event-mapper.ts`), the `WebUIContext`, and an unsubscribe function.
- `#ringBuffers: Map<string, RingBuffer>` — 500-frame capacity per session (pre-created at registration so SSE can attach safely).
- `PendingDialogRegistry` — 60s timeout per dialog; cancellation emits a `tool-Question` frame with `state: "output-error"` and rejects the agent-side await.
- Kernel readiness gate — `ensureKernelReady(cwd)` races `IpythonKernelProvisioner.ensure()` against a 30s timeout, memoized per resolved cwd. `createSession` fires it in the background (cold venv boot takes ~30s; users must not wait behind it); failures surface on first IPython tool use and are reported by `/api/health`.
- Presentation write serialization — `#presentationWrites` chains writes per session and `#presentationGenerations` invalidates queued writes after delete/fork.

The `WebUIContext` class implements the engine's `ExtensionUIContext`: `select`/`confirm`/`input` open registry entries that emit `tool-Question` signal frames (`state: "input-streaming"`), terminal-only widgets are no-ops, and `custom`/`theme` throw explicit "not available in the web interface" errors.

### `getBridge()` / `getPrimeConfig()` singletons

Both are pinned on `globalThis` (`__primeBridge`, `__primeConfig`) so Vite SSR full-module restarts do not wipe live sessions, open dialog promises, or cached auth/model registries mid-request. `getPrimeConfig()` recreates itself when a stale pre-upgrade singleton lacks newer methods, resolving the default cwd through `resolveDefaultWorkspaceRoot` (`PRIME_AGENT_WORKSPACE_ROOT` env override, else nearest `.git` ancestor).

### `RingBuffer` (`web/server/src/ring-buffer.ts)

Assigns monotonically increasing `seq` starting at 1, evicts oldest beyond capacity. `replaySince(lastEventId)` returns entries with `seq > lastEventId`; when `lastEventId` is behind the oldest retained entry minus one, it reports `overflowed: true` so the caller can force a client refetch.

### `wrapApiHandler` (`web/server/src/wrap-api-handler.ts`)

Every handler wraps its body: thrown errors become `Response.json({ message }, { status })`, where status comes from `error.status` when it is a number in 400–599, else 500.

## How it works

### Session lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as Handlers (web/server/src/handlers)
    participant PB as PrimeBridge (singleton)
    participant S as AgentSession (engine)
    participant M as event-mapper
    participant RB as RingBuffer (500/session)
    participant D as PendingDialogRegistry

    B->>H: POST /api/chat/new
    H->>PB: createSession({cwd, projectId})
    PB->>S: createAgentSessionServices + FromServices
    PB->>PB: materializeSessionFile + flushNow (durable header now)
    PB->>S: bindExtensions(WebUIContext)
    PB->>M: createEventMapperState(seed presentation from sidecar/transcript)
    S-->>PB: subscribe(AgentSessionEvent)
    PB->>RB: pre-create buffer
    H-->>B: {session, messages, presentation}

    B->>H: POST /api/chat (NDJSON stream)
    H->>PB: prompt(sessionId, text)
    PB->>S: session.prompt(...queueIfBusy, resumeIfIdle)
    S-->>M: AgentSessionEvent
    M-->>PB: ChatStreamEvent[]
    PB->>RB: push(frame) + notify listeners
    PB-->>H: listener callback
    H-->>B: NDJSON frame (close on done/error)

    B->>H: GET /api/chat/events (SSE)
    H->>RB: replaySince(Last-Event-ID)
    RB-->>B: missed frames (or resync-required on overflow)
    S-->>D: confirm/select/input
    D-->>B: tool-Question frame (60s timeout)
    B->>H: POST /api/chat/question
    H->>D: answerDialog(toolCallId, answer)
```

Key behaviors:

- **Durability**: the engine defers transcript writes until the first assistant message; the bridge calls `sessionManager.flushNow()` right after creation so `GET /api/chat/sessions` and cross-restart resume find the header immediately.
- **Resume** (`resumeSessionById`/`resumeSessionByPath`) reuses a live session when present, otherwise opens the JSONL via `SessionManager.openAsync` and re-registers it through the same `#registerSession` path as create/fork.
- **Fork** (`forkSession`) computes the branch on a *side* `SessionManager` opened over the same file because `createBranchedSession` re-ids its manager in place; the source keeps running. Forks carry model, thinking level, service tier, OpenUI mode, and copied plan presentations (ids rewritten `${forkId}-mN`). `forkSessionIntoProject` does the same across registered projects via `SessionManager.forkFrom`.
- **Delete** cancels dialogs, aborts the run, removes the attachment dir, plan-presentation dir, JSONL, artifact dir, and unassigns the project.
- **Backend session commands**: `POST /api/chat` bodies matching `/compact`, `/refine`, `/goal`, `/autonomous` (`web/server/src/session-commands.ts`) are executed by the engine; the handler suppresses live turn frames on the POST response and emits a synthetic `done` with human-readable result text after `waitForSessionInputIdle()`.

### Event-mapper translation rules (`web/server/src/event-mapper.ts`)

Pure function pair: `mapAgentSessionEvent(state, event)` maps one engine event to zero-or-more frames using per-session `EventMapperState` (run id, current message id/text/images, tool parts upserted by `toolCallId`, reasoning steps, Fleet presentation). All session-local state lives in `state`; there is no I/O.

Naming: `toPascalCase` splits on `_`/`-`/spaces, special-cases `ipython` -> `IPython`, upper-cases short all-lowercase words (`mcp` -> `MCP`), producing part types like `tool-Bash`, `tool-ReadFile`, `tool-IPython`; the internal `thinking` tool becomes `tool-Thinking`.

Core loop mappings:

| Engine event | Frames emitted |
|---|---|
| `agent_start` | `state {name:"agent_start"}` + `reasoning` phase `waiting` |
| `turn_start` / `turn_end` | `state` + `reasoning` phase `context` |
| `message_start` (user) | `message` frame |
| `text_delta` | `delta {text, messageId}` + `reasoning` phase `responding` |
| `thinking_delta` | `reasoning` phase `planning` only — raw thought text is never forwarded (contract invariant) |
| `done` / `message_end` (assistant) | Appends the authoritative final text if the delta suffix does not already end with it (append-not-replace preserves multi-message runs); captures final images |
| `tool_execution_start`/`update` | `tool` part `state:"input-streaming"` (update adds partial `result`) |
| `tool_execution_end` | `tool` part `state:"output-available"` or `"output-error"` |
| `agent_end` | `reasoning complete` + `state {name:"agent_settled"}` + `done {runId, message, sessionId}` |

Example: a Bash call streams as three `tool` frames for one `toolCallId` —

```json
{"type":"tool","part":{"type":"tool-Bash","toolCallId":"call_1","state":"input-streaming","input":{"command":"ls"}}}
{"type":"tool","part":{"type":"tool-Bash","toolCallId":"call_1","state":"input-streaming","input":{},"result":"..." }}
{"type":"tool","part":{"type":"tool-Bash","toolCallId":"call_1","state":"output-available","output":"...","result":"..."}}
```

Session-specific mappings extend the same state machine: `compaction_start/end` -> `compaction` frames (+ `reasoning recovering`), `auto_retry_*` -> `retry`, `session_action_update` -> `queue {steering, followUp}`, `auth_stale` -> terminal `error` with re-login guidance, `ipython_sent_agent_message` -> status note, and `session_info_changed`/`thinking_level_changed`/`service_tier_changed`/`rlm_child_update`/`recap_update`/`goal_update`/`bash_start|output|end`/`refine_complete|failed` -> revision-incrementing `presentation` frames whose payloads also land in `artifactRuns`. Unknown future events are silently ignored (the caller's exhaustive switch acts as a compile-time tripwire). `withOAuthBindingGuidance` rewrites upstream 0.8.0 MCP OAuth binding errors into actionable re-login text.

Cold hydration (`toChatMessagesFromAgentMessages`) assigns positional ids `${sessionId}-m${index}` and joins persisted `toolResult` messages back to their calls by reverse-scanning for the matching `toolCallId`, setting `output-available`/`output-error`; orphan results become standalone assistant messages and unknown roles hydrate as empty assistant messages instead of throwing.

### Handler inventory

Turn and session lifecycle:

| Handler | Behavior |
|---|---|
| `handlers/chat.ts` | `POST /api/chat`. Validates `ChatRequestSchema`, resolves session (live or cold resume), validates attachments (400/413), splits image uploads (base64 `images`) from text/context attachments (appended as `<attachment>` blocks), applies model + thinking level, writes the `start` frame with `adapterCapabilities`, streams NDJSON via a bridge listener, closes on `done`/`error`. `chooseChatStartId` lets only a queued steer/follow-up continue the active bubble. |
| `handlers/chat-new.ts` | Creates a session under the resolved project, backgrounds `ensureKernelReady`, returns `{session, messages: [], presentation}`. |
| `handlers/chat-resume.ts` / `chat-session.ts` | Return `{session, messages, planPresentations, presentation}` for eager client hydration. |
| `handlers/chat-abort.ts` | Aborts the run; cancels all pending dialogs (`user-abort`). |
| `handlers/chat-question.ts` | Answers a pending dialog; 404 distinguishes "already answered" from unknown id. |
| `handlers/chat-sessions.ts` / `chat-session-mutations.ts` | List (optional `projectId` filter), rename, delete. |
| `handlers/chat-events.ts` | See SSE replay below. |

Commands, settings, resources:

| Handler | Behavior |
|---|---|
| `handlers/chat-command.ts` | TUI-parity slash surface: `session`, `name`, `context`, `system-prompt`, `export` (HTML/JSONL), `reload`, `tree`, `fork`, `clone`. |
| `handlers/chat-commands.ts` | Lists builtin commands plus skill/prompt/extension commands from the resource loader. |
| `handlers/chat-settings.ts` | Effective vs project settings + `updateImpact` flags. |
| `handlers/chat-resources.ts` | Packages, skills, prompts, extensions, themes, agents files with loader diagnostics. |
| `handlers/chat-plan-presentation.ts` | Upserts a durable plan record, associating the client's run-scoped id with the hydrated `${sessionId}-mN` id (client-id match, else first-write fallback to the last assistant message; 409 when neither exists). |

Providers and models:

| Handler | Behavior |
|---|---|
| `handlers/chat-providers.ts` | Merges built-in `pi-ai` providers with `models.json` customs; env hints from `prime-provider-env-map.ts` (+ Anthropic/Bedrock extras); OAuth capability fields. POST/DELETE write credentials and trigger `reloadAuth`. |
| `handlers/chat-providers-oauth.ts` | Interactive login sessions (16-min TTL): device-code polling (GitHub Copilot) or pasted redirect (Anthropic/Codex). |
| `handlers/chat-models.ts` | `scope=enabled` filters by configured auth then `enabledModels` patterns via `isModelPatternEnabled`; reports supported thinking levels. |
| `handlers/chat-models-discover.ts` | Fetches `<baseUrl>/v1/models` with the stored bearer key (10s timeout) and persists discovered ids. |

Projects and workspace:

| Handler | Behavior |
|---|---|
| `handlers/projects.ts` | List/create/rename/unregister projects, directory browsing via 10-minute tokens, fork-session-into-project. Titles pass through `redactSessionLabelSecrets`. |
| `handlers/workspace-{browse,file,tree}.ts` | Directory picker (unconstrained, for choosing a new root), contained file reads (1 MiB cap, binary sniff, `too-large`/`unsupported` statuses), bounded tree (depth 3, 100 entries/dir, ignores `node_modules`, `.git`, ...). |
| `handlers/health.ts` | `{ok, kernel, uptimeMs}`. |

All workspace file access goes through `resolveContainedWorkspacePath` (`web/server/src/workspace-paths.ts`): canonicalize root, reject `..`/absolute escapes, realpath both directions so symlinks cannot leave the root.

### Attachments (`web/server/src/managed-attachments.ts`)

Uploads land under `<sessions-parent>/session-attachments/<sessionId>/<uuid><ext>` with a sibling `<uuid>.json` metadata record validated by `UploadedAttachmentSchema`. Limits: 25 MiB per file, 100 MiB per turn. Writes use exclusive-create (`wx`), names are sanitized, and every path is checked for containment. Validation at send time re-stats byte length against metadata and rolls back sibling uploads when any write fails. On send, image MIME types become base64 `ImageContent`s; `text/*` and JSON are inlined as `<attachment>` context blocks; anything else becomes a name/type reference.

### Plan presentation persistence (`web/server/src/managed-plan-presentations.ts`)

Plan-mode records live in `<sessions-parent>/session-plan-presentations/<sessionId>/presentations.json`, schema-validated with `ChatPlanPresentationSchema` and keyed by canonical `assistantMessageId` (plus the original client id so in-flight upserts resolve). Forks copy records and rewrite `${sourceId}-mN` ids, dropping records whose index exceeds the forked message count. Compaction and branch navigation delete the records outright: both rewrite the transcript prefix, which would silently rebind the positional ids the sidecar keys on.

### Session presentation sidecar (`web/server/src/prime-agent-presentation.ts`)

`presentation.json` inside the session's artifact dir holds the aggregated `PrimeAgentSessionPresentation` (user bash runs, RLM children, refinements, goal, recap, artifact runs). Writes are serialized per session, generation-invalidated, atomic (tmp file + rename), and schema-validated on both read and write; corrupt sidecars degrade to an empty presentation. On resume, `initialPresentationForSession` rebuilds entries from persisted transcript messages (custom `refinement_outcome`/RLM notices and `bashExecution` roles).

### Custom provider store (`web/server/src/custom-provider-store.ts`)

Reads/writes the engine's `~/.prime/agent/models.json` `providers` map, tolerating `//` comments and trailing commas on read but refusing to rewrite a file it cannot parse. Upserts preserve unknown fields (`compat`, `modelOverrides`, `headers`) and merge model lists by id. Secrets are stored as env-var references (`CUSTOM_<SLUG>_API_KEY`, `OPENAI_CHAT_COMPLETIONS_<SLUG>_API_KEY`); the key value itself goes to `auth.json` through the engine. API family values map between Settings (`google-genai`) and engine spelling (`google-generative-ai`).

### SSE replay mechanics (`handlers/chat-events.ts` + `ring-buffer.ts` + `sse-replay.ts`)

`GET /api/chat/events?sessionId=` opens a `text/event-stream`:

1. Immediately writes a `connected` frame advertising `FLEET_ADAPTER_CAPABILITIES` (the POST `start` frame is never ring-buffered, so reconnecting clients would otherwise lose the capability input).
2. Reads `Last-Event-ID` header or `lastEventId` query param (default 0).
3. Registers a bridge listener that drains the ring buffer on every dispatched frame for the session (`flush()`), writing `id: <seq>` lines.
4. If the requested cursor is behind retained history (`overflowed`), emits `state {name:"agent_settled", message:"resync-required"}` so the client refetches the session.
5. First-time clients (cursor 0) replay only still-pending `tool-Question` frames — answered questions remain in the buffer without terminal frames, filtered by `shouldReplaySseEvent` against `bridge.pendingDialogsFor(sessionId)`.
6. Sends a `: heartbeat` comment every 15s and cleans up on `request.signal` abort.

### Error wrapping (`web/server/src/wrap-api-handler.ts`)

Handlers throw; `wrapApiHandler` converts to `{message}` JSON with `error.status` honored when 400–599, else 500. Domain errors set `.status` explicitly (e.g. `ManagedAttachmentValidationError` with 400/413).

## Integration points

- **Engine boundary**: consumes `createAgentSessionServices`/`createAgentSessionFromServices`, `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, `SessionManager`, `AuthStorage`, `ModelRegistry`, `SettingsManager`, `DefaultResourceLoader` from `@earendil-works/pi-coding-agent` and siblings. Governed by `web/docs/architecture/fleet-adapter-contract-v1.md`; upstream syncs touching these require same-PR updates here (see `AGENTS.md`, "Upstream engine sync").
- **Wire contract**: imports types and Zod schemas exclusively from `@prime-agent/web-protocol` (see `droid-wiki/packages/web-protocol.md`).
- **Route layer**: TanStack Start api routes in `web/app` call these handlers (endpoint table in `droid-wiki/api/web-api.md`; end-to-end flow in `droid-wiki/features/streaming-chat.md`).
- **Client side**: the browser reducer in `web/app` consumes the frames produced here (`droid-wiki/packages/web-app.md`).
- **Disk layout** (next to engine sessions): `session-attachments/<sessionId>/`, `session-plan-presentations/<sessionId>/presentations.json`, `session-artifacts/<sessionId>/presentation.json`, and `~/.prime/agent/fleet-projects.json` for the project registry.

## Entry points for modification

- New endpoint: add `web/server/src/handlers/<area>-<verb>.ts`, export it from `web/server/src/index.ts`, validate input with a `@prime-agent/web-protocol` Zod schema, and wrap with `wrapApiHandler`. Add a handler test under `web/server/src/__tests__/`.
- New engine event handling: extend `web/server/src/event-mapper.ts` (pure function + state field if needed) and cover it in `event-mapper.test.ts`. Never emit raw thinking text; keep frames within `ChatStreamEvent`.
- New presentation surface: extend `PrimeAgentSessionPresentation` in `web/protocol` first, then seed/persist via `prime-agent-presentation.ts` and emit through `emitPresentation` so revisions stay monotonic.
- Adapter-contract changes: bump/extend `FLEET_ADAPTER_CAPABILITIES` in `web/protocol` and update `web/docs/architecture/fleet-adapter-contract-v1.md` in the same PR.
- Do not add web-specific exports to `packages/coding-agent`; engine changes belong upstream, consumed via `node scripts/sync-upstream.mjs --apply <tag>`.

## Key source files

- `web/server/src/prime-bridge.ts` — session coordinator, WebUIContext, fork/resume/delete, kernel gate (~900 lines).
- `web/server/src/event-mapper.ts` — pure event translation and hydration (~800 lines).
- `web/server/src/ring-buffer.ts` / `web/server/src/sse-replay.ts` — replay primitives.
- `web/server/src/pending-dialogs.ts` — dialog decoupling from SSE connections.
- `web/server/src/handlers/chat.ts` — NDJSON turn stream.
- `web/server/src/handlers/chat-events.ts` — SSE channel.
- `web/server/src/managed-attachments.ts` / `managed-plan-presentations.ts` / `prime-agent-presentation.ts` — Fleet-owned sidecars.
- `web/server/src/custom-provider-store.ts` — `models.json` integration.
- `web/server/src/prime-config.ts` / `singleton.ts` — process-wide seams.
- `web/docs/architecture/fleet-adapter-contract-v1.md` — governing adapter contract.

## Test coverage map (`web/server/src/__tests__/`)

Run with `pnpm --dir web --filter @prime-agent/web-server test -- src/__tests__/<file>`.

| Test file | Covers |
|---|---|
| `event-mapper.test.ts` (706 lines) | Translation rules: core loop, reasoning phases, tool state transitions, hydration, suppression invariants. |
| `chat-providers-handler.test.ts` (450) | Provider listing/merge, env hints, custom rows. |
| `prime-bridge.test.ts` (410) | Session create/resume/fork/delete, dispatch/replay, presentation persistence ordering. |
| `chat.test.ts` (301) | Turn streaming: validation, attachments, start frame, session-command synthetic done. |
| `chat-providers-oauth.test.ts` (241) | Login session lifecycle, polling, paste flow, TTL. |
| `custom-provider-store.test.ts` (215) | models.json read/write, comment tolerance, merge semantics. |
| `workspace-tree.test.ts` (134) | Tree bounding, ignore list, symlinks. |
| `pending-dialogs.test.ts` (126) | Open/answer/cancel/timeout emission. |
| `managed-attachments.test.ts` (116) | Limits, validation, rollback. |
| `workspace-file.test.ts` (113) | Containment, size/binary statuses. |
| `project-registry.test.ts` (110) | Registry persistence, tokens, assignments. |
| `chat-models-discover.test.ts` (106) | URL derivation, discovery, persistence. |
| `fleet-contract.test.ts` (95) | Server-side conformance to protocol schemas. |
| `chat-attachments-handler.test.ts` (72) | Upload/download endpoints. |
| `workspace-browse.test.ts` (63) / `workspace-root.test.ts` (61) | Picker and root resolution. |
| `chat-settings-handler.test.ts` (53) | Settings response shape. |
| `session-manager.test.ts` (50) / `prime-config.test.ts` (41) | Listing and config seam. |
| `chat-start-id.test.ts` (35) | Message-id continuation rule. |
| `chat-providers.test.ts` (25) / `sse-replay.test.ts` (24) | Small unit surfaces. |

Related pages: `droid-wiki/packages/web-app.md` (client), `droid-wiki/packages/coding-agent/index.md` (engine being adapted), `droid-wiki/api/web-api.md` (endpoint reference), `droid-wiki/features/streaming-chat.md` (end-to-end flow), `droid-wiki/background/design-decisions.md`.
