# Tool cards

Active contributors: Zachary BENSALEM

Every tool execution in a chat turn surfaces as a `ChatToolPart` inside an assistant message, rendered as a dedicated card. The adapter server names and categorizes each part from the raw engine tool name, drives its state machine across the stream, and turns interactive engine questions into special `tool-Question` parts backed by a server-side pending-dialog registry. This page covers the wire-level lifecycle and the question/answer round trip; the browser-side rendering dispatch (specialized cards, MCP parsing, the BEUI normalizer, nested sub-agent grouping) is covered in [Web design tool cards](packages--web-design--tool-cards).

## Purpose

From the user's point of view: watch a command run with a spinner and elapsed time, see its output or error inline when it finishes, answer engine questions (option pickers, confirmations, free-text, multi-question forms) from the composer bar without losing the transcript context, and approve or reject permission-gated tool runs. Behind it, a deterministic naming scheme keeps card titles stable (`bash` → "Bash", `ipython` → "IPython", `mcp__github_create_issue` → "Create Issue" on server "github") and a category tag lets the UI route cards to the right renderer without pattern-matching names.

## How it works

### Naming and categorization

`web/server/src/event-mapper.ts` converts engine tool names into wire identities:

- `makeToolType(name)` returns `tool-Thinking` for `thinking` and `tool-${toPascalCase(name)}` otherwise. `toPascalCase` splits on `_`, `-`, and whitespace, special-cases `ipython` → `IPython`, and uppercases lowercase words of three letters or fewer (so `rlm` → `RLM`, `mcp` → `MCP`).
- `categorizeTool(name)` assigns one of the `ChatToolCategory` values defined in `web/protocol/src/chat-types.ts` and a normalized `toolName` (plus `serverName` for MCP tools):

| Engine name | Category | Normalized toolName |
| --- | --- | --- |
| `ipython`, `jupyter` | `kernel` | `ipython` |
| `bash`, `sh`, `terminal` | `system` | `bash` |
| `edit`, `edit_file`, `write`, `write_file`, `read`, `read_file`, `glob`, `grep` | `system` | original name |
| names starting with `tool-question`, plus `question`, `ask_question` | `question` | `ask_question` |
| names starting with `plan` or `todo` | `plan` | original name |
| `task`, `agent`, `rlm`, names starting with `subagent` | `rlm` | original name |
| `mcp__<server>_<name>` or any name containing `/` | `mcp` | remainder after the server segment, `serverName` split out |
| everything else | `custom` | original name |

Order matters: `plan`/`todo` and `task`/`agent` are matched before the MCP branch, so an MCP tool named `mcp__github_plan_write` still categorizes as `mcp` only because it starts with `mcp__` — plain `plan_write` is `plan`, not `custom`. Both `category` and `toolName`/`serverName` travel on every tool frame so the browser never re-derives them.

### The part state machine

Engine `tool_execution_*` events map to `tool` frames carrying one `ChatToolPart`. `upsertCurrentToolPart` keeps a single part per `toolCallId` in the mapper's `currentToolParts` array (replacing in place, or appending when the id is missing), so every frame is the full current part, not a delta.

```mermaid
stateDiagram-v2
    [*] --> input_streaming: tool_execution_start (input = args)
    input_streaming --> input_streaming: tool_execution_update (result = partialResult)
    input_streaming --> output_available: tool_execution_end, isError = false
    input_streaming --> output_error: tool_execution_end, isError = true (error = FleetErrorEnvelope)
    [*] --> input_streaming: tool-Question opened (extension dialog)
    input_streaming --> output_error: dialog cancelled (timeout / user-abort / server-shutdown)
    output_available --> [*]
    output_error --> [*]
```

Details:

