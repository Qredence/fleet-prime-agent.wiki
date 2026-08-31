# OpenUI rendering

**Active contributors:** Zachary BENSALEM

## Purpose

OpenUI is the generative-UI system: when the agent wants to show an interactive interface instead of prose, it emits a DSL block inside its message text, and `web/design/src/components/openui/` renders it live in the chat and re-renders it from the Artifacts panel. The rendering is schema-driven through `@openuidev/react-lang` and `@openuidev/react-ui`, with a Fleet-owned component library, action routing back into the conversation, and sandboxed HTML artifacts. The feature-level story (what agents generate and why) is in [openui artifacts](features--openui-artifacts); this page is the rendering machinery.

## Key abstractions

- `segmentOpenUIContent` / `stripOpenUIWrapper` / `isOpenUIProgram` (`web/design/src/components/openui/openui-utils.ts`) — split message text into `markdown` and `openui` segments; a segment is OpenUI when, stripped of its ` ```openui `/` ```openui-lang ` fence, it starts with `root =`.
- `GenerativeTextRenderer` (`web/design/src/components/openui/openui-renderer.tsx`) — renders segments; markdown goes to the beui `Markdown`, OpenUI segments go to `OpenUIBlock`.
- `Renderer` from `@openuidev/react-lang` — parses and executes the DSL, wired with `library={openUILibrary}`, per-block `initialState`, `isStreaming`, `onAction`, `onError`, `onParseResult`, and `onStateUpdate`.
- `openUILibrary` (`web/design/src/components/openui/openui-library.tsx`) — the Fleet component library: `RootDef`, `StackDef`, `GridDef`, `GroupDef`, `DividerDef`, `HeadingDef`, `TextDef`, `ButtonDef`, `PanelActionDef`, `InputDef`, `CardDef`, `BadgeDef`, `CalloutDef`, `KeyValueDef`, `MetricDef`, `ProgressBarDef`, `ListDef`, `CodeBlockDef`, `TableDef`, `BarChartDef`, `LineChartDef`, `DonutChartDef`, `DataTableDef`, `MetricGroupDef`, `SelectDef`, `SwitchDef`, `ModalDef`, `DisclosureDef`, `TodoDef`, `CitationDef`, `HtmlArtifactDef`. Built on the design system's `ui/` primitives and recharts, with tone classes from `web/design/src/components/openui/tones.ts`.
- `HtmlArtifactDef` / `OpenUIHtmlFrame` / `OpenUIHtmlArtifactView` (`web/design/src/components/openui/html-artifact.tsx`) — durable self-contained HTML documents rendered in a sandboxed iframe, with a Rendered/Raw tabbed view for the Artifacts panel.
- `encodeOpenPanelActionMessage` / `decodeOpenPanelActionMessage` (`web/design/src/components/openui/open-panel-action-message.ts`) — the `fleet-prime:open-panel:` message protocol that lets generated UI open a right panel.
- `collectSessionOpenUIBlocks` (`web/design/src/components/product/fleet-pi/pi/artifacts-utils.ts`) — the Artifacts-panel view of the same blocks, keyed by stable `blockId` (`${messageId}:${segmentId}`).
- `FleetGenerativeTextRenderer` (`web/design/src/components/product/fleet-pi/chat/generative-text-renderer.tsx`) — the chat-side lazy wrapper: plain markdown is rendered directly, OpenUI content lazily loads the full renderer.

## How it works

### From text to live UI

Assistant text arrives as ordinary `text` parts. `FleetGenerativeTextRenderer` runs `segmentOpenUIContent` on it; when no OpenUI segments exist it renders plain markdown (cheap path). Otherwise it lazily imports `GenerativeTextRenderer` (a deliberate chunk boundary for the bundle budget) and renders each segment: markdown through the shared `Markdown`, each OpenUI block through `OpenUIBlock` inside a `UiErrorBoundary`. `OpenUIBlock` hands the DSL source to `Renderer` with the Fleet library, keeps per-block state across re-renders via `stateByBlock` keyed by `${messageId}:${segment.id}`, and collects errors from two sources: runtime errors surfaced through `onError`, and, once streaming ends, parse errors plus unresolved references from the `ParseResult` meta. Errors render as an `OpenUIDiagnostics` alert showing the message, the raw JSON error details, the raw generated output, and a "Repair UI" button that sends a canned repair request back through `onAction`.

### Actions

Generated UI can act on the conversation. `getActionMessage` routes `ActionEvent`s: `OpenUrl` actions are ignored (the component opens the validated URL itself via `isSafeExternalUrl`); `fleet.open_panel` actions are validated against `OpenPanelActionSchema` from `web/protocol` and encoded as a `fleet-prime:open-panel:` prefixed message; `ContinueConversation` actions contribute their `message` param; everything else contributes its `humanFriendlyMessage`. The resulting strings flow up as `onOpenUIAction` to `web/app/src/lib/pi/chat-workspace-shell.tsx`, which decodes panel actions (via `decodeOpenPanelActionMessage`) to open/focus a right panel and otherwise sends the text as a new user message.

```mermaid
sequenceDiagram
    participant M as Assistant text part
    participant S as segmentOpenUIContent
    participant R as Renderer (@openuidev/react-lang)
    participant L as openUILibrary
    participant A as web/app shell
    M->>S: content
    S->>R: openui segment (root = ...)
    R->>L: component defs (ui primitives, recharts)
    R-->>M: live UI in chat
    R->>A: onAction → fleet-prime:open-panel:... or message
    A->>A: decodeOpenPanelActionMessage → setRightPanel / send message
    R->>A: onArtifactReady (HtmlArtifactDef, after streaming)
    A-->>A: store artifact → "Open in Artifacts"
```

