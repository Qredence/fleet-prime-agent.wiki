# OpenUI artifacts

## Active contributors

- Zachary BENSALEM

## User story

You toggle OpenUI in the composer and ask for a dashboard. The assistant answers with a fenced `openui` block that Fleet renders as live UI inside the chat — cards, charts, reactive forms — and, in artifact mode, as a self-contained HTML visualization that is validated, sandboxed, persisted with the session, and reopenable from the Artifacts panel at any time.

## How it works

### Prompt building

`buildOpenUIPrompt` (`web/protocol/src/openui-prompt.ts`) wraps `generatePrompt` from `@openuidev/lang-core` over the generated component spec, with mode-specific rule sets for `agent`, `harness`, `plan`, and `plan-execution` (plan actions `execute`/`refine` select the plan modes). The prompt teaches the fenced-block convention, positional arguments, reactive `$variables`, `@`-prefixed built-ins, and `Action([...])` compositions. With `artifact: true` the rules demand exactly one program whose root contains exactly one `HtmlArtifact("title", "document")` — a complete, self-contained HTML document with inline CSS/JS only. The bridge attaches this prompt as `appendSystemPrompt` when the daemon worker is created, and because the daemon protocol fixes that field at creation, [prime-bridge](packages--web-server--prime-bridge) reopens the same persisted session at a safe idle boundary whenever the OpenUI toggle changes between turns.

### The component library and its generated contract

`openUILibrary` (`web/design/src/components/openui/openui-library.tsx`) registers exactly 31 components: `Root`, `Stack`, `Grid`, `Group`, `Divider`, `Heading`, `Text`, `Button`, `PanelAction`, `Input`, `Card`, `Badge`, `Callout`, `KeyValue`, `Metric`, `ProgressBar`, `List`, `CodeBlock`, `Table`, `BarChart`, `LineChart`, `DonutChart`, `DataTable`, `MetricGroup`, `Select`, `Switch`, `Modal`, `Disclosure`, `Todo`, `Citation`, and `HtmlArtifact`. The contract shared with the model is generated, never hand-edited: `web/design/scripts/generate-openui-contract.ts` calls `openUILibrary.toSpec()` and `.toJSONSchema()` and writes `web/protocol/src/openui-signatures.ts` and `web/protocol/src/openui-schema.generated.json` in [web-protocol](packages--web-protocol).

### Tool-driven UI generation and rendering

`GenerativeTextRenderer` (`web/design/src/components/openui/openui-renderer.tsx`) splits the assistant message into markdown and fenced `openui` segments, then renders each block with the `@openuidev/react-lang` `Renderer` against `openUILibrary`, wrapped in an error boundary with a diagnostics alert and a "Repair UI" button that sends a corrective chat message. Parse errors and unresolved references surface before render completes.

Action routing closes the loop between UI and conversation:

- Buttons and `@ToAssistant`/conversation actions become chat messages through `onOpenUIAction`.
- `PanelAction` emits a `fleet.open_panel` event, which the renderer encodes as a `fleet-prime:open-panel:{...}` message (`open-panel-action-message.ts`); `web/app/src/lib/pi/chat-workspace-shell.tsx` decodes it and opens the targeted right panel — `resources`, `workspace`, `artifacts`, or `session-insights` — optionally focused on a workspace-relative path (constrained by `RightPanelIdSchema`/`WorkspaceRelativePathSchema`; `relativePath` is only valid for the location panels).

### Artifact sandboxing

