# Session presentation

Active contributors: Zachary BENSALEM

`PrimeAgentSessionPresentation` is the durable, browser-safe record of
session-level detail that does not belong in the message transcript: user Bash
runs, recursive subagent (RLM) trees, refinements, goal progress, recap text,
and technical artifacts grouped per run. It is defined in
`web/protocol/src/chat-protocol.ts`, mutated by the event mapper, persisted by
the bridge as `presentation.json`, and shipped to the browser in
`presentation` frames and terminal `done` frames.

This page covers the type contract. For the panels and UX built on top of it,
see [Session presentation UX](features--session-presentation). Frame
transport is covered in [ChatStreamEvent](primitives--chat-stream-event).

## Top-level shape

| Field | Type | Meaning |
| --- | --- | --- |
| `revision` | `number` (int >= 0) | Monotonic counter bumped on every `emitPresentation`; the browser ignores frames whose revision is not greater than the current one. |
| `sessionName` | `string?` | Engine-assigned session label. |
| `thinkingLevel` | `ChatThinkingLevel?` | `off` \| `minimal` \| `low` \| `medium` \| `high` \| `xhigh` \| `max`. |
| `serviceTier` | `ChatServiceTier?` | `auto` \| `default` \| `flex` \| `scale` \| `priority` \| `null`. |
| `goal` | `PrimeAgentGoal?` | Autonomous goal state (see below). |
| `recap` | `string?` | Session recap text. |
| `parent` | `PrimeAgentParentSession?` | Back-reference when this session is a subagent branch. |
| `rlmTree` | `PrimeAgentRlmTree?` | Computed hierarchy over `rlmChildren`. |
| `userBash` | `Array<PrimeAgentUserBash>` | Required (may be empty). |
| `rlmChildren` | `Array<PrimeAgentRlmChild>` | Required (may be empty). |
| `refinements` | `Array<PrimeAgentRefinement>` | Required (may be empty). |
| `artifactRuns` | `Array<PrimeAgentArtifactRun>` | Required (may be empty). |

The empty value is `revision: 0` with four empty arrays
(`createEmptyPrimeAgentSessionPresentation`).

## Type family

### PrimeAgentUserBash

Normalized record of one user-invoked Bash execution (`bash_start` /
`bash_output` / `bash_end` engine events).

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | `stablePresentationId("user-bash:<runId>")`. |
| `runId` | `string` | Engine run id, or a deterministic fallback derived from session + sequence + command. |
| `command` | `string` | The executed command line. |
| `output` | `string` | Accumulated output, tail-bounded by `truncateTail` (upstream). |
| `status` | `PrimeAgentArtifactStatus` | `running` \| `success` \| `error` \| `cancelled`. `error` when `errorMessage` is set or exit code is nonzero. |
| `exitCode` | `number?` | Process exit code when finished. |
| `cancelled`, `truncated`, `excludeFromContext` | `boolean` | Required flags; `excludeFromContext` marks runs kept out of the agent context. |
| `errorMessage` | `string?` | Failure detail. |
| `startedAt`, `endedAt` | `number`, `number?` | Epoch millis. |

### RLM types

`PrimeAgentRlmChild` is one subagent task from `rlm_child_update` events,
sanitized by `safeRlmChild` (whitelisted fields only).

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Child identity; used for upsert (replace-by-id). |
| `parentId` | `string?` | Parent child id for nested trees; absent means direct child of the root session. |
| `activeSessionId`, `sessionName`, `model` | `string?` | Subagent session metadata. |
| `label` | `string` | Display label (the task description). |
| `status` | enum | `queued` \| `running` \| `done` \| `error` \| `cancelled`. |
| `durationMs`, `toolUseCount`, `tokenCount` | numbers | Progress stats. |
| `answerPreview`, `recap`, `error` | `string?` | Result/error summaries. |
| `activity` | `{ kind: "waiting" \| "writing" \| "executing", toolName? }?` | Current activity for live indicators. |
| `repliedSinceTask` | `boolean?` | Whether the child has answered since its last task. |
| `depth` | `int >= 1?` | Assigned by tree computation. |
| `childrenIds` | `string[]?` | Assigned by tree computation. |
| `timestamp` | `number` | When the mapper observed the update. |

`PrimeAgentRlmNode` is `PrimeAgentRlmChild` with required `depth` and
`childrenIds`. `computeRlmExecutionTree` in `event-mapper.ts` builds the
`PrimeAgentRlmTree` (`rootSessionId`, `nodes` map, `rootChildrenIds`, optional
`activeNodeId`): children with a known `parentId` attach under that node,
everything else hangs off the root, then a BFS assigns depths. Children whose
parent is unknown stay at the root level.

