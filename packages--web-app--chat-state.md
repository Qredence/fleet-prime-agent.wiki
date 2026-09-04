# Chat state

Active contributors: Zachary BENSALEM

## Purpose

The web app keeps push-based conversation state separate from catalog queries.
`web/app/src/lib/pi/use-pi-chat.ts` owns the active session, messages, status,
SSE side channel, and conversation actions.
`web/app/src/lib/pi/use-pi-chat-messaging.ts` sends turns and applies the pure
reducer in `web/app/src/lib/pi/chat-stream-state.ts`.

## State layers

| Layer | Main source | Responsibility |
| --- | --- | --- |
| Stream snapshot | `web/app/src/lib/pi/chat-stream-state.ts` | Messages, queue, activity label, plan label, presentation, metadata |
| Conversation hook | `web/app/src/lib/pi/use-pi-chat.ts` | Hydration, SSE connection, status, actions, recovery |
| Messaging hook | `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Optimistic user messages, NDJSON turn reader, completion |
| Catalog queries | `web/app/src/lib/pi/chat-queries.ts` | Projects, models, providers, resources, settings, workspace |
| Workspace view model | `web/app/src/lib/pi/use-chat-workspace-data.ts` | Combines state into shell props |

## Reducer behavior

`applyChatStreamEvent` handles snapshots, start/delta/message/tool/payload
frames, queue updates, plans, state labels, compaction, retry, completion,
errors, presentation revisions, and RLM child updates. It reconciles the
temporary assistant ID emitted at turn start with the canonical streamed
message ID. It preserves renderable streamed parts when an empty terminal
message arrives.

Presentation frames are accepted only when their `revision` is newer than the
current one. Legacy `thinking` frames are ignored so detailed reasoning cannot
become transcript text. The reasoning presentation branch also requires the
`reasoning-summary-v1` adapter capability.

## Hydration and recovery

Session loads include upstream messages, project/session metadata, plan
presentations, and the Fleet session presentation. Unknown sessions trigger
the recovery path in `web/app/src/lib/pi/use-pi-chat-forbidden-session.ts`.
SSE reconnects use
the saved generation and cursor; a `resync-required` frame causes a fresh
session load. A daemon disconnect becomes a typed error with reconnect
remediation.

The hook distinguishes root session streams from subagent streams. RLM child
tabs use `useSubagentChat` and keep child cursors under a separate
`sessionStorage` key.

## Workspace composition

`useChatWorkspaceData` combines chat state with project/session queries,
composer attachments and slash actions, model/thinking state, right-panel
state, dialogs, settings, and agent tabs. `ChatWorkspaceShell` passes those
grouped values into `ChatPanel`, `FleetSessionSidebar`, the right-panel
provider, and the lazy subagent panel.

```mermaid
graph TD
    Stream["NDJSON / SSE frames"] --> Reducer["applyChatStreamEvent"]
    Reducer --> Pi["usePiChat"]
    Pi --> Workspace["useChatWorkspaceData"]
    Workspace --> Chat["ChatPanel"]
    Workspace --> Sidebar["Session sidebar"]
    Workspace --> Panels["Right panels"]
    Workspace --> Tabs["Agent tabs"]
```

## Entry points for modification

Keep new frame transitions pure in
`web/app/src/lib/pi/chat-stream-state.ts`. Put network and lifecycle effects
in `use-pi-chat.ts` or `use-pi-chat-messaging.ts`; put cross-feature wiring in
`use-chat-workspace-data.ts`. Add reducer tests for ordering, duplicate
frames, resync, empty terminal messages, and privacy-sensitive event types.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/lib/pi/chat-stream-state.ts` | Pure stream transition reducer |
| `web/app/src/lib/pi/use-pi-chat.ts` | Session and SSE lifecycle |
| `web/app/src/lib/pi/use-pi-chat-messaging.ts` | Turn submission and NDJSON |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Workspace state composition |
| `web/app/src/lib/pi/use-agent-tabs.ts` | Main/subagent tabs |
| `web/app/src/lib/pi/use-subagent-chat.ts` | Child session hydration and streaming |
| `web/app/src/lib/pi/chat-stream-state.test.ts` | Reducer behavior tests |

See [streaming chat](features--streaming-chat) for transport details.
