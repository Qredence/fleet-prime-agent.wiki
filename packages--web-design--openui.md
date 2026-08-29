# OpenUI component system

Active contributors: Zachary BENSALEM

## Purpose

Fleet renders model-generated user interfaces inline in chat messages using [OpenUI](https://openui.dev) (`@openuidev/react-lang` + `@openuidev/react-ui`). The design package owns the component library the model may use, the renderer that splits assistant text into markdown and UI segments, the action bridge back into the chat, and the CSP-sandboxed `HtmlArtifact` iframe. The generated library spec also flows back into the server prompt, so what the model is told about and what actually renders can never drift. Artifact persistence and the CSP security story are covered in [OpenUI artifacts](features--openui-artifacts); this page is the component system itself.

## Directory layout

```
src/components/openui/
  openui-library.tsx    31 defineComponent defs + createLibrary (openUILibrary)
  openui-renderer.tsx   GenerativeTextRenderer: segmentation, Renderer wiring, actions, diagnostics
  inline-renderer.tsx   re-export of GenerativeTextRenderer for the chat shell
  openui-utils.ts       fence scanning: segmentOpenUIContent, stripOpenUIWrapper, isOpenUIProgram
  html-artifact.tsx     HtmlArtifactDef + OpenUIHtmlFrame (sandboxed iframe) + OpenUIHtmlArtifactView
  charts.tsx            LineChartDef, DonutChartDef
  data.tsx              DataTableDef, MetricGroupDef + sort/format helpers
  tones.ts              tone enum schemas + Tailwind class maps
web/protocol/src/
  openui-signatures.ts      @generated: openUIPromptSpec from openUILibrary.toSpec()
  openui-schema.generated.json  @generated: openUILibrary.toJSONSchema()
  openui-prompt.ts          buildOpenUIPrompt(mode, { artifact })
  openui-artifact.ts        validateAndNormalizeOpenUIHtmlArtifact (CSP sanitizer)
web/design/scripts/
  generate-openui-contract.ts  writes/checks the two generated protocol files
  openui-render-check.tsx      parse + static render + happy-dom render harness
```

## How it works

### The library

`openui-library.tsx` defines each component with `defineComponent({ name, description, props: z.object(...), component })` and registers all 31 in `createLibrary` as `openUILibrary`. Prop schemas are zod objects whose `.describe()` strings become the model-facing documentation. The current catalog:

- Layout: `Root`, `Stack`, `Grid`, `Group`, `Divider`
- Content: `Heading`, `Text`, `Badge`, `Callout`, `KeyValue`, `Metric`, `MetricGroup`, `ProgressBar`, `List`, `CodeBlock`, `Card`
- Data: `Table`, `DataTable` (sortable columns, currency/percent formatting), `BarChart`, `LineChart`, `DonutChart`
- Interaction: `Button`, `Input`, `Select`, `Switch`, `Modal`, `Disclosure`, `Todo`, `Citation`, `PanelAction`
- Artifact: `HtmlArtifact`

Components render Fleet's own shadcn/Base-UI primitives (`Button`, `Card`, `Table`, `Dialog`, …), so generated UI inherits the product theme. Tones map through `tones.ts`: five surface tones (`default`, `info`, `success`, `warning`, `danger`) plus text tones, each with Tailwind class maps used by Badge, Callout, Card, and Text.

Two components bridge into the host:

- `PanelAction` triggers a `fleet.open_panel` action with a zod-validated payload (`RightPanelIdSchema` + optional `WorkspaceRelativePathSchema` from `web-protocol/fleet-contract`). The renderer encodes it as the message string `fleet-prime:open-panel:<json>`, which the app decodes with `decodeOpenPanelActionMessage` and turns into a panel open + path selection. This is the only navigation a generated block can request.
- `Button` triggers either a conversational message (`@ToAssistant` style) or an action composition; both surface through `onAction` as text sent back to the session.

### Segmenting and rendering

Assistant text is rendered by `GenerativeTextRenderer` (the chat shell uses it as its `TextRendererComponent`). Pipeline:

1. `segmentOpenUIContent` scans for ` ```openui ` / ` ```openui-lang ` fences with a linear fence matcher and emits ordered segments of type `markdown` or `openui`. A response that is a single fence, or a program starting with `root =`, is treated as one OpenUI block. Incomplete trailing fences during streaming stay markdown until closed, so partial programs never parse.
2. Markdown segments render through `agents/markdown.tsx` (streamdown/shiki).
3. Each OpenUI segment renders an `OpenUIBlock`, which mounts the OpenUI `Renderer` with `openUILibrary`, per-block state (keyed by `${messageId}:${segmentId}` so state survives re-renders but not identity changes), the `isStreaming` flag, and an `OpenUIArtifactProvider` context for artifact callbacks.
4. `UiErrorBoundary` (react-error-boundary, reset on content change) wraps each block.

Parse/validation errors collected via `onError`/`onParseResult` render as an `OpenUIDiagnostics` alert with the raw output and a "Repair UI" button; repair sends the canned message "Repair the invalid OpenUI in your previous response and return a corrected OpenUI block." back through `onOpenUIAction`. Errors are only finalized when streaming completes.

### Actions

`getActionMessage` whitelists what an OpenUI action can emit: `ContinueConversation` messages and the human-friendly message of other actions, plus `fleet.open_panel` (schema-validated). `OpenUrl` actions are rejected at this layer. The resulting string is handed to `onOpenUIAction`, which the app wires to the chat send path.

### HTML artifacts

`HtmlArtifact` renders a model-generated standalone HTML document. `validateAndNormalizeOpenUIHtmlArtifact` in `web-protocol/src/openui-artifact.ts` rejects documents with forbidden elements (`link`, `iframe`, `form`, `base`, …), event-handler attributes, external script sources, `@import`, network APIs, unsafe URL schemes, and enforces a 1MB cap, then injects a strict CSP meta tag (`default-src 'none'; script-src 'unsafe-inline'; ...`). The component renders the result in an `<iframe sandbox="allow-scripts" srcDoc=...>` (`OpenUIHtmlFrame`), shows "Generating artifact…" while streaming, and shows a diagnostic with the raw document when validation fails.

Once streaming ends and validation passes, the component reports the artifact upward through `onArtifactReady` (context-provided), receives an artifact id, and shows an "Open in Artifacts" button; the artifacts panel re-renders the document with `OpenUIHtmlArtifactView` (Rendered/Raw tabs). The full persistence and security story lives in [OpenUI artifacts](features--openui-artifacts).

### The generated contract loop

The library is the single source of truth for what the model may emit:

```mermaid
graph TD
    Lib[openui-library.tsx openUILibrary] -->|toSpec / toJSONSchema| Gen[generate-openui-contract.ts]
    Gen -->|writes| Sig[web/protocol openui-signatures.ts]
    Gen -->|writes| Schema[web/protocol openui-schema.generated.json]
    Sig -->|openUIPromptSpec| Prompt[buildOpenUIPrompt in web/protocol]
    Prompt -->|system prompt rules| Bridge[web/server prime-bridge.ts]
    Bridge -->|model output| Render[GenerativeTextRenderer + openUILibrary]
    Gen -.->|--check mode| CI[npm run check:rendering]
```

`generate-openui-contract.ts` writes both files (Biome-formatted); with `--check` it fails if they are stale. `web/protocol/src/openui-prompt.ts` builds mode-specific prompts (`agent`, `harness`, `plan`, `plan-execution`, plus an `artifact` variant that requires exactly one `HtmlArtifact` under `Root`) with rules like positional arguments only, fence wrapping, and PanelAction restrictions. `web/server/src/prime-bridge.ts` calls `buildOpenUIPrompt` when composing the session system prompt, so adding a def to the library and regenerating the contract is all that is needed to expose it to the model.

## Key abstractions

| Abstraction | File | Notes |
| --- | --- | --- |
| `openUILibrary` | `openui/openui-library.tsx` | `createLibrary` of 31 defs; zod prop schemas double as docs |
| `GenerativeTextRenderer` | `openui/openui-renderer.tsx` | segmentation + per-block Renderer wiring |
| `segmentOpenUIContent` | `openui/openui-utils.ts` | linear fence scan producing stable segment ids |
| `getActionMessage` / `decodeOpenPanelActionMessage` | `openui/openui-renderer.tsx` | action whitelist and panel-action codec |
| `HtmlArtifactDef` / `OpenUIHtmlFrame` | `openui/html-artifact.tsx` | validated, sandboxed artifact rendering |
| `validateAndNormalizeOpenUIHtmlArtifact` | `web/protocol/src/openui-artifact.ts` | CSP sanitizer + 1MB cap |
| `buildOpenUIPrompt` | `web/protocol/src/openui-prompt.ts` | mode/artifact prompt generation from the spec |
| `generate-openui-contract.ts` | `web/design/scripts/` | spec/JSON-schema sync gate |

## Contract checks

`openui-render-check.tsx` runs the canned program through the real library in three stages:

1. Parse with `createParser(openUILibrary.toJSONSchema(), "Root")`; fail on validation errors or unresolved references.
2. `renderToStaticMarkup` of the `Renderer`; assert expected markup (cards, tables, sanitized chart colors, artifact iframe attributes, absence of unsafe anchors/scripts).
3. Client render into happy-dom with `act()` so recharts 3.x mount effects fire and SVG is actually painted (static markup can never emit it because chart sizing happens in effects).

It also unit-asserts segment identity invariants (a completed block stays stable when text is appended after it), the `data.tsx` sort/format helpers, and that unsafe `HtmlArtifact` documents and `javascript:` citation URLs never render. The check runs in `npm run check:rendering`; see [tooling](how-to-contribute--tooling).

## Integration points

- The chat shell uses it via `TextRendererComponent`: `FleetPiAgentChat` passes `GenerativeTextRenderer` (through `inline-renderer.tsx`) into `buildAssistantElements`.
- The app supplies `onOpenUIAction`, `onOpenUIArtifactReady`, and `onOpenArtifact` callbacks, which thread through `FleetPiAgentChat` → `AssistantMessage` → `OpenUIBlock` → `OpenUIArtifactProvider`.
- The artifacts panel lists session OpenUI blocks via `collectSessionOpenUIBlocks` (`fleet-pi/pi/artifacts-utils.ts`). See [panels and settings](packages--web-design--panels-settings).
- `PanelAction` depends on `RightPanelIdSchema` / `WorkspaceRelativePathSchema` in `web/protocol/src/fleet-contract.ts`; new panel ids must be added there first.

## Entry points for modification

- **Add a component**: define a `defineComponent` def with a zod props schema, add it to the `createLibrary` list in `openui-library.tsx`, run `pnpm --dir web --filter @prime-agent/web-design generate:openui-contract`, and extend the canned program in `openui-render-check.tsx` to cover it.
- **Change what the model is told**: edit rules/examples in `web/protocol/src/openui-prompt.ts`; regenerate the contract if the library changed.
- **Tighten artifact security**: `web/protocol/src/openui-artifact.ts` (protocol package, shared by server handlers too) plus assertions in the render check.
- **Add a new host action**: extend `getActionMessage` with a validated action type and a matching codec/decoder in the app.

## Key source files

| File | Role |
| --- | --- |
| `web/design/src/components/openui/openui-library.tsx` | component registry |
| `web/design/src/components/openui/openui-renderer.tsx` | segment renderer + action bridge |
| `web/design/src/components/openui/openui-utils.ts` | fence segmentation |
| `web/design/src/components/openui/html-artifact.tsx` | artifact iframe rendering |
| `web/design/src/components/openui/data.tsx` | DataTable/MetricGroup + helpers |
| `web/design/scripts/generate-openui-contract.ts` | contract generation/check |
| `web/design/scripts/openui-render-check.tsx` | render harness |
| `web/protocol/src/openui-prompt.ts` | prompt builder |
| `web/protocol/src/openui-signatures.ts` | generated prompt spec |
| `web/protocol/src/openui-artifact.ts` | artifact validation/CSP |
| `web/server/src/prime-bridge.ts` | consumes `buildOpenUIPrompt` |

## Related

- [Web design](packages--web-design) — package overview
- [OpenUI artifacts](features--openui-artifacts) — persistence and CSP security
- [Panels and settings](packages--web-design--panels-settings) — where PanelAction lands
- [Tooling](how-to-contribute--tooling) — contract checks in CI
