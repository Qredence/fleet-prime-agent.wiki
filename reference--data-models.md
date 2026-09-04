# Data models

**Active contributors:** Zachary BENSALEM

The contract package `web/protocol/src/` owns nearly every type below. TypeScript sources are the `*.ts` files; Zod schemas live in `web/protocol/src/schemas/` (`web/protocol/src/schemas/chat.ts`, `web/protocol/src/schemas/catalog.ts`, `web/protocol/src/schemas/settings.ts`, `web/protocol/src/schemas/shared.ts`, `web/protocol/src/schemas/misc.ts`, `web/protocol/src/schemas/z.ts`) and are re-exported by `web/protocol/src/chat-protocol.zod.ts`. `web/protocol/src/fleet-contract.ts` carries its own Zod-first layer.

## Type families

**Stream frames.** `ChatStreamEvent` (`web/protocol/src/chat-protocol.ts`) — the full union is tabled on [chat stream event](primitives--chat-stream-event): turn/lifecycle frames (`start`, `delta`, `tool`, `state`, `queue`, `plan`, `done`, `error`), session-specific frames (`presentation`, `message`, `payload`, `reasoning`, `rlm`, `compaction`, `retry`), and the legacy `thinking` frame.

**Engine event kinds.** What `web/server/src/event-mapper.ts` consumes from the connection, grouped:
- Core agent-loop events: `agent_start`, `agent_end`, `turn_start`, `turn_end`, `message_start`, `message_update`, `message_end`, `tool_execution_start`, `tool_execution_update`, `tool_execution_end`, and the provider-stream events (`start`, `text_delta`, `text_start`/`text_end`, `thinking_start`/`thinking_delta`/`thinking_end`, `toolcall_start`/`toolcall_delta`/`toolcall_end`, `error`, `done`).
- Session-specific events: `compaction_start`/`compaction_end`, `auto_retry_start`/`auto_retry_end`, `rlm_child_update`, `bash_start`/`bash_output`/`bash_end`, `refine_complete`/`refine_failed`, `recap_update`, `goal_update`, `session_info_changed`, `thinking_level_changed`, `service_tier_changed`, `auth_stale`, `session_action_update`, `ipython_sent_agent_message`.
- Connection-level events: `session_event`, `session_replaced`, `session_resynced`, `extension_ui_request`, `extension_error`, `side_question_event`, `session_status`, `connection_status`, `heartbeats_changed`, `closed`.

**Messages and parts.** `ChatMessage` (`web/protocol/src/chat-types.ts`): `id`, `role` (`user` | `assistant`), `parts: ChatMessagePart[]`, optional `createdAt`, `source?: "local"` (web-only echo — never persisted, never sent to the agent). Parts: `ChatTextPart`, `ChatErrorPart`, `ChatImagePart`, `ChatPayloadPart`, and `ChatToolPart` — a loose record whose `state` walks `input-streaming` → `output-available` / `output-error` and whose `type` is the `tool-` prefixed tool card type. `ChatToolCategory` is `kernel | system | mcp | rlm | plan | question | custom`. The strict contract twin, `ChatToolPart` in `web/protocol/src/fleet-contract.ts` (exported as `FleetChatToolPart`), is a Zod discriminated union over `kind`: `shell`, `ipython`, `file`, `search`, `mcp`, `plan`, `todo`, `generic`; `ChatEvent` in `web/protocol/src/fleet-contract.ts` is a 14-member Zod union (text, reasoning, lifecycle, tool, approval, question, plan, todo, citation, attachment, openui, completion, interruption, error).

**Session models.** `ChatSessionMetadata` (`sessionId?`, `projectId?`, `openUI?`) on requests; `ChatSessionResponse` returns `session`, `messages`, `planPresentations`, `presentation`, optional `sessionReset`; `ChatSessionInfo` (and `SessionSummary` in `web/protocol/src/fleet-contract.ts`) for lists with `status: "idle" | "running" | "interrupted" | "failed"`. `SessionIdSchema` and `ProjectIdSchema` (max 160 chars, `^[A-Za-z0-9][A-Za-z0-9._:-]*$`) gate every id on the wire; `ProjectId` is documented as opaque and server-owned — the browser must never infer a path from it. `ProjectSummary`, `ProjectListResponse`, `ProjectDirectoryEntry` (opaque, expiring `directoryToken`s), `ProjectCreateRequest`, `ProjectForkRequest`/`Response` round out the project family.

