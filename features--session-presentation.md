# Session presentation

Active contributors: Zachary BENSALEM

The session presentation is the adapter's running record of everything a session does that does not belong in the message transcript: user bash runs, recursive subagent (RLM) trees, refinements, goal progress, recap text, and the durable artifacts grouped per run. The server maintains it inside the event-mapper state, persists it beside the engine transcript, and ships it to the browser in `presentation` frames and on every terminal `done` frame. The type contract (fields, sanitizers, zod schemas) is documented in [Session presentation primitive](primitives--session-presentation); this page covers how it is produced, persisted, transported, and surfaced.

## Purpose

From the user's point of view: the Session insights panel shows live run status, queued messages, goal consumption, refinement and RLM statistics; the Artifacts panel lists every bash run, diff, subagent result, recap, and OpenUI artifact grouped by run; reasoning progress appears as a controlled step list during a turn; and plan-mode turns end in an interactive plan card that survives reload. All of these read from one object, `PrimeAgentSessionPresentation`, so a reloaded tab, a second tab on the same session, and a resumed cold session see the same state.

## How it works

### Production in the event mapper

`mapAgentSessionEvent` in `web/server/src/event-mapper.ts` folds engine events into the presentation held in `EventMapperState`. Every mutation goes through `emitPresentation`, which bumps the monotonic `revision`, stores the snapshot, and wraps it in a `presentation` frame:

| Engine event | Presentation effect |
| --- | --- |
| `session_info_changed`, `thinking_level_changed`, `service_tier_changed`, `session_status` (with recap) | `sessionName`, `thinkingLevel`, `serviceTier`, `recap` fields |
| `bash_start` / `bash_output` / `bash_end` | `userBash` entry upsert (`upsertUserBash`), plus a matching `bash` artifact via `userBashArtifact` |
| `rlm_child_update` | `safeRlmChild`-sanitized child replace-by-id, `computeRlmExecutionTree` rebuilds `rlmTree` (parent linkage + BFS depths), an `rlm` artifact mirrors the child, and an `rlm` frame carries the child and tree |
| `refine_complete` / `refine_failed` | `refinements` array entry (id-replace on complete, append with deterministic id on failure) plus a `refinement` artifact |
| `goal_update` | `goal` field via `safeGoal` |
| `recap_update` | `recap` field plus a `recap` artifact |
| `compaction_end` | a `compaction` artifact with summary, `tokensBefore`, `firstKeptEntryId` |
| `session_resynced` | mapper state reset, then `parent`/`rlmChildren`/`rlmTree` rebuilt from the recovery snapshot |

