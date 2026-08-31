# Session presentation

**Active contributors:** Zachary BENSALEM

## User story

The Session Insights panel tells you the session's goal, how many bash commands and IPython cells ran, what the RLM children are doing, and whether refinements succeeded — even after you reload the page. The header shows the session's name the moment the agent renames itself, the effort picker follows engine-side thinking-level changes, and every durable tool output lands in the Artifacts panel with an "Open" action from the chat. None of this is rebuilt from the transcript: the server maintains a revisioned "presentation" record that rides alongside the conversation.

## How it works

**What it is.** `PrimeAgentSessionPresentation` (`web/protocol/src/chat-protocol.ts`) is the engine-side rendering state of a session: a monotonic `revision` plus `sessionName`, `thinkingLevel`, `serviceTier`, `goal`, `recap`, `parent`, `rlmTree`, and the lists `userBash`, `rlmChildren`, `refinements`, and `artifactRuns` (each artifact carrying `kind` — bash, ipython, mcp, rlm, recap, refinement, compaction, openui-html — with status, input, and output). The Zod schema in `web/protocol/src/chat-protocol.zod.ts` validates every write and read.

**Computed server-side.** The [event mapper](packages--web-server--event-mapper) owns one presentation per session inside its mapper state and emits a `presentation` frame — bumping `revision` — whenever an engine event changes it: `session_info_changed`, `thinking_level_changed`, `service_tier_changed`, `goal_update`, `recap_update`, `rlm_child_update` (with `computeRlmExecutionTree` recomputing depth/parenting), `refine_complete` / `refine_failed`, and the user-bash lifecycle `bash_start` / `bash_output` / `bash_end` (output capped via `truncateTail`). Bash runs, RLM children, recaps, compactions, and refinements also upsert entries into `artifactRuns` via `upsertArtifact` (`web/server/src/prime-agent-presentation.ts`), giving each a deterministic `stablePresentationId` derived from run/tool ids.

**Persisted and reloaded.** Every emitted presentation frame is written by the bridge (`#persistPresentation`) to `<session-artifacts>/<sessionId>/presentation.json` next to the session transcript — an atomic temp-file-plus-rename write (`writeManagedPrimePresentation`). Generation counters and per-session write chains drop stale writes after a session is replaced or deleted; a write failure dispatches a non-fatal `state` notice ("Some Fleet session details could not be saved…"). On reattach, `loadManagedPrimePresentation` seeds the mapper state, so a reloaded page gets the same presentation via `loadSession`/`resumeSession` responses. Handlers can also add artifacts explicitly: `PUT /api/chat/artifacts` (`handleChatOpenUIArtifactPut`) stores OpenUI HTML pages, and `bridge.upsertPresentationArtifact` bumps the revision and dispatches the update.

**Revision gating.** Presentation frames can arrive out of order (NDJSON turn stream and SSE replay in parallel), so both client sinks gate on revision: `applyChatStreamEvent` drops any `presentation` event whose `revision` is not greater than the current one, and terminal `done` frames only adopt their embedded presentation when it is newer; the SSE handler in `use-pi-chat.ts` applies the same rule to out-of-turn pushes.

**Plan presentations.** Plan cards use a separate sidecar: `web/server/src/managed-plan-presentations.ts` stores `ChatPlanPresentation` records (keyed by `assistantMessageId`) at `session-plan-presentations/<sessionId>/presentations.json`. The client upserts them after a plan-mode turn completes or after an Execute/Refine decision (`upsertPlanPresentation` via `PUT /api/chat/session`), and `hydratePlanPresentationMessages` re-injects them into `tool-PlanWrite` parts on load/resume so the card's decision state survives reloads. Records are matched on the canonical `${sessionId}-mN` id or the client id they were first written with, and a `compaction_end` deletes the sidecar — compaction rewrites the transcript prefix, so positional message ids would rebind to unrelated messages.

**Client rendering.** The presentation flows out of `usePiChat` into `use-chat-workspace-data.ts`, which derives `artifactRuns` with `derivePrimeAgentArtifactRuns` (merging persisted `artifactRuns` with tool parts from live messages) and applies `presentation.thinkingLevel` to the model state. From there: the Session Insights panel (`web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx`) renders goal, bash/RLM/refinement counts, and the recap; the Artifacts panel (`artifacts-panel`, wired in the [right panel registry](packages--web-design--panels-settings)) lists `artifactRuns` with diff extraction from `prime-agent-artifacts.ts`; the chat's activity list (`buildActivityItems` in `fleet-pi-agent-chat.tsx`) shows running user-bash commands, active RLM children, and the active goal; and `getActiveSessionLabel` prefers `presentation.sessionName` for the header.