### PrimeAgentRefinement and PrimeAgentRefinementEdit

Outcome of a `/refine` session command (`refine_complete` / `refine_failed`),
sanitized by `safeRefinement`.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Refinement id (deterministic on failure). |
| `summary`, `rationale`, `expectedOutcome` | `string` | Human-readable outcome. |
| `scope` | `"local" \| "global"?` | Edit scope. |
| `rollbackOf` | `string?` | Set when the refinement reverts another. |
| `edits` | `Array<PrimeAgentRefinementEdit>` | Individual edits. |
| `status` | `"success" \| "error"` | Terminal status. |
| `error` | `string?` | Failure message. |
| `timestamp` | `number` | Epoch millis. |

Each `PrimeAgentRefinementEdit` has `action` (`create`/`update`/`delete`),
`kind`, `id`, optional `title`/`content`/`reason`/`before`/`after`, `applied`,
and optional `error`.

### PrimeAgentGoal

Autonomous goal state from `goal_update` events, sanitized by `safeGoal`.

| Field | Type | Meaning |
| --- | --- | --- |
| `active` | `boolean` | Whether a goal is attached. |
| `status` | enum | `idle` \| `active` \| `paused` \| `budget_limited` \| `complete` \| `error`. |
| `goalId`, `objective` | `string?` | Identity and goal text. |
| `tokenBudget` | `int > 0?` | Configured budget. |
| `tokensUsed`, `timeUsedSeconds`, `continuationsUsed` | numbers | Required consumption counters. |
| `createdAt`, `updatedAt` | `number?` | Epoch millis. |
| `lastReason`, `lastError` | `string?` | Latest pause/error explanation. |

### PrimeAgentArtifact and PrimeAgentArtifactRun

Technical artifacts grouped by engine run. Kinds: `bash`, `ipython`, `mcp`,
`generic`, `diff`, `rlm`, `recap`, `refinement`, `compaction`, `openui-html`.
Statuses: `running`, `success`, `error`, `cancelled`.

| Field (Artifact) | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Deterministic `stablePresentationId` seed so re-emission is idempotent. |
| `runId` | `string` | Owning run (falls back to session id). |
| `sourceMessageId`, `sourceToolCallId` | `string?` | Provenance links into the transcript. |
| `kind`, `title`, `status` | enums + string | Classification and label. |
| `input`, `output` | `unknown?` | Arbitrary browser-safe payload. Producers build these from explicit field selection and sanitizers (`safeRlmChild`, selected bash/compaction fields); transcript payload parts additionally pass through `browserSafePayload` redaction. |
| `timestamp` | `number` | Epoch millis. |

| Field (ArtifactRun) | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | `stablePresentationId("artifact-run:<runId>")`. |
| `runId` | `string` | Groups its artifacts. |
| `artifacts` | `Array<PrimeAgentArtifact>` | Ordered artifacts. |
| `startedAt` | `number?` | First artifact timestamp. |
| `endedAt` | `number?` | Set when any artifact leaves `running`. |

`PrimeAgentParentSession` (`activeSessionId?`, `sessionId?`, `nodeId?`,
`childId?`) links a subagent branch back to its parent.

## Where it is produced

All production happens in `web/server/src`.

| Source | Produces |
| --- | --- |
| `event-mapper.ts` `emitPresentation` | Every presentation frame: bumps `revision`, stores the new snapshot in mapper state, wraps it in a `presentation` frame. |
| `event-mapper.ts` session events | `session_info_changed` (name), `thinking_level_changed`, `service_tier_changed`, `goal_update`, `recap_update`, `refine_complete`/`refine_failed`, `bash_start`/`bash_output`/`bash_end`, `rlm_child_update` (children + tree + artifact), `compaction_end` (compaction artifact), `session_resynced` (parent + children rebuilt from the snapshot). |
| `prime-agent-presentation.ts` `stablePresentationId` | Deterministic ids: sanitized seed (max 96 chars) plus an FNV-1a hash suffix in base36, so replays and retries upsert instead of duplicate. |
| `prime-agent-presentation.ts` `upsertArtifact` | Pure merge used by the mapper and bridge: artifacts merge by `id` inside a run; runs merge by `runId`. |
| `prime-bridge.ts` `initialPresentationForSession` | Cold-session rebuild: seeded from `loadManagedPrimePresentation`, else scans persisted transcript `bashExecution` messages into `userBash` entries plus matching bash artifacts. |
| `prime-bridge.ts` `upsertPresentationArtifact` | Handler-driven upsert (currently the OpenUI artifact route); idempotent via `presentationArtifactsEqual`, persists and dispatches a `presentation` frame. |