### HTML artifacts

`HtmlArtifactDef` defines a component with `title` and `document` props (a complete self-contained HTML document). While streaming it shows a "Generating artifact…" placeholder; once streaming completes, the payload is validated and normalized by `validateAndNormalizeOpenUIHtmlArtifact` from `web/protocol`, and the validated candidate (`assistantMessageId`, `artifactIndex`, `artifact`) is reported once through `onArtifactReady`. `web/app` stores it and returns an artifact id, which the card uses to show an "Open in Artifacts" button wired to `onOpenArtifact`. The document itself renders in `OpenUIHtmlFrame` — an iframe with `sandbox="allow-scripts"`, `srcDoc`, and `referrerPolicy="no-referrer"` — so generated HTML can script itself but never touches the app's origin, storage, or network credentials. Invalid payloads render an `ArtifactDiagnostic` with the validation reason and the raw document. `OpenUIHtmlArtifactView` is the Artifacts-panel variant with Rendered/Raw tabs.

### Artifacts panel

The Artifacts panel keeps generated UI reachable after it scrolls away. `collectSessionOpenUIBlocks` re-derives OpenUI blocks from all assistant text parts (shared with the chat renderer so both see identical blocks), and `GenerativeUiBlockRow` re-renders them through the inline re-export (`web/design/src/components/openui/inline-renderer.tsx`). Technical artifacts come from `derivePrimeAgentArtifactRuns` (`web/design/src/components/product/fleet-pi/pi/prime-agent-artifacts.ts`), which groups tool parts into runs; artifacts with kind `openui-html` render via `OpenUIHtmlArtifactView`, the rest via `ToolResult`/`FileDiff` cards.

### Generated contract

The library is the single source of truth for the contract shared with the model: `web/design/scripts/generate-openui-contract.ts` serializes `openUILibrary.toSpec()` into `web/protocol/src/openui-signatures.ts` (the prompt spec) and `openUILibrary.toJSONSchema()` into `web/protocol/src/openui-schema.generated.json`, formatting both with biome. `pnpm --filter @prime-agent/web-design check:openui-contract` fails when they are stale, and `check:openui` additionally runs `scripts/openui-render-check.tsx` against fixtures. Never edit the generated files by hand.

## Integration points

- [OpenUI artifacts feature](features--openui-artifacts) — the end-to-end feature: prompts, generation, and persistence.
- [Web design system](packages--web-design) — the `ui/` primitives and tone tokens the library composes.
- [Web protocol](packages--web-protocol) — `openui-signatures.ts`, `openui-schema.generated.json`, `fleet-contract` (`OpenPanelActionSchema`), and `openui-artifact` validation.
- [Tool cards](packages--web-design--tool-cards) — `FleetGenerativeTextRenderer` is the text renderer wired next to the tool renderer in the chat.
- [Panels and settings](packages--web-design--panels-settings) — `fleet.open_panel` actions drive the right-panel registry.
- [Chat state](packages--web-app--chat-state) — where `onOpenUIAction`, `onOpenUIArtifactReady`, and `onOpenArtifact` callbacks live in the app.

## Entry points for modification

- Adding a generated-UI component: define it with `defineComponent` in `web/design/src/components/openui/openui-library.tsx` (or a sibling like `charts.tsx`/`data.tsx`), add it to the `openUILibrary` component list, then run `pnpm --filter @prime-agent/web-design generate:openui-contract` and commit the regenerated protocol files.
- Changing segmentation/fence handling: `web/design/src/components/openui/openui-utils.ts` owns the fence pattern and `root =` detection; keep `artifacts-utils.ts` block ids in sync.
- Action routing: extend `getActionMessage` in `web/design/src/components/openui/openui-renderer.tsx` and, for new panel actions, the schema in `web/protocol` plus the encoder/decoder pair in `open-panel-action-message.ts`.
- Artifact security or validation: `validateAndNormalizeOpenUIHtmlArtifact` in `web/protocol` and the iframe attributes in `web/design/src/components/openui/html-artifact.tsx`; do not loosen the sandbox without a security review.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/openui/openui-utils.ts` | Fence pattern, `root =` detection, content segmentation. |
| `web/design/src/components/openui/openui-renderer.tsx` | `GenerativeTextRenderer`, `OpenUIBlock`, action routing, diagnostics, per-block state. |
| `web/design/src/components/openui/openui-library.tsx` | The 31-component Fleet library over design-system primitives and recharts. |
| `web/design/src/components/openui/charts.tsx` | `LineChartDef` and `DonutChartDef` definitions. |
| `web/design/src/components/openui/data.tsx` | `DataTableDef` and `MetricGroupDef` definitions. |
| `web/design/src/components/openui/tones.ts` | OpenUI tone enums mapped to semantic color classes. |
| `web/design/src/components/openui/html-artifact.tsx` | `HtmlArtifactDef`, sandboxed `OpenUIHtmlFrame`, artifact reporting, and the Rendered/Raw view. |
| `web/design/src/components/openui/open-panel-action-message.ts` | `fleet-prime:open-panel:` message encoder/decoder. |
| `web/design/src/components/openui/inline-renderer.tsx` | Inline re-export used by the Artifacts panel. |
| `web/design/src/components/product/fleet-pi/chat/generative-text-renderer.tsx` | Chat-side lazy wrapper and markdown fast path. |
| `web/design/src/components/product/fleet-pi/pi/artifacts-utils.ts` | `collectSessionOpenUIBlocks` and block labels. |
| `web/design/scripts/generate-openui-contract.ts` | Generates `web/protocol` signatures and JSON schema from the library. |