```mermaid
graph TD
    E["engine events<br/>goal · rlm · bash · refine · recap · rename"] --> MAP["event mapper<br/>presentation frames, revision++"]
    MAP --> BR["PrimeBridge<br/>#persistPresentation → presentation.json"]
    BR --> DISP["#dispatch → ring buffer + listeners"]
    DISP --> ND["NDJSON turn stream<br/>done frames carry presentation"]
    DISP --> SSE["SSE /api/chat/events<br/>replay + live pushes"]
    API["PUT /api/chat/artifacts<br/>OpenUI artifact upsert"] --> BR
    ND --> GATE["client revision gate<br/>applyChatStreamEvent / SSE handler"]
    SSE --> GATE
    GATE --> UI["Session insights · Artifacts panel ·<br/>activity list · header label · thinking level"]
    PLAN["plan decisions + plan-mode done"] --> SIDECAR["PUT /api/chat/session<br/>plan presentations.json sidecar"]
    SIDECAR --> HY["hydratePlanPresentationMessages<br/>on load/resume"]
    HY --> CARD["tool-PlanWrite card state"]
```

## Key modules

| Module | What it does |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | `PrimeAgentSessionPresentation` and the artifact/goal/RLM/refinement types; Zod schema in `chat-protocol.zod.ts`. |
| `web/server/src/event-mapper.ts` | All presentation mutation: user bash, RLM tree, goal, recap, refinements, session metadata; `emitPresentation` revision bumps. |
| `web/server/src/prime-agent-presentation.ts` | Empty-presentation factory, deterministic `stablePresentationId`, `upsertArtifact`, atomic load/write of `presentation.json`. |
| `web/server/src/prime-bridge.ts` | Persistence orchestration (`#persistPresentation` with generations), `getPresentation`, `upsertPresentationArtifact`, presentation attachment to `done` frames. |
| `web/server/src/managed-plan-presentations.ts` | Plan-presentation sidecar: load/upsert keyed by assistant message id, fork copying with id rewriting, compaction invalidation. |
| `web/server/src/handlers/chat-plan-presentation.ts` | `PUT /api/chat/session` — associates client-written plan records with canonical message ids. |
| `web/server/src/handlers/chat-openui-artifact.ts` | `PUT /api/chat/artifacts` — validates and stores OpenUI HTML artifacts as presentation artifacts. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Client revision gating in `applyChatStreamEvent`. |
| `web/app/src/lib/pi/use-pi-chat.ts` | SSE presentation handler with the same revision gate; presentation hydration on load/resume/new session. |
| `web/app/src/lib/pi/plan-presentation.ts` | `hydratePlanPresentationMessages` and `planPresentationForToolCall` bridging plan cards to the sidecar. |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | Derives `artifactRuns`, applies `presentation.thinkingLevel`, feeds presentation into panels and header. |
| `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx` | Insights rendering from presentation (goal, counts, recap). |
| `web/design/src/components/product/fleet-pi/pi/prime-agent-artifacts.ts` | `derivePrimeAgentArtifactRuns` merge and `primeAgentArtifactDiff` extraction for the Artifacts panel. |
| `web/design/src/components/product/fleet-pi/chat/fleet-pi-agent-chat.tsx` | Presentation-driven activity items (running bash, RLM children, goal) and artifact open-actions. |

## Configuration and extension points

- Ring-buffer/persistence tuning is on `PrimeBridge` options (`ringBufferCapacity`, `dialogTimeoutMs`); the presentation write path can be swapped via the `writePresentation` option (used by tests).
- New presentation fields: extend the type and Zod schema in `web/protocol`, mutate them in `mapSessionSpecificEvent` (`web/server/src/event-mapper.ts`), and consume them client-side — the revision gate needs no changes.
- New durable artifacts: call `bridge.upsertPresentationArtifact` from a handler with a `stablePresentationId`-keyed artifact (see `handleChatOpenUIArtifactPut` for the idempotent-retry pattern), or emit `upsertArtifact` inside the mapper for engine-driven ones.
- Compaction behavior: plan records are dropped on `compaction_end` in the bridge's subscription (`web/server/src/prime-bridge.ts`); any other positional-id sidecar added later needs the same invalidation.
- The `never`-check on `AgentSessionEvent` in the mapper's default branch keeps new engine events from being silently ignored at compile time.

## Integration with the rest of the system

The `presentation` frame is part of the [chat stream event](primitives--chat-stream-event) contract, and the presentation model itself is documented as the [session presentation primitive](primitives--session-presentation). Delivery rides both channels described in [streaming chat](features--streaming-chat). Artifacts here feed the Artifacts panel and the [OpenUI artifacts](features--openui-artifacts) flow; plan presentations power the plan cards in [tool cards](features--tool-cards) and the `/refine` and `/goal` commands in [slash commands](features--slash-commands). Server-side persistence and dispatch details live in [prime bridge](packages--web-server--prime-bridge) and [event mapper](packages--web-server--event-mapper).
