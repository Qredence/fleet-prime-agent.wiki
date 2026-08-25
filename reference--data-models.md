# Data models

The canonical shapes that cross subsystem boundaries. Depth on the two wire
primitives lives in the dedicated pages
[AgentMessage](primitives--agent-message) and
[ChatStreamEvent](primitives--chat-stream-event); this page is the
field-level reference.

## AgentMessage (engine conversation unit)

Declared in `packages/agent/src/types.ts`:

```ts
export type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

`Message` comes from `packages/ai/src/types.ts` and is a three-role union.
All timestamps are Unix milliseconds.

| Role | Fields | Content parts |
| --- | --- | --- |
| `UserMessage` (`role: "user"`) | `content`, `timestamp` | `string` or `(TextContent \| ImageContent)[]` |
| `AssistantMessage` (`role: "assistant"`) | `api`, `provider`, `model`, `responseModel?`, `responseId?`, `usage`, `stopReason` (`stop \| length \| toolUse \| error \| aborted`), `stopReasonRaw?`, `errorMessage?`, `diagnostics?`, `timestamp` | `(TextContent \| ThinkingContent \| ToolCall)[]` |
| `ToolResultMessage` (`role: "toolResult"`) | `toolCallId`, `toolName`, `details?`, `isError`, `timestamp` | `(TextContent \| ImageContent)[]` |

Content part shapes (`packages/ai/src/types.ts`):

| Part | Fields |
| --- | --- |
| `TextContent` | `{type: "text", text, textSignature?}` |
| `ThinkingContent` | `{type: "thinking", thinking, thinkingSignature?, redacted?, phase?: "commentary" \| "final_answer"}` |
| `ImageContent` | `{type: "image", data (base64), mimeType}` |
| `ToolCall` | `{type: "toolCall", id, name, arguments: Record<string, any>}` |

The second union branch is upstream's extension point: apps declaration-merge
into `CustomAgentMessages`. The coding agent registers four extra roles in
`packages/coding-agent/src/core/messages.ts` — `bashExecution` (the `!`
command), `custom`, `branchSummary`, `compactionSummary`. UI-only roles must
be filtered/converted by `convertToLlm` before reaching a provider.

## JSONL transcript entries

One session is one `<sessionId>.jsonl` under the sessions dir
(`~/.prime/agent/sessions/` unless redirected; see
[Configuration](reference--configuration)). Every line is JSON; the first line is the
header, all later lines are entries.

Header (`SessionHeader`, `packages/coding-agent/src/core/session-manager.ts`):

```ts
{ type: "session", version?: number, id: string, timestamp: string,
  cwd: string, parentSession?: string, rlmDepth?: number, git?: GitContext }
```

Every entry extends the envelope `SessionEntryBase`:

```ts
{ type: string, id: string, parentId: string | null, timestamp: string }
```

`parentId` chains entries into a tree; forks create sibling chains, resume
replays them. Entry types:

| `type` | Extra fields |
| --- | --- |
| `message` | `message: AgentMessage` |
| `thinking_level_change` | `thinkingLevel: string` |
| `service_tier_change` | `serviceTier` |
| `model_change` | `provider`, `modelId` |
| `compaction` | `summary`, `firstKeptEntryId`, `tokensBefore`, `details?`, `fromHook?`, `customInstructions?` |
| `branch_summary` | `fromId`, `summary`, `details?`, `fromHook?` |
| `custom` | `customType`, `data?` |
| `child_usage_attributed` | `targetId`, `childUsage`, `aggregateUsage`, `origin?: "spawn_task" \| "agent_message" \| "direct_user"` |
| `label` | `targetId`, `label?` |
| `session_info` | `name?` |
| `session_state` | `state: {status: "active" \| "archived" \| "crash"}` |
| `agent_status` | `status: {summary, taskState?: "needs_input" \| "completed", basedOnMessageCount}` |
| `git_state` | `git: GitContext` |
| `custom_message` | `customType`, `content: string \| (TextContent \| ImageContent)[]`, `details?`, `display` |

## ChatStreamEvent union (web protocol)

Browser-facing frame union declared as TypeScript in
`web/protocol/src/chat-protocol.ts` and mirrored member-for-member by zod
schemas in `web/protocol/src/schemas/chat.ts` (`ChatStreamEventSchema`). One
turn = NDJSON lines of this union on `POST /api/chat`, plus SSE replay of the
same frames.

| Member | Key fields |
| --- | --- |
| `start` | `id`, `runId`, `sessionId`, `requestKind?: "session-command"`, `sessionReset?`, `diagnostics?`, `adapterCapabilities?: {protocolVersion, schemaRevision, features}` |
| `delta` | `text`, `messageId?` |
| `tool` | `part: ChatToolPart`, `messageId?` |
| `plan` | `mode`, `executing`, `completed`, `total`, `message?`, `state: ChatPlanState` |
| `state` | `state.name`: `agent_start/end/settled`, `turn_start/end`, `message_start/end` (+ `message?`) |
| `queue` | `steering: string[]`, `followUp: string[]` |
| `thinking` | legacy raw-thinking frame; never persisted, current adapters do not emit it |
| `presentation` | `sessionId`, `presentation: PrimeAgentSessionPresentation` (revision-gated snapshot) |
| `message` | `message: ChatMessage` (finalized user / image-bearing assistant message) |
| `reasoning` | `presentation: ChatReasoningPresentation` (gated on `reasoning-summary-v1` capability) |
| `compaction` | `phase: start` (`reason`) / `phase: end` (+ `aborted`, `willRetry`, `errorMessage?`) |
| `retry` | `phase: start` (`attempt`, `maxAttempts`, `delayMs`) / `phase: end` (+ `success`, `attempt`, `finalError?`) |
| `done` | `runId`, `message`, `sessionId` (+ optional `requestKind`, `sessionReset`) |
| `error` | `message`, `runId?` |

Browser-side message shape: `ChatMessage` = `{id, role: "user" \|
"assistant", parts: ChatMessagePart[], createdAt?, experimental_attachments?}`
where parts are `text`, `error`, `image`, or passthrough `ChatToolPart`.
Full lifecycle rules are in [ChatStreamEvent](primitives--chat-stream-event).

## Zod schema organization (web/protocol/src/schemas/)

Schemas live per domain file; `web/protocol/src/chat-protocol.zod.ts`
re-exports every exported schema. All fragments import `z` from
`schemas/shared.ts`, which registers the `.openapi()` extension (zod 4 +
`@asteasolutions/zod-to-openapi`) before any other module evaluates.

| File | Contents |
| --- | --- |
| `shared.ts` | patched `z`, enums (`ChatModeSchema` = agent/plan/harness, `ChatPlanActionSchema`, `ChatThinkingLevelSchema`, `ChatTransportSchema`, `ChatDeliveryModeSchema`), primitives (`nonEmptyStringSchema`, int helpers), `ChatPackageSourceSchema` |
| `chat.ts` | request/response schemas plus the full stream-event union, `PrimeAgent*` presentation schemas, plan/todo schemas |
| `catalog.ts` | models, providers + OAuth login, resources, slash commands, workspace tree/file/browse responses |
| `settings.ts` | `ChatPiSettingsSchema` (editable engine settings subset), `ChatPiSettingsUpdateSchema` (`.strict()` partial), settings response with `updateImpact` |
| `fleet-contract.ts` | id constraints (`SessionIdSchema`, `ProjectIdSchema` — `[A-Za-z0-9][A-Za-z0-9._:-]*`, max 160), project/session summaries, attachments, workspace-path validation, `ChatToolPart` discriminated union (shell/ipython/file/search/mcp/plan/todo/generic), legacy `ChatEvent` union, limits |
| `misc.ts` | `ErrorResponseSchema`, `HealthResponseSchema` |

## Persisted fleet records

Three record families persist next to transcripts (all paths relative to the
sessions dir of a session's workspace):

### Attachments (`web/server/src/managed-attachments.ts`)

Directory `<sessionsDir>/../session-attachments/<sessionId>/`. Each upload is
a UUID-named data file with sanitized name/extension plus an
`<attachmentId>.json` metadata sidecar:

```ts
// UploadedAttachment (web/protocol/src/fleet-contract.ts)
{ kind: "upload", attachmentId: uuid, name (<=512 chars),
  mimeType (<=255), size <= MAX_ATTACHMENT_BYTES }
