# Plans and queue

Active contributors: Zachary BENSALEM

## Purpose

The composer supports agent, plan, and harness modes. Busy sessions can accept
steering and follow-up messages in separate queue lanes. Plan-mode todo cards
and decisions persist through a Fleet sidecar instead of changing the upstream
transcript format.

## Queue

`web/server/src/prime-bridge.ts` sends prompts with `queueIfBusy: true`.
`web/server/src/handlers/chat-queue.ts` deletes a queued item through the
supported connection's `mutateQueuedMessage`, then returns the refreshed
steering and follow-up lanes. The request includes the expected text so a
stale client cannot delete a different item after queue reordering.

`web/app/src/lib/pi/chat-stream-state.ts` reduces `queue` frames into the
snapshot. `web/app/src/lib/pi/use-pi-chat-messaging.ts` chooses steering or
follow-up behavior, and the chat UI exposes queued-message deletion.

## Plans

`web/protocol/src/chat-protocol.ts` defines `ChatPlanState`,
`ChatPlanTodo`, `ChatPlanPresentation`, and `ChatPlanAction`. Plan cards can
represent mode, execution, pending decision, completed counts, and todo
states. `web/app/src/lib/pi/plan-parser.ts` and
`web/app/src/lib/pi/plan-state.ts` interpret plan tool parts, while
`web/app/src/lib/pi/use-pi-chat-plan-decisions.ts` handles Execute and Refine.

`web/server/src/managed-plan-presentations.ts` stores records keyed by
assistant-message identity. `PUT /api/chat/session` upserts the record, and
session hydration joins it back to plan tool parts. Compaction and branch
navigation delete the sidecar because positional message IDs can be rebound to
different messages after a transcript rewrite.

```mermaid
graph TD
    Composer["Composer mode and send"] --> Queue["steering / follow-up queue"]
    Composer --> Plan["Plan tool part"]
    Plan --> State["plan-state reducer"]
    State --> Card["Plan card and Execute / Refine"]
    Card --> Sidecar["managed-plan-presentations"]
    Sidecar --> Hydrate["session hydration"]
```

## Entry points for modification

Change queue admission or deletion in the bridge, handler, and protocol
schemas together. Change plan rendering state in the app plan helpers and
change durability in `web/server/src/managed-plan-presentations.ts`. Preserve
sidecar invalidation on compaction and tree navigation.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/prime-bridge.ts` | Prompt queue admission and session commands |
| `web/server/src/handlers/chat-queue.ts` | Queue deletion endpoint |
| `web/protocol/src/chat-protocol.ts` | Queue and plan types |
| `web/protocol/src/schemas/chat.ts` | Queue and plan validation |
| `web/app/src/lib/pi/chat-stream-state.ts` | Queue/plan frame reducer |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Send and queue behavior |
| `web/app/src/lib/pi/plan-state.ts` | Plan state transitions |
| `web/app/src/lib/pi/use-pi-chat-plan-decisions.ts` | Execute/Refine actions |
| `web/server/src/managed-plan-presentations.ts` | Durable plan records |

See [session presentation](features--session-presentation) for the related sidecars.