## Where it is persisted

`presentation.json` beside the engine session store. Given a transcript path
`<store>/<sessionId>.jsonl`, the file lives at the store's parent directory
plus `session-artifacts/<sessionId>/presentation.json`
(`presentationPath` in `web/server/src/prime-agent-presentation.ts`). With the
default agent dir this is `~/.prime/agent/sessions/<id>.jsonl` for the
transcript and `~/.prime/agent/session-artifacts/<id>/presentation.json` for
the presentation. The session store itself is resolved by
`sessionDirectoryForCwd` in `web/server/src/daemon-runtime.ts` (honoring
`PRIME_AGENT_SESSION_DIR` overrides).

- Writes are validated with `PrimeAgentSessionPresentationSchema.parse`,
  written to a temp file, then atomically renamed.
- Loads use `safeParse`; corrupt or missing files yield `undefined`, and the
  bridge falls back to the transcript rebuild.
- The bridge serializes writes per session (`#presentationWrites` promise
  chain with a generation guard) so out-of-order events never persist stale
  revisions. Write failures dispatch a one-time warning `state` frame and do
  not affect the transcript.
- On registration the bridge persists the initial presentation so every
  session has a file even before the first event.

## Where it is consumed

| Consumer | How |
| --- | --- |
| `presentation` frames | Ring-buffered and streamed like any other frame; the browser reducer and the SSE hook both apply them only when `revision` increased. |
| `done` frames | The NDJSON handler attaches `bridge.getPresentation(sessionId)` to every non-reset terminal frame, so a turn's final state arrives with its completion. |
| Session endpoints | `GET /api/chat/session`, resume, and new-session responses include `presentation` (and default it to the empty value via the response schema). |
| OpenUI artifact upsert | `PUT /api/chat/artifacts` returns the artifact and updated presentation. |
| Browser state | `web/app/src/lib/pi/chat-stream-state.ts` keeps it in `ChatStreamSnapshot.presentation`; `use-pi-chat.ts` syncs it from SSE out-of-turn pushes. |
| Panels | Session insights (goal, refinement and RLM stats, recap, thinking level in `web/design/src/components/fleet-pi/pi/session-insights-panel.tsx`), artifacts panel (`prime-agent-artifacts.ts` derives artifact views from `artifactRuns`), session label from `sessionName` in `use-chat-view.ts`. |

## Zod validation

All members have schemas in `web/protocol/src/schemas/chat.ts`:
`PrimeAgentSessionPresentationSchema`, `PrimeAgentUserBashSchema`,
`PrimeAgentRlmChildSchema`, `PrimeAgentRlmNodeSchema` (child schema extended
with required `depth`/`childrenIds`), `PrimeAgentRlmTreeSchema`,
`PrimeAgentRefinementSchema`, `PrimeAgentRefinementEditSchema`,
`PrimeAgentGoalSchema`, `PrimeAgentParentSessionSchema`,
`PrimeAgentArtifactSchema`, `PrimeAgentArtifactRunSchema`. The response schema
(`ChatSessionResponseSchema`) defaults the presentation to the empty value
when absent.

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | All presentation types and frame carriers (`ChatPresentationEvent`, done-frame `presentation`). |
| `web/protocol/src/schemas/chat.ts` | Zod schemas for the whole type family. |
| `web/server/src/event-mapper.ts` | Event-to-presentation mapping, `emitPresentation`, `computeRlmExecutionTree`, sanitizers (`safeRlmChild`, `safeGoal`, `safeRefinement`). |
| `web/server/src/prime-agent-presentation.ts` | `stablePresentationId`, `upsertArtifact`, empty-presentation factory, `presentation.json` load/write. |
| `web/server/src/prime-bridge.ts` | Initial rebuild, serialized persistence, `getPresentation`, `upsertPresentationArtifact`. |
| `web/app/src/lib/pi/chat-stream-state.ts` | Browser revision-gated reducer state. |
| `web/design/src/components/fleet-pi/pi/prime-agent-artifacts.ts` | Artifact view derivation for the artifacts panel. |

## Related pages

- [ChatStreamEvent](primitives--chat-stream-event) for the frames that carry this type
- [Primitives index](primitives)
- [Session presentation UX](features--session-presentation)
- [Web protocol package](packages--web-protocol)
- [Web API](api--web-api)