**Provider catalog.** `web/protocol/src/provider-catalog.ts`: `PiProviderCredentialEntry` and the `PI_PROVIDER_CATALOG` literal (16 rows, each with `id`, `name`, `envVarName`, optional `authType`); `INFRA_PROVIDER_IDS` (daytona, daytona-target, and the OCC base-URL/model companions) excluded from credential UI and env scrubbing; `PI_LLM_RUNTIME_PROVIDER_IDS` (36 ids mirrored from pi-ai's env map); instance-id helpers — `custom+<slug>` (`CUSTOM_PROVIDER_ID_PREFIX`, `isCustomProviderId`) and `openai-chat-completions+<slug>` (`OCC_INSTANCE_ID_PREFIX`, `isOccProviderId`), `toInstanceSlug`/`allocateProviderId`; `PiCustomProviderApi` = `openai-completions | openai-responses | anthropic-messages | google-genai`; `PROVIDER_ENV_SCRUB_VAR_NAMES` for the Vercel scrub list. `web/server/src/prime-provider-env-map.ts` mirrors pi-ai's private `envMap` for UI hints. Model gating: `ModelPatternCandidate`, `isModelPatternEnabled`, `modelMatchesPattern` with glob (`*`/`?`) or exact matching and `:<thinkingLevel>` suffix stripping (`web/protocol/src/model-patterns.ts`).

**OpenUI artifacts.** `OpenUIHtmlArtifactPayload` (`title`, `document`) with `MAX_OPENUI_HTML_ARTIFACT_BYTES = 1_048_576` (`web/protocol/src/openui-artifact.ts`); `validateAndNormalizeOpenUIHtmlArtifact` injects a canonical CSP meta and rejects forbidden elements, external resources, network APIs, and unsafe schemes. `PrimeAgentArtifactKind` includes `openui-html` alongside `bash`, `ipython`, `mcp`, `generic`, `diff`, `rlm`, `recap`, `refinement`, `compaction`. Generated signatures and prompt live in `web/protocol/src/openui-signatures.ts`, `web/protocol/src/openui-schema.generated.json`, and `web/protocol/src/openui-prompt.ts`.

**Fleet contract limits.** `web/protocol/src/fleet-contract.ts` also fixes: `MAX_ATTACHMENT_BYTES` (25 MiB), `MAX_TURN_ATTACHMENT_BYTES` (100 MiB), `RightPanelId` = `resources | workspace | artifacts | session-insights`, `WorkspaceRelativePathSchema` (contained, no `..`), `ChatAttachment` = `workspace` | `upload` discriminated union, and `OpenUIAction`.

**Presentation types.** `PrimeAgentSessionPresentation` and its nested `PrimeAgentGoal`, `PrimeAgentParentSession`, `PrimeAgentRlmTree`/`RlmNode`/`RlmChild`, `PrimeAgentUserBash`, `PrimeAgentRefinement`(+`Edit`), `PrimeAgentArtifactRun`/`PrimeAgentArtifact` (`web/protocol/src/chat-protocol.ts`) — lifecycle on [session presentation](primitives--session-presentation). Plan cards: `ChatPlanPresentation` (`assistantMessageId`, optional `clientMessageId`, `state: ChatPlanState` with `mode`, `executing`, `pendingDecision`, `completed`, `total`, `todos: ChatPlanTodo[]`).

## Relationships

```mermaid
graph TD
    CR["ChatRequest<br/>+ ChatAttachment"] -->|"POST /api/chat"| H["web/server handlers<br/>zod-validated requests"]
    H --> PB["PrimeBridge / event mapper"]
    PB -->|"emits"| CSE["ChatStreamEvent union<br/>start · delta · tool · state · plan · queue<br/>compaction · retry · rlm · reasoning · payload<br/>presentation · message · done · error"]
    CSE -->|"carries"| MSG["ChatMessage + parts<br/>ChatToolPart states"]
    CSE -->|"carries"| PRES["PrimeAgentSessionPresentation<br/>revision + userBash · rlmChildren ·<br/>refinements · artifactRuns"]
    CSE -->|"done embeds"| PRES
    MSG -->|"tool parts upsert"| ART["PrimeAgentArtifactRun / Artifact"]
    PRES --> ART
    PP["ChatPlanPresentation"] -->|"upsert via PUT /api/chat/session"| H
    H --> PC["ChatProviderInfo<br/>catalog + custom+slug / OCC+slug"]
    PC --> MI["ChatModelInfo<br/>+ model patterns (globs)"]
    ART -->|"kind: openui-html"| OUI["OpenUIHtmlArtifactPayload"]
    FC["FleetContract: SessionId · ProjectId · RightPanelId<br/>MAX_ATTACHMENT_BYTES · ChatAttachment"] -->|"gates"| CR
    FC -->|"gates"| PP
```

## Zod validation split

The server validates requests: every handler parses its body/query with a schema from `web/protocol/src/schemas/` (`ChatRequestSchema`, `ChatSettingsUpdateRequestSchema`, `ChatProviderUpdateRequestSchema`, `ProjectCreateRequestSchema`, …) before touching the bridge. The client validates responses and frames: `fetchValidatedJson` wraps every REST call in `web/app/src/lib/pi/chat-client.ts`, and `readChatStream` applies `ChatStreamEventSchema` to structural frames (`web/app/src/lib/pi/chat-fetch.ts` — `delta` and legacy frames take the unvalidated fast path). Presentation and plan sidecars are validated on both load (`safeParse`, corrupt means absent) and write (`parse`) in `web/server/src/prime-agent-presentation.ts` and `web/server/src/managed-plan-presentations.ts`.
