# Web protocol

Active contributors: Zachary BENSALEM

## Purpose

`@prime-agent/web-protocol` defines the browser-safe contract shared by
`web/server`, `web/app`, and `web/design`. It contains TypeScript models,
Zod request/response schemas, provider and model catalogs, OpenUI validation,
and the Fleet-specific contract in `web/protocol/src/fleet-contract.ts`.

## Directory layout

```text
web/protocol/src/
├── chat-protocol.ts          # wire types and stream events
├── chat-protocol.zod.ts      # schema barrel
├── chat-types.ts             # messages and parts
├── fleet-contract.ts         # project, session, attachment, and event contract
├── model-patterns.ts         # model enablement matching
├── provider-catalog.ts       # provider metadata and IDs
├── openui-artifact.ts        # HTML artifact validation
├── openui-prompt.ts          # mode-specific prompt text
├── openui-signatures.ts      # generated OpenUI component signatures
└── schemas/                  # Zod schemas by domain
```

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `ChatStreamEvent` | `web/protocol/src/chat-protocol.ts` | Union consumed by both active-turn NDJSON and session SSE |
| `ChatMessage` and parts | `web/protocol/src/chat-types.ts` | Browser transcript projection |
| `FleetErrorEnvelope` | `web/protocol/src/chat-protocol.ts` | Shared structured error and remediation shape |
| `ProjectIdSchema` and session schemas | `web/protocol/src/fleet-contract.ts` | Opaque identifier and project validation |
| `ChatEvent` and `FleetChatToolPart` | `web/protocol/src/fleet-contract.ts` | Strict Zod-first event and tool projections |
| `PrimeAgentSessionPresentation` | `web/protocol/src/chat-protocol.ts` | Fleet-owned durable session presentation |
| `validateAndNormalizeOpenUIHtmlArtifact` | `web/protocol/src/openui-artifact.ts` | Validates and normalizes generated HTML |
| `PI_PROVIDER_CATALOG` | `web/protocol/src/provider-catalog.ts` | Provider credential metadata and IDs |

## How it works

Incoming requests are parsed by server handlers with schemas from
`web/protocol/src/schemas/`. Browser calls validate JSON responses with the
same schema family. Stream events are structurally validated by
`web/app/src/lib/pi/chat-fetch.ts`, while high-frequency delta frames use the
fast path documented in [streaming chat](features--streaming-chat).

Protocol additions should be additive or explicitly capability-gated. The
current optional feature is `reasoning-summary-v1`, exposed through
`FLEET_ADAPTER_CAPABILITIES` in `web/protocol/src/chat-protocol.ts`. Unknown
capabilities must be safe to ignore.

## Integration points

- `web/server/src/event-mapper.ts` produces `ChatStreamEvent` values.
- `web/app/src/lib/pi/chat-client.ts` consumes HTTP responses and builds
  request URLs.
- `web/app/src/lib/pi/chat-stream-state.ts` reduces stream events.
- `web/design/src/components/openui/` renders validated artifact payloads.
- `web/server/src/prime-agent-presentation.ts` validates persisted presentation
  records.

## Entry points for modification

Add a browser-visible field to the TypeScript type and its matching Zod schema,
then update the server mapper and browser consumers. Keep runtime-only data out
of the protocol. Run the protocol typecheck and the focused server/browser
tests before the full [check](how-to-contribute--testing).

## Key source files

| File | Purpose |
| --- | --- |
| `web/protocol/src/chat-protocol.ts` | Main wire types, stream union, capabilities, presentation |
| `web/protocol/src/chat-protocol.zod.ts` | Shared schema exports |
| `web/protocol/src/schemas/chat.ts` | Chat request, response, event, and presentation schemas |
| `web/protocol/src/fleet-contract.ts` | Fleet project/session/attachment/event contract |
| `web/protocol/src/openui-artifact.ts` | OpenUI HTML safety validation |
| `web/protocol/src/provider-catalog.ts` | Provider IDs, credential metadata, and env names |
| `web/protocol/src/model-patterns.ts` | Glob and exact model pattern matching |

See [data models](reference--data-models) for the main type families.
