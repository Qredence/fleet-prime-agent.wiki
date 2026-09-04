# OpenUI rendering

Active contributors: Zachary BENSALEM

## Purpose

The OpenUI layer renders structured generative UI and validated HTML artifacts
inside Fleet components. Component signatures and action contracts are shared
with the protocol package; rendering stays in
`web/design/src/components/openui/`.

## Component library

`web/design/src/components/openui/openui-library.tsx` registers typed
components such as buttons, text, headings, badges, inputs, cards, tables,
charts, progress, dialogs, and trusted panel actions. Each component declares
Zod props through `defineComponent`. Interactive controls call
`useTriggerAction`, while `PanelAction` creates a typed
`fleet.open_panel` action constrained by `RightPanelIdSchema` and
`WorkspaceRelativePathSchema`.

Generated signatures are checked against
`web/protocol/src/openui-signatures.ts` and
`web/protocol/src/openui-schema.generated.json`. The generation and render
checks are wired by `web/design/package.json`.

## HTML artifacts

`web/design/src/components/openui/html-artifact.tsx` validates an artifact
with `validateAndNormalizeOpenUIHtmlArtifact`, renders safe documents in an
`iframe sandbox="allow-scripts"` with `srcDoc`, and provides rendered/raw
views. Streaming artifacts show a placeholder. Once a valid artifact finishes,
the component reports an `OpenUIArtifactCandidate` to the app, which persists
it through `PUT /api/chat/artifacts`.

The validator in `web/protocol/src/openui-artifact.ts` enforces a one-megabyte
limit, rejects unsafe elements and schemes, blocks external resources and
network APIs, and injects a canonical CSP meta tag. Invalid documents render a
diagnostic instead of an iframe.

```mermaid
graph LR
    Model["OpenUI model output"] --> Candidate["OpenUI artifact candidate"]
    Candidate --> Validate["protocol HTML validator"]
    Validate --> Render["sandboxed iframe or diagnostic"]
    Render --> Persist["web/app persistence callback"]
    Persist --> API["PUT /api/chat/artifacts"]
    API --> Presentation["Fleet presentation artifact"]
```

## Entry points for modification

Add a generative component in `openui-library.tsx` with a precise Zod prop
schema, then update the generated signature contract and checks. Change HTML
safety in `web/protocol/src/openui-artifact.ts`, not in the renderer alone.
Keep panel actions limited to the protocol's trusted action shapes.

## Key source files

| File | Purpose |
| --- | --- |
| `web/design/src/components/openui/openui-library.tsx` | OpenUI component registry |
| `web/design/src/components/openui/html-artifact.tsx` | HTML rendering and persistence callback |
| `web/design/src/components/openui/open-panel-action-message.ts` | Trusted panel action decoding |
| `web/protocol/src/openui-artifact.ts` | HTML validation and normalization |
| `web/protocol/src/openui-signatures.ts` | Component signature contract |
| `web/protocol/src/openui-schema.generated.json` | Generated schema |
| `web/design/scripts/generate-openui-contract.ts` | Contract generation |
| `web/design/scripts/openui-render-check.tsx` | Render validation |

See [OpenUI artifacts](features--openui-artifacts) for the full
request, persistence, and presentation path.