```

Limits enforced at store and validate time: 25 MiB per attachment
(`MAX_ATTACHMENT_BYTES`), 100 MiB per turn across uploads
(`MAX_TURN_ATTACHMENT_BYTES`); size re-verified against the file on disk.
Workspace attachments are references, not copies:
`{kind: "workspace", relativePath, name, mimeType?}` with path-containment
checks.

### Plan presentations (`web/server/src/managed-plan-presentations.ts`)

File `session-plan-presentations/<sessionId>/presentations.json` — an array
validated item-by-item against `ChatPlanPresentationSchema`; invalid items
are dropped on load:

```ts
// ChatPlanPresentation (upserted via PUT /api/chat/plan-presentation)
{ assistantMessageId: string, clientMessageId?: string,
  state: ChatPlanState }
// ChatPlanState
{ mode: "agent" | "plan" | "harness", executing: boolean,
  pendingDecision: boolean, completed: number, total: number,
  todos: {step: number, text: string, completed: boolean}[],
  message?: string }
```

Upserts key on `assistantMessageId`; fork/duplicate rewrites ids to the
forked session's `${sessionId}-mN` indexing and drops out-of-range records.

### Prime Agent presentation (`web/server/src/prime-agent-presentation.ts`)

File `presentation.json` inside the session artifact dir
(`<sessionsDir>/../session-artifacts/<sessionId>/`, or the engine-managed
artifact dir when available). Written atomically (tmp file + rename),
validated by `PrimeAgentSessionPresentationSchema`:

```ts
{ revision: number,            // monotonic; gates replay
  sessionName?: string, thinkingLevel?, serviceTier?,
  goal?: PrimeAgentGoal, recap?: string,
  userBash: PrimeAgentUserBash[],
  rlmChildren: PrimeAgentRlmChild[],
  refinements: PrimeAgentRefinement[],
  artifactRuns: {id, runId, artifacts: PrimeAgentArtifact[],
                 startedAt?, endedAt?}[] }
```

Artifact kinds: `bash | ipython | mcp | generic | diff | rlm | recap |
refinement`; statuses `running | success | error | cancelled`. Record ids are
deterministic FNV-hashed `stablePresentationId(seed)` values so browser keys
stay stable without leaking session internals. Emitted to the browser as
immutable `presentation` frames and returned hydrated in
`GET /api/chat/session`.

## Settings schema organization

Engine-side `Settings` is a TypeScript interface only (see
[Configuration](reference--configuration)); there is no runtime schema in the
engine. The web surface defines its own zod contract:
`ChatPiSettingsSchema` exposes exactly the fields the Settings UI may edit
(compaction, default model/provider/thinking level, delivery modes,
transport, resource arrays, retry), and `ChatPiSettingsUpdateSchema` is its
strict partial for PATCH `/api/chat/settings`. Responses carry `diagnostics`,
`effective`, `project`, `projectPath`, and `updateImpact`
(`newSessionRecommended`, `resourceReloadRequired`).