Artifact merging uses `upsertArtifact` (`web/server/src/prime-agent-presentation.ts`): runs merge by `runId` (run id is the mapper's current `runId`, falling back to the session id), artifacts within a run merge by `id`, and a run's `endedAt` is set when any of its artifacts leaves `running`. All ids come from `stablePresentationId`, an FNV-1a-hash-suffixed seed sanitizer, so re-emitted or retried records upsert instead of duplicating. Reasoning progress is separate from the presentation: `reasoningFrame` emits `reasoning` frames with a `ChatReasoningPresentation` of controlled copy (`REASONING_COPY` labels per phase), never raw model thought.

### Transport to the browser

Three carriers, one object:

```mermaid
flowchart LR
    E[engine session events] --> M[event mapper]
    M -->|emitPresentation| SS[mapper state.presentation]
    SS -->|presentation frame| RB[(ring buffer)]
    RB -->|SSE /api/chat/events| APP
    SS -->|attached by chat.ts| DONE[done frame .presentation]
    DONE -->|NDJSON POST /api/chat| APP[applyChatStreamEvent reducer]
    SS -->|writeManagedPrimePresentation| FILE[session-artifacts/id/presentation.json]
    FILE -->|cold session resume| INIT[initialPresentationForSession]
    INIT --> SS
    APP -->|revision-gated state| PANELS[Session insights / Artifacts / reasoning / activity]
    GET["GET /api/chat/session (messages, presentation, planPresentations)"] --> APP
```

- **`presentation` frames** ride the same ring buffer and SSE channel as everything else (see [Streaming chat](features--streaming-chat)). The reducer in `web/app/src/lib/pi/chat-stream-state.ts` applies a frame only when its `revision` is strictly greater than the snapshot's, so replays and out-of-order deliveries are no-ops. `usePiChat` also applies out-of-turn `presentation` pushes from the SSE channel while idle.
- **`done` frames** get the authoritative final state: `handleChatPost` decorates every non-reset terminal frame with `bridge.getPresentation(sessionId)` before writing it, and the same decoration applies to the transcript-fallback `done` and the synthetic session-command `done`. The reducer keeps whichever of the streamed or terminal presentation has the higher revision.
- **Session endpoints** (`GET /api/chat/session`, `chat-new.ts`, `chat-resume.ts`) return the current presentation (defaulting to the empty value in the response schema), and `chat-session.ts` additionally returns `planPresentations` from the plan sidecar store.

The bridge persists on every emitted change: `#persistPresentation` serializes writes per session behind a promise chain with a generation guard (so out-of-order events never persist stale revisions), validates with `PrimeAgentSessionPresentationSchema.parse`, writes to a temp file, and atomically renames to `session-artifacts/<sessionId>/presentation.json` beside the transcript directory. Load uses `safeParse`; corrupt or missing files fall back to reconstruction. Write failures dispatch a one-time warning `state` frame and never block the transcript.

### Cold hydration

When a session registers (create, resume, or daemon recovery), `initialPresentationForSession` in `web/server/src/prime-bridge.ts` seeds the mapper state:

1. If `loadManagedPrimePresentation` returns a valid persisted file, that becomes the base as-is (`if (base) return base`).
2. Otherwise the initial engine messages are scanned: every persisted `bashExecution` transcript message becomes a `userBash` entry (status derived from `cancelled`/`exitCode`/`errorMessage` by `persistedBashStatus`) plus a matching `bash` artifact, with deterministic `persisted-bash:` seeded run ids.
3. `sessionName`, `thinkingLevel`, `serviceTier` come from the connection state cache.

This is why bash history shows up in the Artifacts panel for sessions that predate the presentation store, while refinements and RLM trees (which live only in the persisted file) do not.

### Reasoning summary in the transcript

Reasoning frames are capability-gated: the `start` frame advertises `adapterCapabilities` (`FLEET_ADAPTER_CAPABILITIES` with feature `reasoning-summary-v1`), and the reducer stores the presentation as a synthetic `tool-FleetReasoning` part on the assistant message (`upsertAssistantReasoningPresentation` in `web/app/src/lib/pi/chat-message-helpers.ts`, toolCallId `${messageId}-reasoning`) only when the capability was seen. The Fleet chat filters `tool-FleetReasoning` (and `tool-Thinking`) out of transcript rendering and instead derives `reasoningPresentationFromMessages` — the last such part across messages — for `FleetReasoningPanel` (`web/design/src/components/elements/fleet-reasoning-panel.tsx`). The panel is a safety adapter: it projects only `id`/`title`/`body` from the controlled steps, clamps `visibleSteps`, renders nothing once settled with zero steps, and accepts a `streamingOverride` so live turn state corrects parts reconciled before the trailing `streaming: false` frame arrives. On `done`, `carryForwardReasoningPresentation` preserves an already-streamed reasoning part when the final message body lacks one.

### Activity and insights surfaces

`buildActivityItems` in `web/design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` merges presentation-driven items with transcript-derived ones into the collapsible activity trace under a streaming turn: presentation entries (user bash, RLM children with live activity, refinements, recap) come first, then tool artifacts from `artifactRuns` with an `onOpenArtifact` jump action. `SessionInsightsPanel` (`web/design/src/components/fleet-pi/pi/session-insights-panel.tsx`) computes `deriveSessionInsights` from the presentation, messages, and queue: run status, activity label, queued steering/follow-up counts, message and artifact totals, bash command and IPython cell counts, per-status RLM child tallies, refinement success/failure counts, goal detail (objective, elapsed, token usage and budget, continuations), and the session label.

### Plan presentations

Plan mode has a second, browser-initiated persistence path layered on top of the transcript. It is not part of `PrimeAgentSessionPresentation`; it lives in `ChatPlanPresentation` sidecar records.

1. A turn sent with `mode: "plan"` ends with a `done` frame. In `handleStreamEvent` (`web/app/src/lib/pi/use-pi-chat-messaging.ts`) the client parses the final assistant text with `extractTodoItems` (`plan-parser.ts`: a `Plan:` header with numbered steps, or a bare numbered checklist of at least two steps when no header is present), builds `PlanModeState`, marks it `pendingDecision`, and binds the decision card to a synthetic toolCallId `plan-mode-decision-<assistantMessageId>`.
2. If parsing produced a plan, the part is injected into the message (`createPlanToolPart` → `tool-PlanWrite`) and persisted with `client.upsertPlanPresentation` (`PUT /api/chat/session`, `handleChatPlanPresentationPut`). Persistence runs even when the streaming session is not the visible one.
3. The server handler resolves the canonical `assistantMessageId` the same way OpenUI artifacts do: exact transcript match, then existing sidecar matched on stored id or `clientMessageId` (streamed ids are run-scoped and never equal hydrated ids), then the last assistant message on the first write only. Records are stored in `session-plan-presentations/<sessionId>/presentations.json` (`managed-plan-presentations.ts`).
4. Execute/Stay/Refine buttons submit a plan-decision answer. `submitQuestionAnswer` intercepts `isPlanDecisionToolCall` ids client-side (no `POST /api/chat/question`): `resolvePlanDecisionMessages` flips the part's presentation (`mode`, `executing`, `pendingDecision`), the updated record is re-upserted, and the decision becomes a follow-up turn — `execute` sends "Execute the approved plan." with `planAction: "execute"`, `refine` (optionally with instructions) sends with `planAction: "refine"`. During the execution run, `updatePlanExecutionProgress` marks `[DONE:n]` steps from assistant text and clears `executing` when all steps complete; after the run settles, the persisted executing state is dropped so reloads do not show a stale in-flight card.
5. Hydration on reload: `GET /api/chat/session` returns `planPresentations`, and `hydratePlanPresentationMessages` (`plan-presentation.ts`) re-injects a `tool-PlanWrite` part into each matching assistant message.

Sidecar lifecycle guards: forking/duplicating a session rewrites each record's `${sessionId}-mN` positional id for the fork and drops records past the slice (`copyManagedPlanPresentationsForFork`); compaction invalidates the whole sidecar (`deleteManagedPlanPresentationsForSession` on `compaction_end` in the bridge) because the rewrite shifts the positional message ids the records key on.

The plan card renders through `PlanTool` (`web/design/src/components/agents/tools/plan-tool.tsx`); when a `tool-PlanWrite` part carries `pendingDecision`, the BEUI normalizer deliberately yields the fallback chain so the decision controls stay visible, and executing plans render as `FleetAgentPlan` via `fleetAgentPlanPresentation`. `ChatMode` (`agent | plan | harness`) and `ChatPlanAction` (`execute | refine`) also feed `resolveOpenUIPromptMode` on the server, choosing the OpenUI prompt section per mode ([OpenUI artifacts](features--openui-artifacts)).

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Presentation types, `ChatReasoningPresentation`, `ChatPlanPresentation`/`ChatPlanState`, `ChatMode`/`ChatPlanAction`, `FLEET_ADAPTER_CAPABILITIES`. |
| `web/server/src/event-mapper.ts` | `emitPresentation`, event-to-presentation mapping, `computeRlmExecutionTree`, sanitizers, `reasoningFrame`. |
| `web/server/src/prime-agent-presentation.ts` | `stablePresentationId`, `upsertArtifact`, atomic `presentation.json` load/write. |
| `web/server/src/prime-bridge.ts` | `initialPresentationForSession` cold hydration, `getPresentation`, `upsertPresentationArtifact`, serialized persistence, sidecar invalidation on compaction, fork copy. |
| `web/server/src/managed-plan-presentations.ts` | Plan sidecar store: load/upsert/delete/fork-copy. |
| `web/server/src/handlers/chat.ts` | Done-frame presentation decoration, session-command synthetic done. |
| `web/server/src/handlers/chat-plan-presentation.ts` | `PUT /api/chat/session` plan-presentation upsert with id resolution. |
| `web/server/src/handlers/chat-session.ts` | `GET /api/chat/session` returning messages, plan presentations, presentation. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Revision-gated `presentation` frame and done-frame presentation merge. |
| `web/app/src/lib/pi/use-pi-chat.ts` | SSE out-of-turn presentation sync, plan-decision interception, presentation reset on delete. |
| `web/app/src/lib/pi/plan-state.ts` | `PlanModeState` machine: `applyPlanModeSelection`, `createPlanToolPart`, `resolvePlanDecision`, `PLAN_DECISION_TOOL_PREFIX`. |
| `web/app/src/lib/pi/plan-parser.ts` | `extractTodoItems`, `extractDoneSteps`, `markCompletedSteps`. |
| `web/app/src/lib/pi/plan-presentation.ts` | `hydratePlanPresentationMessages`, `planPresentationForToolCall`. |
| `web/design/src/components/fleet-pi/pi/session-insights-panel.tsx` | `deriveSessionInsights` and the insights panel. |
| `web/design/src/components/elements/fleet-reasoning-panel.tsx` | Controlled reasoning summary panel. |
| `web/design/src/components/fleet-pi/chat/fleet-pi-agent-chat.tsx` | `buildActivityItems`, reasoning presentation derivation. |
| `web/design/src/components/agents/tools/plan-tool.tsx` | Plan card with Execute/Stay/Refine. |

## Edge cases and gaps

- Revision gating is per browser snapshot: a client that missed a `presentation` frame (e.g. during a POST-owned turn, when SSE is ignored except for `presentation` and `connected`) still converges because the next `done` frame or session load carries the full object. There is no incremental/patch form; every frame is a whole snapshot.
- The empty-presentation default (`revision: 0`, four empty arrays) is returned for unknown sessions by `getPresentation`, so a request with a stale session id gets a valid but empty object rather than an error.
- Cold hydration only rebuilds `userBash`; refinements, RLM trees, goals, and artifact kinds other than bash exist after restart only if `presentation.json` survived. Deleting that file silently downgrades a session to transcript-only history.
- Plan sidecars are invalidated wholesale on compaction even when only early messages shifted; plans from the compacted prefix lose their cards by design rather than risk rebinding to wrong messages.
- Plan detection is text-pattern based: a plan without a `Plan:` header needs at least two numbered steps to be recognized, and `[DONE:n]` markers must appear verbatim in execution-turn text to advance progress.
- `plan-mode-decision-*` answers never touch the server dialog registry; if a second tab answers the same synthetic decision, tabs only converge on the next transcript reload.
- `session_resynced` rebuilds RLM state from the recovery snapshot, but user bash activity accumulated before daemon recovery relies on the persisted presentation file; the snapshot path does not carry bash history.
- Reasoning presentations are deliberately lossy: only controlled labels and bodies cross the wire, so the panel can never show provider-native thought even if an adapter upgrade exposed it.

## Related pages

- [Session presentation primitive](primitives--session-presentation) — the type contract in detail.
- [Streaming chat](features--streaming-chat) — the ring buffer and SSE channel that carry `presentation` frames.
- [Tool cards](features--tool-cards) — tool parts that feed `artifactRuns` and plan-decision interception.
- [OpenUI artifacts](features--openui-artifacts) — the `openui-html` artifact kind and its upsert endpoint.
- [Slash commands](features--slash-commands) — `/refine`, `/goal`, and other commands that mutate the presentation.
- [Event mapper](packages--web-server--event-mapper) — full mapping reference.
