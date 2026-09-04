# Session presentation

Active contributors: Zachary BENSALEM

## Purpose

Fleet keeps user-facing session context beside the upstream transcript. The
revisioned presentation includes the session name, thinking level, service
tier, goal, recap, parent/child RLM state, refinements, user bash, and durable
artifact runs. It is validated and persisted separately from Prime Agent
messages.

## Server projection

`web/server/src/event-mapper.ts` updates presentation state from typed runtime
events such as session metadata changes, goals, recaps, RLM child updates,
refinements, and bash lifecycle. `computeRlmExecutionTree` derives child
depth and parent indexes. `upsertArtifact` in
`web/server/src/prime-agent-presentation.ts` gives artifacts deterministic IDs.

`PrimeBridge` persists each update atomically to a session presentation file.
Writes are serialized and generation-checked so a stale session replacement or
delete cannot overwrite a newer record. Plan cards use the separate sidecar
described in [plans and queue](features--plans-and-queue).

## Client rendering

`web/app/src/lib/pi/use-chat-workspace-data.ts` derives artifact runs from both
the presentation and live tool parts. `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx`
shows goals, counts, recaps, queue, and activity. The artifacts panel displays
durable outputs, while the chat activity list shows current bash, RLM, and
goal state.

Presentation frames can arrive from both NDJSON and SSE. The reducer in
`web/app/src/lib/pi/chat-stream-state.ts` and the SSE path in
`web/app/src/lib/pi/use-pi-chat.ts` accept only increasing revisions.

```mermaid
graph TD
    Events["Typed runtime lifecycle events"] --> Mapper["event-mapper.ts"]
    Mapper --> Frame["presentation frame, revision++"]
    Frame --> Bridge["PrimeBridge persistence + dispatch"]
    Bridge --> Streams["NDJSON / SSE"]
    Streams --> Reducer["Client revision gate"]
    Reducer --> UI["Insights, artifacts, header, activity"]
```

## Privacy boundary

Presentation is controlled UI state, not raw model reasoning. Detailed hidden
reasoning must not be emitted, hydrated, copied, exported, or placed in
assistant text. New fields must come from an authoritative typed runtime
signal and pass the schemas in `web/protocol/src/schemas/chat.ts`.

## Entry points for modification

Extend the type and schema in `web/protocol/src/chat-protocol.ts` and
`chat-protocol.zod.ts`, mutate it from the mapper, and update both hydrated and
live clients. Add deterministic revision-order and persistence tests before
changing panels.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Presentation and artifact types |
| `web/protocol/src/schemas/chat.ts` | Presentation validation |
| `web/server/src/event-mapper.ts` | Typed event projection |
| `web/server/src/prime-agent-presentation.ts` | Artifact IDs and persistence |
| `web/server/src/prime-bridge.ts` | Persistence orchestration and dispatch |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar |
| `web/app/src/lib/pi/chat-stream-state.ts` | Revision gate |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Artifact derivation and wiring |
| `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx` | Insights view |
| `web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx` | Artifacts view |

See [the session presentation primitive](primitives--session-presentation).
