# PrimeBridge

Active contributors: Zachary BENSALEM

## Purpose

`PrimeBridge` in `web/server/src/prime-bridge.ts` is the process-local
coordinator for Fleet sessions. It keeps one supported `AgentConnection` per
live session, forwards mapped events, manages pending dialogs, owns bounded
SSE replay, and persists Fleet presentation sidecars.

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `PrimeBridge` | `web/server/src/prime-bridge.ts` | Stateful coordinator with create, resume, fork, delete, prompt, and stream methods |
| `BridgeSession` | `web/server/src/prime-bridge.ts` | Session ID, project, cwd, transcript path, connection, mapper, and UI context |
| `RlmChildStream` | `web/server/src/prime-bridge.ts` | Authorized live or snapshot-only child stream |
| `OpenUIPromptSessionState` | `web/server/src/prime-bridge.ts` | Current mode, enabled state, and generated prompt |
| `PendingDialogRegistry` | `web/server/src/pending-dialogs.ts` | Process-local dialog promises resolved by browser answers |

## Session lifecycle

`createSession` starts kernel prewarming without blocking the first session,
creates a daemon-backed connection, and registers it. Registration loads
messages and presentation state, assigns the session to a project, binds a
web UI context, refreshes a synchronous cache, subscribes to connection events,
and creates the session's replay buffer.

`resumeSessionById` reuses a live session when possible. For a cold session it
lists the daemon catalog, verifies the transcript path through
`resumeSessionByPath`, and rejects paths outside the effective session store.
`deleteSession` aborts and disposes the connection, cancels dialogs, closes
child streams, deletes the daemon worker and transcript, removes attachments
and plan sidecars, and unassigns the session.

Forking uses `SessionManager` only on the server. `forkSession` branches at an
entry while keeping the source session alive; `forkSessionIntoProject` copies
the full history into the target project's session directory. Both carry model,
thinking level, service tier, OpenUI state, and valid plan presentations.

## Prompt and queue behavior

`prompt` sends text, images, and streaming behavior through
`AgentConnection.promptAndWait` with `queueIfBusy: true`. Backend session
commands wait for idle so the HTTP response does not finish before `/refine`,
`/goal`, `/compact`, or `/autonomous` has run.

The daemon fixes `appendSystemPrompt` at worker creation. The bridge therefore
uses a reconfigurable connection from
`web/server/src/daemon-runtime.ts`: at a safe idle boundary it disposes the
current worker, kills it, reopens the same persisted session with the new
OpenUI prompt, and resubscribes listeners.

## RLM child streams

The bridge authorizes child access from the parent's typed RLM presentation
plus daemon lineage metadata. It never trusts a browser-supplied filesystem
path. Running children use a watched connection with a per-child channel and
bounded replay. Completed or cold children use a one-shot snapshot and are not
resumed as live sessions. Reference counts close child watchers and delete
their channel buffers when the last SSE client leaves.

```mermaid
graph TD
    Parent["Parent BridgeSession"] --> Presentation["rlmChildren + rlmTree"]
    Presentation --> Authorize["lineage authorization"]
    Authorize --> Running["running child watcher"]
    Authorize --> Cold["completed child transcript"]
    Running --> ChildSse["child SSE channel + replay"]
    Cold --> Snapshot["terminal session_snapshot"]
```

## Presentation and replay

Mapped presentation frames are persisted through
`web/server/src/prime-agent-presentation.ts` using serialized writes and
generation checks. `RingBuffer` stores sequence-numbered frames; the handler
layer decides whether a client cursor can replay or must resync. Plan records
are invalidated after compaction or tree navigation because positional message
IDs can point at a different transcript after a rewrite.

## Entry points for modification

Start in `web/server/src/prime-bridge.ts` for lifecycle, prompt, fork, dialog,
or child-stream changes. Preserve the `AgentConnection` boundary and keep
process-local capabilities such as extension UI contexts and kernel handles
inside the server. Add deterministic seams through `PrimeBridgeOptions` rather
than using a live daemon in tests.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/prime-bridge.ts` | Main implementation |
| `web/server/src/daemon-runtime.ts` | Daemon-backed connection and reconfiguration |
| `web/server/src/in-process-test-connection.ts` | Test-only connection factory |
| `web/server/src/pending-dialogs.ts` | Dialog lifecycle |
| `web/server/src/ring-buffer.ts` | Replay storage |
| `web/server/src/prime-agent-presentation.ts` | General presentation persistence |
| `web/server/src/managed-plan-presentations.ts` | Plan presentation sidecar |
| `web/server/src/__tests__/prime-bridge.test.ts` | Deterministic lifecycle coverage |

See [streaming chat](features--streaming-chat) for browser transport
semantics.
