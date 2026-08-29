# OpenUI artifacts

Active contributors: Zachary BENSALEM

OpenUI artifacts are model-generated, self-contained HTML documents produced during a chat turn and persisted per session. A turn in artifact mode asks the model for exactly one `HtmlArtifact` component inside an `openui` fenced program; the adapter validates the document against a strict sanitizer, the browser renders it in a CSP-sandboxed iframe, persists it through `PUT /api/chat/artifacts`, and the artifacts panel lists it alongside technical artifacts and generative-UI blocks. This page covers the turn-to-persistence flow and the sanitizer contract; the OpenUI component library, segmentation, and inline rendering live in [Web design OpenUI](packages--web-design--openui).

## Purpose

From the user's point of view: request a visualization or interactive page (via the `/openui` command or artifact mode), watch the card render in place as it streams, then re-open the finished artifact in the Artifacts panel with a Rendered/Raw tab view. Artifacts survive reloads and session resumes because they are stored in the session presentation, not reconstructed from chat text. The sanitizer exists because model output is untrusted: artifacts must be displayable HTML with no network access, no external resources, and no host-document interaction.

## How it works

### Asking for an artifact

`POST /api/chat` accepts `openUI` and `openUIArtifact` flags (`ChatRequest` in `web/protocol/src/chat-protocol.ts`). The bridge resolves the prompt mode with `resolveOpenUIPromptMode` (`web/server/src/prime-bridge.ts`): `planAction: "execute"` → `plan-execution`, `planAction: "refine"` → `plan`, else the chat mode. `buildOpenUIPrompt` (`web/protocol/src/openui-prompt.ts`) combines `BASE_RULES` (fenced ` ```openui ` blocks, `root = Root(...)`, positional arguments, the component signature list) with `ARTIFACT_RULES` when the artifact flag is set: exactly one fenced program, no prose around it, exactly one `HtmlArtifact("title", "document")` under the root, and a fully self-contained document with inline CSS/JS only. The prompt spec itself is generated from the component library (`web/protocol/src/openui-signatures.ts` is `@generated`), so what the model is told about and what can render stay in sync.

Prompt state transitions are scheduled at safe boundaries: `#scheduleOpenUIPromptState` queues a per-session transition chain so an artifact-mode prompt commits before the next prompt when idle, or defers to the next idle boundary when the session is mid-stream. The client always loads sessions with `openUI=true` (`chat-client.ts` `loadSession`) so resumed sessions keep generative rendering.

```mermaid
sequenceDiagram
    participant U as User / composer
    participant S as web/server bridge
    participant M as Model (engine turn)
    participant B as Browser renderer
    participant P as PUT /api/chat/artifacts
    participant SP as Session presentation

    U->>S: POST /api/chat { openUI, openUIArtifact }
    S->>S: resolveOpenUIPromptMode + buildOpenUIPrompt(artifact)
    S->>M: prompt with OpenUI system-prompt section
    M-->>B: streamed fenced ```openui program with HtmlArtifact(...)
    B->>B: segment, parse, render card (preview while streaming)
    B->>B: validateAndNormalizeOpenUIHtmlArtifact on complete
    B->>P: { sessionId, assistantMessageId, artifactIndex, artifact }
    P->>P: zod parse + sanitizer (reject: 400/413)
    P->>SP: upsertPresentationArtifact (kind openui-html)
    SP-->>B: { artifact, presentation } + presentation frame
    B->>B: "Open in Artifacts" button, panel entry
```

The browser trigger: `/openui <request>` is a client-side slash command (`handleOpenUIRequest` in `web/app/src/lib/pi/use-chat-workspace-data.ts`) that sends the request text with `openUI: true, openUIArtifact: true`, attaching any pending uploads/workspace attachments.

### Streaming and rendering the block

Assistant text is segmented by `segmentOpenUIContent` (`web/design/src/components/openui/openui-utils.ts`): markdown and `openui`/`openui-lang` fence segments alternate, and an unclosed trailing fence stays markdown during streaming so partial programs never reach the parser. Inside a fence, the `HtmlArtifact` component (`web/design/src/components/openui/html-artifact.tsx`) shows "Generating artifact…" while `useIsStreaming()` is true; once streaming ends it validates `{ title, document }` through `validateAndNormalizeOpenUIHtmlArtifact` and either renders the normalized document or shows an `ArtifactDiagnostic` alert with the reason and the raw document.

Rendering is always through `OpenUIHtmlFrame`: an `<iframe>` with `sandbox="allow-scripts"`, `srcDoc` set to the normalized document, and `referrerPolicy="no-referrer"`. Scripts inside the artifact run, but only in an opaque-origin sandbox with the injected CSP; there is no access to cookies, storage, or the host page. The in-chat card gains an "Open in Artifacts" button once persistence returns an artifact id: `onArtifactReady` is called exactly once per `(title, document)` pair (guarded by a ref key), and only after streaming completes.

The app wires persistence through `handleOpenUIArtifactReady` (`web/app/src/routes/index.tsx`) → `persistOpenUIArtifact` (`usePiChat`) → `client.upsertOpenUIArtifact`, replacing local presentation state with the server's response on success.

### The sanitizer

`validateAndNormalizeOpenUIHtmlArtifact` in `web/protocol/src/openui-artifact.ts` runs identically in the browser (pre-render) and on the server (pre-persist). It validates and normalizes without executing or DOM-parsing the document. Checks, in order:

| Check | Rule |
| --- | --- |
| Shape | `title` and `document` required non-empty strings |
| Title size | ≤ 240 UTF-8 bytes (`MAX_TITLE_BYTES`) |
| Document size | ≤ 1 MiB (`MAX_OPENUI_HTML_ARTIFACT_BYTES = 1_048_576`), checked again after normalization (413 on exceed) |
| Forbidden elements | `link`, `iframe`, `object`, `embed`, `base`, `form`, `portal`, `frameset` rejected outright |
| Meta tags | `http-equiv="refresh"` rejected; any `content-security-policy` meta that is not the exact canonical tag rejected |
| Event handlers | `on*=` attributes rejected (`EVENT_HANDLER_ATTRIBUTE`) |
| External scripts | `<script src=…>` rejected; inline scripts are allowed by design |
| CSS | `@import` rejected; every `url(...)` token must pass the resource allowlist (extracted by a linear scanner, replacing a polynomial regex) |
| Resource attributes | `src`, `href`, `action`, `formaction`, `poster`, `cite`, `background`, `xlink:href` must be empty, `#`-anchors, or `data:` URLs of image/audio/video types only; `javascript:`, `blob:`, `file:`, `data:text/html`, and friends are rejected |
| Network APIs | `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`, `showModalDialog`, `window.open`, and location-mutating expressions rejected by the `NETWORK_API` regex |
| Navigation helpers | `download` and `target` attributes rejected |

Accepted documents are normalized by `normalizeDocument`: the canonical CSP meta tag is injected into `<head>` (creating `<head>` or wrapping a bare fragment in a full document shell when absent), and a document that already contains the canonical tag in its head is returned as-is. The CSP is a deny-all policy with narrow exceptions for inline scripts/styles and data: images/media:

```
default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:;
font-src 'none'; connect-src 'none'; frame-src 'none'; object-src 'none'; base-uri 'none';
form-action 'none'; media-src data:; navigate-to 'none';
```

The tag scanner (`scanHtmlTags`) is quote-aware and tracks `script`/`style` raw-text regions, so attribute values containing `>` cannot break tag detection.

### Persistence and association

`PUT /api/chat/artifacts` (`web/server/src/handlers/chat-openui-artifact.ts`, app route `web/app/src/routes/api/chat/artifacts.ts`) is the only writer:

1. Body validated with `ChatOpenUIArtifactUpsertRequestSchema` (`sessionId`, `assistantMessageId`, `artifactIndex`, `artifact`), then re-run through the sanitizer (400/413 on failure).
2. Session resolved live or via `bridge.resumeSessionById` (404 otherwise).
3. Message association with a three-step fallback: exact assistant-message id match in the canonical transcript → an existing stored `openui-html` artifact with the same `artifactIndex` and matching `clientMessageId`/`sourceMessageId` (streamed ids are run-scoped and never match hydrated ids) → the last assistant message, but only on the first write. No association yields 409.
4. The artifact is built with deterministic ids — `stablePresentationId("${messageId}:openui-html:${artifactIndex}")` for the artifact, `"${messageId}:openui"` for the run — `kind: "openui-html"`, `status: "success"`, `input: { clientMessageId, artifactIndex }`, `output: { title, document }`.
5. `bridge.upsertPresentationArtifact` merges it into `artifactRuns` (equal artifacts are skipped via a deep field comparison), bumps the presentation revision, persists `presentation.json` atomically, and dispatches a `presentation` frame to all listeners. The response returns `{ artifact, presentation }`.

Deterministic ids make retries idempotent: the same block persisted twice from two tabs upserts rather than duplicates.

### The artifacts panel

`ArtifactsPanelContent` (`web/design/src/components/fleet-pi/pi/artifacts-panel.tsx`) composes four sections from the session's messages and presentation:

- **OpenUI artifacts**: presentation artifacts of kind `openui-html`, each rendered through `OpenUIHtmlArtifactView` with Rendered (sandboxed iframe, ≥ 28rem) and Raw (`CodeBlock`) tabs. `selectedArtifactId` focuses and scrolls the matching card — this is how "Open in Artifacts" and `PanelAction` navigation land.
- **Technical artifacts**: everything else in `artifactRuns` (bash, ipython, diff, mcp, rlm, recap, refinement, compaction, generic), shown as `ToolResult` cards with source/output sections. `primeAgentArtifactDiff` (`prime-agent-artifacts.ts`) renders unified or edit diffs where recoverable.
- **Generative UI**: `collectSessionOpenUIBlocks` re-scans assistant message text with the same fence segmentation used in chat, producing `SessionOpenUIBlock` entries (`blockId = "${messageId}:${segmentId}"`) so inline blocks and panel rows stay identity-matched; each row re-renders its block through `GenerativeTextRenderer`.
- **Artifact files**: when the workspace tree contains an `artifacts/` folder, the workspace browser is embedded with that scope.

The panel is one of the four right panels registered in `right-panel-registry.tsx` ([Panels and settings](packages--web-design--panels-settings)); `derivePrimeAgentArtifactRuns` additionally merges message-derived runs into presentation runs for the chat-side `artifactRuns` prop.

## Key source files

| File | Role |
| --- | --- |
| `web/protocol/src/openui-artifact.ts` | Sanitizer, CSP string and injection, size caps, resource allowlists. |
| `web/protocol/src/openui-prompt.ts` | `buildOpenUIPrompt` with `BASE_RULES` / `AGENT_RULES` / `PLAN_RULES` / `ARTIFACT_RULES`. |
| `web/protocol/src/openui-signatures.ts` | `@generated` library spec consumed by the prompt. |
| `web/protocol/src/openui-schema.generated.json` | `@generated` JSON schema for the component library. |
| `web/server/src/handlers/chat-openui-artifact.ts` | `PUT /api/chat/artifacts`: validation, association, artifact upsert. |
| `web/server/src/prime-bridge.ts` | OpenUI prompt mode resolution, transition scheduling, `upsertPresentationArtifact`. |
| `web/server/src/prime-agent-presentation.ts` | `stablePresentationId`, `upsertArtifact`, atomic `presentation.json` writes. |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | `/openui` slash command → `sendMessage({ openUI, openUIArtifact })`. |
| `web/app/src/lib/pi/use-pi-chat.ts` | `persistOpenUIArtifact` client call and presentation sync. |
| `web/app/src/routes/index.tsx` | `handleOpenUIAction` (panel-action decode), `handleOpenUIArtifactReady`. |
| `web/design/src/components/openui/html-artifact.tsx` | `HtmlArtifactDef`, `OpenUIHtmlFrame`, `OpenUIHtmlArtifactView`, persistence callback. |
| `web/design/src/components/openui/openui-utils.ts` | Fence segmentation shared by chat and panel. |
| `web/design/src/components/fleet-pi/pi/artifacts-panel.tsx` | Panel composition: OpenUI artifacts, technical artifacts, generative-UI blocks. |
| `web/design/src/components/fleet-pi/pi/prime-agent-artifacts.ts` | `derivePrimeAgentArtifactRuns`, `primeAgentArtifactDiff`. |
| `web/design/scripts/generate-openui-contract.ts` | Regenerates/checks the two `@generated` protocol files. |
| `web/server/src/__tests__/openui-artifact.test.ts` | Sanitizer behavior tests. |

## Edge cases and gaps

- Validation is regex/scan based, not a DOM parse: the scanner handles quotes, comments, and raw-text regions, but exotic markup (CDATA in foreign namespaces, malformed nesting) is only as safe as the deny-all CSP makes it. The CSP is the actual enforcement boundary inside the iframe.
- The browser renders a document it validated locally, but persistence re-validates server-side; a document the browser accepted can still be rejected by `PUT /api/chat/artifacts` if the two copies of the sanitizer ever diverge (they share the `web/protocol` source, so this only happens across a version skew during rolling updates).
- Artifact association falls back to "last assistant message" only on the first write for a given `(messageId, artifactIndex)`; a later write for the same artifact with a mismatched id cannot re-bind, which is deliberate (see comments in the handler).
- `onArtifactReady` is deduplicated per component instance by a `(title, document)` key; editing nothing but re-streaming the same block in a new message still creates one artifact per assistant message, since ids seed on the message id.
- The 1 MiB cap applies to the whole document including the injected CSP meta; large inline images (data: URLs) hit it quickly. There is no streaming-upload path for artifacts.
- `PanelAction` components inside artifacts cannot navigate anywhere: `OpenPanelActionSchema` restricts panels to the four right panels and rejects `relativePath` outside `workspace`/`artifacts` panels; a generated panel action targeting another project is refused with a toast (`openProjectPanelAction` in `use-chat-workspace-data.ts`).
- Generative-UI blocks in the panel are re-parsed from messages on every render of the panel (memoized on the messages array); they are not the persisted artifact and can differ if the transcript is later compacted.
- Inline scripts execute in the sandbox by design, so artifacts can animate and compute; anything requiring the network simply fails silently under the CSP (`connect-src 'none'`).

## Related pages

- [Security](security) — the artifact sandbox in the broader threat model.
- [Web design OpenUI](packages--web-design--openui) — component library, segmentation, actions, diagnostics.
- [Session presentation](features--session-presentation) — `artifactRuns` storage and the presentation frame the upsert returns.
- [Tool cards](features--tool-cards) — sibling stream-frame rendering pipeline.
- [Streaming chat](features--streaming-chat) — the turn transport artifacts stream over.
