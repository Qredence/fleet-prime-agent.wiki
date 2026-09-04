# OpenUI artifacts

Active contributors: Zachary BENSALEM

## Purpose

Fleet supports structured generative UI and durable OpenUI HTML artifacts.
Generated documents are validated in the protocol package, rendered in a
sandboxed iframe, and stored as Fleet presentation artifacts only after the
assistant turn finishes.

## Structured UI

`web/design/src/components/openui/openui-library.tsx` registers Zod-described
components and trusted `PanelAction` controls. Generated signatures are
checked against `web/protocol/src/openui-signatures.ts` and
`web/protocol/src/openui-schema.generated.json`. Actions are decoded by
`web/design/src/components/openui/open-panel-action-message.ts` and routed
back to the workspace shell.

## HTML artifact flow

```mermaid
graph LR
    Output["OpenUI output"] --> Validate["validateAndNormalizeOpenUIHtmlArtifact"]
    Validate --> Render["sandboxed iframe"]
    Render --> Candidate["OpenUIArtifactCandidate"]
    Candidate --> Client["web/app persist callback"]
    Client --> Handler["PUT /api/chat/artifacts"]
    Handler --> Presentation["PrimeAgentSessionPresentation artifact"]
    Presentation --> Panel["Artifacts panel"]
```

`web/protocol/src/openui-artifact.ts` caps documents at one megabyte, rejects
unsafe elements, external resources, network APIs, and unsafe schemes, and
injects a canonical CSP meta tag. `web/design/src/components/openui/html-artifact.tsx`
renders valid documents with `sandbox="allow-scripts"` and shows raw
diagnostics for invalid documents.

`web/server/src/handlers/chat-openui-artifact.ts` validates and stores the
payload through `PrimeBridge.upsertPresentationArtifact`. Deterministic IDs
make retries idempotent. The app connects the artifact to its assistant
message and the Artifacts panel.

## Entry points for modification

Change safety rules in `web/protocol/src/openui-artifact.ts`, not only in the
renderer. Add components with precise schemas and update the generated
contract checks. Add server tests for rejection cases and browser tests for
rendered/raw/diagnostic states.

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/openui-artifact.ts` | HTML validation and normalization |
| `web/protocol/src/openui-signatures.ts` | Component signatures |
| `web/protocol/src/openui-schema.generated.json` | Generated OpenUI schema |
| `web/protocol/src/openui-prompt.ts` | Mode-specific OpenUI prompt |
| `web/design/src/components/openui/openui-library.tsx` | Component registry |
| `web/design/src/components/openui/html-artifact.tsx` | HTML renderer |
| `web/design/src/components/openui/open-panel-action-message.ts` | Action decoding |
| `web/server/src/handlers/chat-openui-artifact.ts` | Durable artifact endpoint |
| `web/server/src/prime-agent-presentation.ts` | Presentation persistence |

See [the design OpenUI page](packages--web-design--openui).
