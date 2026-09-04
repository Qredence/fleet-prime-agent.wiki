# Event mapper

Active contributors: Zachary BENSALEM

## Purpose

`web/server/src/event-mapper.ts` translates `AgentConnectionEvent` and
`AgentSessionEvent` values into `ChatStreamEvent` frames. It owns the
browser-safe projection for text, tools, queue state, errors, plans, retries,
compaction, RLM children, user bash, goals, recaps, refinements, and controlled
reasoning summaries.

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `EventMapperState` | `web/server/src/event-mapper.ts` | Transient run state plus durable presentation data |
| `createEventMapperState` | `web/server/src/event-mapper.ts` | Creates a clean session mapper |
| `mapAgentConnectionEvent` | `web/server/src/event-mapper.ts` | Maps connection-level events |
| `mapAgentSessionEvent` | `web/server/src/event-mapper.ts` | Maps the inner session event union |
| `computeRlmExecutionTree` | `web/server/src/event-mapper.ts` | Derives child depth and parent/child indexes |
| `safeRlmChild` | `web/server/src/event-mapper.ts` | Produces a presentation-safe child record |
| `createFleetErrorEnvelope` | `web/server/src/event-mapper.ts` | Classifies runtime failures and remediation |

## Mapping flow

```mermaid
graph LR
    Runtime["AgentConnectionEvent"] --> Dispatch["mapAgentConnectionEvent"]
    Dispatch --> Core["agent / turn / message / tool events"]
    Dispatch --> Session["goal / RLM / bash / recap / refine events"]
    Core --> Message["ChatMessage + tool parts"]
    Session --> Presentation["revisioned session presentation"]
    Message --> Frames["ChatStreamEvent"]
    Presentation --> Frames
    Frames --> Browser["web/app reducer"]
```

At the beginning of a run, the mapper resets transient IDs and accumulators.
Assistant text deltas append to the current assistant message; tool starts,
updates, and ends update typed tool parts. Terminal frames carry the assembled
message and current presentation. `session_replaced` and `session_resynced`
reset the run and emit settlement frames rather than pretending an old
assistant bubble completed.

Tool names are normalized by `categorizeTool`. Built-in IPython, bash,
filesystem, question, plan, RLM, MCP, and custom tools receive stable
categories and `tool-*` names. Questions are normalized into the wire shape
used by `PendingDialogRegistry`.

## Presentation projection

Typed events mutate the presentation record instead of becoming arbitrary
assistant prose. Bash output is capped with the upstream `truncateTail`
helper. RLM updates are sanitized, indexed with `computeRlmExecutionTree`, and
reflected in related artifact status. Goal, recap, refinement, session rename,
thinking-level, and service-tier updates are stored as explicit fields.

The mapper can emit `reasoning` only as a controlled summary when the runtime
provides an approved typed lifecycle signal. Raw detailed provider reasoning is
not promoted to a normal message part or fallback text. Sensitive payload keys
are recursively removed at the server boundary.

## Errors and compatibility

`createFleetErrorEnvelope` classifies authentication, rate-limit, context,
kernel, timeout, extension, disconnect, and unknown failures. The handler
wrapper adds path scrubbing and the shared error envelope. The mapper retains
legacy entry points for tests while the bridge subscribes to the supported
connection union.

Unknown bookkeeping events produce no browser frame. New session event cases
should be handled explicitly; the mapper's exhaustiveness checks prevent
silent promotion of unsupported runtime details.

## Entry points for modification

Add a new browser-visible lifecycle signal in the protocol first, then update
the relevant mapping branch and deterministic mapper tests. If the change
touches presentation, keep revisions monotonic and update
`web/server/src/prime-agent-presentation.ts` or the plan sidecar logic as
appropriate. Validate privacy behavior in both live and hydrated paths.

## Key source files

| File | Purpose |
| --- | --- |
| `web/server/src/event-mapper.ts` | Runtime-to-browser translation |
| `web/protocol/src/chat-protocol.ts` | Frame and presentation types |
| `web/protocol/src/schemas/chat.ts` | Event and presentation validation |
| `web/server/src/prime-agent-presentation.ts` | Artifact and sidecar helpers |
| `web/server/src/wrap-api-handler.ts` | Error-envelope transport |
| `web/server/src/__tests__/event-mapper.test.ts` | Mapping, privacy, and lifecycle tests |

See [chat stream event](primitives--chat-stream-event) for the output
union and [session presentation](features--session-presentation) for
durable fields.