- `tool_execution_start` emits `state: "input-streaming"` with `input: event.args` and also fires a `reasoning` frame in phase `executing`.
- `tool_execution_update` keeps `input-streaming` and adds `result: event.partialResult` (long-running tools stream partial output).
- `tool_execution_end` sets `state` to `output-available`, or `output-error` when `isError` is set; the end frame carries `output` and `result` (both the engine result), `durationMs` when the result exposes it, and an `error` field built by `createFleetErrorEnvelope` (categorized codes such as `TOOL_TIMEOUT` with remediation hints).
- All payloads pass through `browserSafePayload`, which redacts keys matching the private-payload regex (api keys, tokens, passwords, `authorization`, session paths) to `[redacted]` before anything reaches the wire.
- Sub-agent message traffic (`sentAgentMessages`) is deduplicated per `toolCallId` and folded into `output.details` / `result.details` at end.

The browser derives display status from `state` alone: `getToolStatus` in `web/design/src/components/agents/utils/format-tool.ts` treats `input-streaming` as pending (spinner only while the chat status is `streaming`, otherwise "interrupted"), `output-available` as success (unless `output.success === false`), and `output-error` as error.

### Interactive questions and the pending dialog registry

The engine asks questions through `ExtensionUIContext` dialogs (`select`, `confirm`, `input`, multi-question forms) or, for daemons without bound UI contexts, through serialized `extension_ui_request` connection events. Both paths land in `PendingDialogRegistry` (`web/server/src/pending-dialogs.ts`), which decouples the engine's awaited promise from any single SSE connection:

1. `open()` registers a `PendingDialog` keyed by `(sessionId, toolCallId)`, starts a 60-second timeout (`DEFAULT_TIMEOUT_MS = 60_000`; engine payloads may override it via `payload.timeout`), and emits a signal frame: a `tool-Question` part in `input-streaming` with `input.kind` of `select`, `confirm`, `text`, or `questions` (plus `method`, `title`, `options`, normalized `questions`, `placeholder`).
2. The frame is ring-buffered like any other, so a reconnecting or freshly loaded tab rediscovers it. First-time SSE replay is filtered by `shouldReplaySseEvent` (`web/server/src/sse-replay.ts`), which re-emits only `tool-Question` events whose `toolCallId` is still in `bridge.pendingDialogsFor(sessionId)`; answered dialogs have no terminal frame in the buffer, so they are filtered out.
3. Multi-question payloads are normalized by `normalizeDaemonQuestions` in the event mapper, which accepts heterogeneous daemon shapes (`question`/`prompt`/`title` text, string or object options, camelCase or snake_case flags) and projects them into both a wire form (`input.questions`) and a registry form (`ChatClarificationQuestion[]`).
4. `notify` and `setStatus` extension requests never open dialogs; the bridge dispatches them as `state` frames directly.

```mermaid
sequenceDiagram
    participant E as Engine / extension
    participant B as PrimeBridge + PendingDialogRegistry
    participant UI as Browser
    participant H as POST /api/chat/question

    E->>B: dialog request (select / confirm / input / questions)
    B->>B: register dialog, 60s timer
    B-->>UI: tool frame: tool-Question (input-streaming)
    UI->>UI: render question bar / card
    alt user answers
        UI->>H: { sessionId, toolCallId, answer }
        H->>B: bridge.answerDialog
        B->>B: clear timer, delete entry, resolve promise
        B->>E: respondToExtensionUiRequest(value)
    else timeout (60s)
        B->>B: cancel("timeout"), reject promise
        B-->>UI: tool frame: tool-Question (output-error, cancelled)
        B->>E: respondToExtensionUiRequest({ cancelled: true })
    else abort / shutdown
        UI->>H: POST /api/chat/abort
        H->>B: cancelAll(sessionId, "user-abort")
        B-->>UI: output-error cancellation frame per dialog
    end
```

Answering: `handleChatQuestionPost` (`web/server/src/handlers/chat-question.ts`) validates the body with `ChatQuestionAnswerRequestSchema`, requires `sessionId` and `toolCallId`, and calls `PrimeBridge.answerDialog`. Returns 404 (`"Question is no longer active"`) when the entry is gone, so the client can distinguish "already answered or timed out" from an unknown dialog. `answerDialog` maps answer kinds: `single` → `{ choice }`, `multi` → `{ choices, choice }` (first selection duplicated as `choice`), `text` → `{ text }`, `questions` → `{ answers }`; `skip` and unknown shapes cancel the dialog with reason `user-abort`, which the engine sees as a rejected dialog.

