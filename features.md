# Features

Active contributors: Zachary BENSALEM, kt, Mario Zechner

The features lens walks through Fleet Prime Agent the way a user meets it: a
chat turn that streams tokens and tool cards in real time, backed by model
providers you can log into, sessions that survive restarts and branch on
demand, slash commands for control, and MCP/OAuth for reaching outside the
workspace. Each page follows one feature end to end — engine event, adapter
frame (`web/server/src/event-mapper.ts`, contract
`web/protocol/src/chat-protocol.ts`), browser reducer, and UI surface.

| Feature | One-liner |
| --- | --- |
| [Streaming chat](features--streaming-chat) | The core turn loop: NDJSON frames from `POST /api/chat`, SSE live channel, deltas and activity labels. |
| [Tool cards](features--tool-cards) | Every tool call renders as a typed `tool-*` card (IPython, bash, diffs, plans, RLM children). |
| [Providers and models](features--providers-and-models) | ~20 LLM providers, API-key or OAuth auth, model discovery and per-session selection. |
| [Sessions and branching](features--sessions-and-branching) | JSONL transcripts, resume, fork/branch, projects, and durable presentation records. |
| [Slash commands](features--slash-commands) | Built-in, prompt, skill, and extension commands surfaced uniformly in web and TUI. |
| [MCP](features--mcp) | Model Context Protocol servers (stdio + HTTP) as tools, configured host-side. |
| [OAuth](features--oauth) | Interactive provider and MCP logins (device code / callback paste), token refresh. |

## Where features sit in the stack

Engine behavior lives upstream in `packages/coding-agent` (see
[coding-agent](packages--coding-agent)); the web adapter translates
it; the design system renders it. Primitives shared across these pages are
covered separately: [AgentMessage](primitives--agent-message),
[ChatStreamEvent](primitives--chat-stream-event).

Related lenses:

- Packages: [coding-agent index](packages--coding-agent),
  [kernel](packages--coding-agent--kernel),
  [rlm-runtime](packages--coding-agent--rlm-runtime),
  [prime-agent-runtime](packages--prime-agent-runtime)
- Overview: [architecture](overview--architecture),
  [glossary](overview--glossary)
