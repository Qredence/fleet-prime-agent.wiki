# Subagent conversations

Active contributors: Zachary BENSALEM

## Purpose

Prime Agent can delegate work to recursive language-model children. Fleet
exposes those children as status-aware entries in the Subagents panel and as
first-class conversation tabs. Running children stream through a read-only
child channel; completed children load as a terminal snapshot.

## Server authorization and streams

`PrimeBridge.openRlmChildStream` in
`web/server/src/prime-bridge.ts` first checks the parent's
`PrimeAgentSessionPresentation.rlmChildren`, then confirms daemon lineage.
The browser cannot choose an arbitrary child transcript path.

Running children are watched through the parent's supported connection. Each
child gets a channel ID, stream generation, reference count, and ring buffer.
Completed or cold children use `loadRlmChildTranscript` and a one-shot
`session_snapshot`; Fleet does not resume a finished worker just to display it.
When a cursor is invalid, the server refreshes the snapshot and marks the
cursor reset.

## Browser tabs

`web/app/src/lib/pi/use-agent-tabs.ts` orders children with
`web/design/src/lib/pi/subagent-utils.tsx`, keeps the main tab, and tracks
dismissed child tabs. `web/app/src/lib/pi/use-subagent-chat.ts` loads the child
session, subscribes to child SSE, persists a child-specific cursor, handles
resync, and applies the same pure stream reducer as the main conversation.

`web/design/src/components/product/fleet-pi/layout/agent-tab-bar.tsx` renders
the tab bar. `web/app/src/lib/pi/subagent-chat-panel.tsx` and
`web/design/src/components/product/fleet-pi/pi/subagent-transcript.tsx` render
the selected child transcript, including nested tools, artifacts, and children.

```mermaid
graph TD
    Parent["Parent presentation"] --> Authorize["PrimeBridge lineage check"]
    Authorize --> Live["Watched running child"]
    Authorize --> Snapshot["Cold/completed transcript"]
    Live --> ChildSse["Child SSE + replay"]
    Snapshot --> ChildState["Terminal snapshot"]
    ChildSse --> Hook["useSubagentChat"]
    ChildState --> Hook
    Hook --> Tab["Agent tab / Subagents panel"]
```

## Status and cleanup

Statuses such as queued, running, recovering, done, error, failed, and
cancelled are converted into chat status and panel icons. Parent metadata is
refreshed after RLM child updates. Child stream reference counts close watchers
and remove child buffers after the last client releases the stream.

## Entry points for modification

Change authorization, watcher lifecycle, or snapshot semantics in
`web/server/src/prime-bridge.ts` and `web/server/src/handlers/chat-events.ts`.
Change tab selection or cursor behavior in
`web/app/src/lib/pi/use-agent-tabs.ts` and `use-subagent-chat.ts`. Add tests for
lineage rejection, cold snapshots, cursor reset, and nested children.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/prime-bridge.ts` | Child authorization, watcher, snapshot, and replay |
| `web/server/src/handlers/chat-events.ts` | Child SSE request handling |
| `web/server/src/event-mapper.ts` | RLM child and tree presentation mapping |
| `web/app/src/lib/pi/use-agent-tabs.ts` | Main and child tab state |
| `web/app/src/lib/pi/use-subagent-chat.ts` | Child load and SSE lifecycle |
| `web/app/src/lib/pi/subagent-chat-panel.tsx` | Full-width child panel |
| `web/design/src/components/product/fleet-pi/pi/subagents-panel.tsx` | Child list and preview |
| `web/design/src/components/product/fleet-pi/pi/subagent-transcript.tsx` | Child transcript |

See [session presentation](features--session-presentation) for the RLM data model.