Cancellation frames carry `output: { cancelled: true, reason, title }` with `state: "output-error"`, giving every connected UI a deterministic way to clear the card.

### Browser rendering

The reducer (`applyChatStreamEvent` in `web/app/src/lib/pi/chat-stream-state.ts`) upserts tool parts by `toolCallId` into the current assistant message via `upsertToolPart`. One special case: `tool-Question` frames can arrive when no assistant message exists yet (the engine may ask before emitting any text), so `usePiChat` appends the part into a fresh assistant message keyed by `crypto.randomUUID()`.

Dispatch happens in two layers, described in detail in [Web design tool cards](packages--web-design--tool-cards):

- `FleetPiToolRenderer` runs the BEUI normalizer first; when it yields no detail payload it falls through to the classic `ToolRenderer` switch (`bash-tool.tsx`, `ipython-tool.tsx`, `plan-tool.tsx`, `mcp-tool.tsx`, `tool-group.tsx`, the generic registry row, or a raw-name fallback).
- `tool-Thinking` and `tool-FleetReasoning` parts render nothing in the transcript; the Fleet chat extracts them into the reasoning panel instead.

Two surfaces can show the same pending question, and the app arbitrates between them:

- **In-transcript card**: `QuestionTool` (`web/design/src/components/agents/question/question-tool.tsx`) renders the question flow with per-question navigation and an answered summary. It is suppressed via `suppressQuestionTool` whenever the composer bar is active.
- **Composer bar**: `usePendingQuestionBar` (`web/app/src/lib/pi/use-pending-question-bar.ts`) scans the message list backwards for the last unanswered `tool-Question` part (pendingness judged by `isQuestionToolPartPending` in `question-pending.ts`: no terminal state and no `answer`/`answers`/`content` in `output`), maps daemon question shapes into `QuestionConfig` objects, and mounts `InputQuestionBar` (built on the `ApprovalCard` component in `web/design/src/components/agents/approval-card/`) inside the composer. Multi-question dialogs bucket answers locally and submit one `{ kind: "questions", answers }` payload when every question has an answer; `skip` resolves immediately.

Answers flow through `submitQuestionAnswer` in `usePiChat` to `POST /api/chat/question`, with one client-side exception: parts whose `toolCallId` starts with `plan-mode-decision-` are never server dialogs. They are synthetic plan-approval controls, resolved locally in [Session presentation](features--session-presentation) (plan decisions).

### Approval cards

Approval UI in the design package comes in two forms:

- `ToolApproval` (`web/design/src/components/agents/tool-approval.tsx`) is a standalone permission card: tool name, title, parameter disclosure, a status badge (`pending`, `approving`, `approved`, `denied`, `running`, `complete`, `error`), and Allow once / Always allow / Deny buttons while pending. `BeuiToolRenderer` renders it inside `ToolResult` when the normalizer finds an `approval` record in a part's input or output details (`getApproval` in `beui-tool-normalizer.ts`); it reports a decision the engine already made rather than gating execution in the browser.
- `ToolApprovalFooter` (`web/design/src/components/agents/tools/tool-approval-footer.tsx`) is the inline approve/skip footer on `BashTool`, `IpythonTool`, and `EditTool` cards, driven by an `approval` prop (`onApprove`/`onReject` callbacks plus labels).

Neither form issues a server call on its own; approval decisions reach the engine through the question/dialog channel described above or through the engine's own permission machinery. The wire contract also defines `approval` and `question` frame kinds in `web/protocol/src/fleet-contract.ts` for future adapter surfaces; the current chat stream does not emit them.

## Key source files

