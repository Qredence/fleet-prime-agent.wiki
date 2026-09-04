# Session presentation

Active contributors: Zachary BENSALEM

## Purpose

`PrimeAgentSessionPresentation` is Fleet's validated, revisioned UI projection
of a session. It keeps browser-facing metadata and durable outputs beside the
Prime Agent transcript without turning them into upstream messages.

## Shape

The type is defined in `web/protocol/src/chat-protocol.ts` and includes:

- `revision`, `sessionName`, `thinkingLevel`, `serviceTier`, `goal`, and
  `recap`;
- parent-session information and the `rlmTree`;
- `rlmChildren`, `userBash`, and `refinements`;
- `artifactRuns`, whose artifacts cover bash, IPython, MCP, RLM, recap,
  refinement, compaction, diff, generic, and OpenUI output.

`PrimeAgentSessionPresentationSchema` in
`web/protocol/src/schemas/chat.ts` validates reads and writes.

## Lifecycle

```mermaid
graph TD
    Event["Typed runtime event"] --> Mapper["event-mapper.ts"]
    Mapper --> Revision["presentation revision"]
    Revision --> Persist["presentation.json"]
    Revision --> Stream["presentation frame"]
    Stream --> Client["app reducer"]
    Client --> Panels["insights / artifacts / activity"]
```

`web/server/src/prime-agent-presentation.ts` creates empty records, derives
stable artifact IDs, and writes atomically. `PrimeBridge` serializes writes
and uses session generations so stale replacement/delete operations cannot
overwrite a current session.

The client receives presentation through initial session responses, `done`
frames, and live `presentation` frames. Both
`web/app/src/lib/pi/chat-stream-state.ts` and
`web/app/src/lib/pi/use-pi-chat.ts` ignore revisions that are not newer.

Plan presentations are a related but separate sidecar keyed by assistant
message identity. They are managed by
`web/server/src/managed-plan-presentations.ts`.

## Privacy

Presentation fields are controlled lifecycle data. They must not contain raw
detailed model reasoning or infer execution claims from model prose. The
adapter contract in `docs/reference/adapter-contract.md` applies equally to
live frames and hydrated records.

## Entry points for modification

Extend the type and schema together, add typed mapper updates, persist and
hydrate the field, then wire it to a panel or message projection. Add
revision-order, fork/delete, and corrupt-sidecar tests.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Presentation types |
| `web/protocol/src/schemas/chat.ts` | Presentation schema |
| `web/server/src/event-mapper.ts` | Presentation mutation |
| `web/server/src/prime-agent-presentation.ts` | Persistence and stable IDs |
| `web/server/src/prime-bridge.ts` | Dispatch and write ordering |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar |
| `web/app/src/lib/pi/chat-stream-state.ts` | Client revision gate |
| `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx` | Presentation UI |

See [session presentation feature](features--session-presentation).
