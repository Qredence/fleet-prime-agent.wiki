# Session presentation

**Active contributors:** Zachary BENSALEM

## What it is

`PrimeAgentSessionPresentation` is the exact interface defined in `web/protocol/src/chat-protocol.ts`: a monotonic `revision: number` plus `sessionName?`, `thinkingLevel?`, `serviceTier?`, `goal?` (`PrimeAgentGoal`), `recap?`, `parent?` (`PrimeAgentParentSession`), `rlmTree?` (`PrimeAgentRlmTree`), and the arrays `userBash: PrimeAgentUserBash[]`, `rlmChildren: PrimeAgentRlmChild[]`, `refinements: PrimeAgentRefinement[]`, `artifactRuns: PrimeAgentArtifactRun[]`. Zod validation is `PrimeAgentSessionPresentationSchema` in `web/protocol/src/schemas/chat.ts`. It is Fleet-owned sidecar state: the daemon owns the transcript, the presentation records everything the web UI needs *besides* the transcript, so insights, artifacts, and RLM activity survive a reload without re-deriving anything from JSONL.

## Lifecycle

Creation → live updates → persistence → reload:

1. **Creation.** `createEmptyPrimeAgentSessionPresentation` (`web/server/src/prime-agent-presentation.ts`) starts a presentation at `revision: 0` with empty arrays. On session registration, `initialPresentationForSession` (`web/server/src/prime-bridge.ts`) either adopts the persisted sidecar (`loadManagedPrimePresentation`) or replays persisted `bashExecution` messages into `userBash` + `artifactRuns` with deterministic `stablePresentationId` ids.
2. **Live updates.** `web/server/src/event-mapper.ts` owns the mapper state and mutates the presentation on engine events: `session_info_changed`, `thinking_level_changed`, `service_tier_changed`, `goal_update`, `recap_update`, `rlm_child_update` (with `computeRlmExecutionTree` recomputing depth/parenting), `bash_start`/`bash_output`/`bash_end`, `refine_complete`/`refine_failed`, and `compaction_end` (which upserts a `compaction` artifact). Every mutation goes through `emitPresentation`, which increments `revision` and emits a `presentation` frame.
3. **Persistence.** `#persistPresentation` in `web/server/src/prime-bridge.ts` serializes writes per session on a promise chain and calls `writeManagedPrimePresentation`, which validates with the Zod schema and writes atomically (temp file + rename) to `<agent dir>/session-artifacts/<session id>/presentation.json` — a sibling of the `sessions/` store under `~/.prime/agent`, derived from the transcript path via `basename(sessionPath, ".jsonl")`.
4. **Terminal states.** There is none: the presentation lives as long as its sidecar. Deleting a session bumps a generation counter (dropping in-flight writes) before removing the sidecar tree; handlers can append durable artifacts out-of-band via `upsertPresentationArtifact` (used by the OpenUI artifact upsert), which bumps `revision`, dispatches, and persists.

## How code interacts with it

Producers: `web/server/src/event-mapper.ts` (all revision bumps during a run), `web/server/src/prime-bridge.ts` (`#persistPresentation`, `getPresentation`, `upsertPresentationArtifact`), `web/server/src/handlers/chat-openui-artifact.ts` (OpenUI artifacts as presentation artifacts).

Consumers: the turn stream and every session-loading handler (`chat-session`, `chat-resume`, `chat-new`) embed the current presentation in responses and `done` frames; on the client, `web/app/src/lib/pi/chat-stream-state.ts` and `web/app/src/lib/pi/use-pi-chat.ts` apply frames through a revision gate, and `web/app/src/lib/pi/use-chat-workspace-data.ts` derives the artifact runs, thinking level, and header label that `web/design/src/components/product/fleet-pi/pi/session-insights-panel.tsx` and the artifacts panel render.

## Invariants

- **Revisions never regress.** Presentation frames can arrive out of order (NDJSON turn stream and SSE replay run in parallel), so both client sinks drop any presentation whose `revision` is not strictly greater than the current one; a terminal `done` frame adopts its embedded presentation only when newer.
- **Writes are serialized and never stale.** Per-session write chains order the atomic temp+rename writes, and generation counters drop queued writes after a session is replaced or deleted.
- **Persistence failures degrade gracefully.** A failed sidecar write dispatches a one-time non-fatal `state` notice ("Some Fleet session details could not be saved…"); the transcript is unaffected and writes are retried on later mutations.
- **Deterministic ids.** All record ids come from `stablePresentationId` (FNV-1a over a sanitized seed), so retries of the same artifact upsert are idempotent — equal artifacts short-circuit without a revision bump.
- **Schema-gated at both ends.** Loads use `safeParse` (a corrupt sidecar is treated as absent); writes `parse` before hitting disk.

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | `PrimeAgentSessionPresentation` and all nested types. |
| `web/protocol/src/schemas/chat.ts` | `PrimeAgentSessionPresentationSchema`. |
| `web/server/src/prime-agent-presentation.ts` | Empty-presentation factory, `stablePresentationId`, `upsertArtifact`, atomic load/write of `presentation.json`. |
| `web/server/src/event-mapper.ts` | All live mutations and `emitPresentation` revision bumps. |
| `web/server/src/prime-bridge.ts` | Persistence orchestration (`#persistPresentation`, generations), `upsertPresentationArtifact`. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Client revision gate (`applyChatStreamEvent`). |
| `web/app/src/lib/pi/use-pi-chat.ts` | SSE presentation handler with the same gate; hydration on load/resume. |

## Where next

- [Chat stream event](primitives--chat-stream-event) — the frames that carry presentation snapshots.
- [Session presentation feature](features--session-presentation) — panels and derived UI.
- [Web API](api--web-api) — the endpoints that return or accept presentations (`PUT /api/chat/session`, `PUT /api/chat/artifacts`).