| File | Role |
| --- | --- |
| `web/server/src/event-mapper.ts` | `toPascalCase`, `categorizeTool`, `makeToolType`, `browserSafePayload`, `tool_execution_*` mapping, `upsertCurrentToolPart`, `normalizeDaemonQuestions`, `extension_ui_request` mapping, error envelopes. |
| `web/server/src/pending-dialogs.ts` | `PendingDialogRegistry`: dialog lifecycle, 60 s timeout, answer/cancel, cancellation frames, per-session snapshots. |
| `web/server/src/prime-bridge.ts` | `createWebUIContext` dialog bindings, `#handleDaemonExtensionUiRequest`, `answerDialog`, `pendingDialogsFor`. |
| `web/server/src/handlers/chat-question.ts` | `POST /api/chat/question` handler. |
| `web/server/src/sse-replay.ts` | First-time replay filtering for still-pending `tool-Question` events. |
| `web/protocol/src/chat-types.ts` | `ChatToolPart`, `ChatToolCategory`. |
| `web/protocol/src/chat-protocol.ts` | `ChatQuestionAnswer`, `ChatPendingDialog`, question request/response types. |
| `web/app/src/lib/pi/use-pi-chat.ts` | Orphan question append, `submitQuestionAnswer`, plan-decision interception. |
| `web/app/src/lib/pi/use-pending-question-bar.ts` | Pending-question scan, multi-question answer bucketing, bar shaping. |
| `web/app/src/lib/pi/question-pending.ts` | `isQuestionToolPartPending` pendingness predicate. |
| `web/design/src/components/agents/tools/` | Registry, dispatch switch, specialized cards, `tool-approval-footer.tsx`. |
| `web/design/src/components/agents/question/question-tool.tsx` | In-transcript question card. |
| `web/design/src/components/agents/input/question-bar.tsx` | Composer question bar on top of `ApprovalCard`. |
| `web/design/src/components/agents/tool-approval.tsx` | Standalone `ToolApproval` permission card. |
| `web/design/src/components/agents/utils/format-tool.ts` | `getToolStatus`, elapsed-time formatting, memo comparator. |
| `web/design/src/components/fleet-pi/chat/beui-tool-normalizer.ts` | Payload-first normalization feeding the approval card and detail renderers. |

## Edge cases and gaps

- The 60-second dialog timeout rejects the engine-side promise; an agent mid-turn gets a cancellation, not a retry. Engine payloads can extend the timeout, but nothing extends it for slow users beyond that.
- Pending dialogs are in-memory only. A server restart drops them; the engine's awaited dialog rejects and the client sees a stale card until the cancellation frame (which no longer exists) — practically the next transcript reload clears it. See [Session presentation](features--session-presentation) and [Streaming chat](features--streaming-chat) for the persistence story around it.
- `tool-Question` frames created before any assistant message land in a synthetic `crypto.randomUUID()` message; if the same dialog later replays with a matching `toolCallId`, the reducer's orphan-append guard (existing toolCallId check) prevents duplication, but the synthetic message id never reconciles with a canonical transcript id.
- Cancellation reasons are coarse: `user-abort` covers both explicit skip answers and aborts, so the engine cannot tell a deliberate skip from a killed run.
- `categorizeTool` matches on prefix for `plan`/`todo` and `tool-question`, so an unrelated engine tool whose name merely starts with those strings is miscategorized (there are no such tools today).
- MCP `serverName` extraction splits on the first `_` or `/` after stripping `mcp__`; servers whose names contain underscores get truncated (`mcp__my_server_tool` → server `my`, tool `server_tool`).
- The approval card in `beui-tool-renderer.tsx` is presentational: `onAlwaysAllow` and `onDeny` are optional and the Fleet wiring supplies none — decisions are displayed, not collected.
- `PI_TOOL_RENDERERS` (`web/design/src/components/fleet-pi/chat/`) is an empty record kept for type compatibility; all custom-renderer injection goes through the `toolRenderers` prop.

## Related pages

- [Web design tool cards](packages--web-design--tool-cards) — registry, dispatch chain, and card components.
- [Streaming chat](features--streaming-chat) — the frames and transport that carry tool parts.
- [Session presentation](features--session-presentation) — plan decisions and `artifactRuns` built from tool parts.
- [Event mapper](packages--web-server--event-mapper) — full engine-event mapping reference.
- [Security](security) — payload redaction context.