`validateAndNormalizeOpenUIHtmlArtifact` (`web/protocol/src/openui-artifact.ts`) runs on the client during render **and again on the server** before persistence. It enforces a 1 MiB document cap (HTTP 413 over) and a 240-byte title, then rejects: forbidden elements (`link`, `iframe`, `object`, `embed`, `base`, `form`, `portal`, `frameset`), custom `<meta http-equiv="refresh">` or any CSP meta other than the canonical one, inline event-handler attributes, `<script src>`, CSS `@import` and unsafe `url(...)` tokens, non-allowlisted resource URLs (only fragments and `data:image|audio|video` pass), network/popup APIs (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`, `window.open`, location mutation), and `download`/`target` attributes. The validator then guarantees the document carries the canonical CSP meta (`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; …`) by injecting it into `<head>` if missing. Rendering happens in an `iframe sandbox="allow-scripts"` with `srcDoc` and `no-referrer`, so the artifact executes scripts but stays opaque-origin and network-isolated.

```mermaid
sequenceDiagram
    participant M as Model
    participant B as Browser (web/design)
    participant S as Server (web/server)
    participant F as Session sidecar
    M->>B: assistant text with fenced openui block
    B->>B: segment + parse against openUILibrary
    B->>B: HtmlArtifact validates and normalizes HTML
    B->>S: PUT /api/chat/artifacts (sessionId, title, document)
    S->>S: re-validate (same validator, 1 MiB / CSP checks)
    S->>S: resolve assistant message, deterministic artifact id
    S->>F: upsert presentation artifact (session-artifacts)
    S-->>B: artifact id + updated presentation
    B->>B: iframe sandbox=allow-scripts renders document
    B->>B: Open in Artifacts panel
```

### Persistence and the artifacts panel

When streaming settles and validation passes, `HtmlArtifactDef` reports the candidate through `onArtifactReady`; the app calls `PUT /api/chat/artifacts` (`web/server/src/handlers/chat-openui-artifact.ts`), which re-validates, resolves the owning assistant message (exact id, then an existing artifact matched by `artifactIndex` + client message id, then the last assistant message — 409 when nothing matches), and upserts a `kind: "openui-html"` artifact with the deterministic id `${assistantMessageId}:openui-html:${index}` into the session presentation sidecar. The Artifacts panel (`web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx`) lists all artifact runs — OpenUI documents with Rendered/Raw tabs alongside bash/IPython/diff tool artifacts — and re-renders them on session reload from the sidecar.

## Key modules

| Module | What it does |
| --- | --- |
| `web/protocol/src/openui-prompt.ts` | `buildOpenUIPrompt`: mode/artifact rule assembly over the generated spec |
| `web/protocol/src/openui-signatures.ts` | Generated prompt spec (signatures + descriptions) from `openUILibrary.toSpec()` |
| `web/protocol/src/openui-schema.generated.json` | Generated JSON schema from `openUILibrary.toJSONSchema()` |
| `web/protocol/src/openui-artifact.ts` | `validateAndNormalizeOpenUIHtmlArtifact`: limits, CSP injection, unsafe-pattern rejection |
| `web/design/src/components/openui/openui-library.tsx` | The 31-component library and `HtmlArtifactDef` definition |
| `web/design/src/components/openui/openui-renderer.tsx` | Segmentation, `Renderer` hosting, diagnostics, `fleet-prime:open-panel:` encoding |
| `web/design/src/components/openui/html-artifact.tsx` | Sandboxed iframe rendering, artifact reporting, Rendered/Raw view |
| `web/design/src/components/openui/open-panel-action-message.ts` | Encode/decode the `fleet-prime:open-panel:` action message |
| `web/server/src/handlers/chat-openui-artifact.ts` | `PUT /api/chat/artifacts`: validation, association, presentation upsert |
| `web/server/src/prime-agent-presentation.ts` | Presentation sidecar storage (`session-artifacts/…/presentation.json`), `stablePresentationId` |
| `web/design/src/components/product/fleet-pi/pi/artifacts-panel.tsx` | Artifacts panel: OpenUI views plus technical tool artifacts |
| `web/design/scripts/generate-openui-contract.ts` | Regenerates the signatures/schema contract from the library |

## Configuration and extension points

- OpenUI is per-prompt: the composer's toggle sends `openUI` (and `openUIArtifact` for artifact requests); the bridge transitions worker prompts at idle boundaries.
- New components are added to `openui-library.tsx`, then the contract is regenerated with the script — signatures, schema, and prompt stay in lockstep.
- Panel targets and paths accepted by `PanelAction` are schema-constrained, so host navigation cannot escape the four right panels or the workspace root.
- The CSP, byte limits, and pattern blocklists are centralized in `web/protocol/src/openui-artifact.ts` for both surfaces.

## Integration with the rest of the system

The prompt reaches the model through the [daemon runtime](packages--web-server--daemon-runtime) `appendSystemPrompt` plumbing described in [prime-bridge](packages--web-server--prime-bridge). Rendered blocks stream in like any other assistant delta ([streaming chat](features--streaming-chat)); `PanelAction` drives the right-panel shell shared with [workspace browsing](features--workspace-browsing); persisted artifacts appear beside tool cards ([tool cards](features--tool-cards)) and reload with the session sidecars ([session presentation](features--session-presentation)). The design-side deep dive lives in [openui design](packages--web-design--openui).
