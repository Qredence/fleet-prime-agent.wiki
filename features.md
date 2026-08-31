# Features

Fleet Prime Agent turns the upstream Prime Agent engine into a product: a streaming chat interface, rich tool cards, a slash-command surface ported from the TUI, and an engine-backed presentation model that keeps sessions looking the same after a reload. Every feature here is a collaboration between three packages: the TanStack Start client (`web/app`), the design system (`web/design`), and the bridging web server (`web/server`), with `web/protocol` defining the wire contract they share. The engine itself is never modified — Fleet only maps its events, commands, and session state into browser-shaped UI (see [architecture](overview--architecture)).

## Pages

- [Streaming chat](features--streaming-chat) — the end-to-end turn lifecycle: NDJSON turn stream, SSE side channel with ring-buffer replay, optimistic sends, and reconciliation.
- [Tool cards](features--tool-cards) — how engine tool calls become the streaming cards users see, from `input-streaming` to output, diffs, todos, and citations.
- [Slash commands](features--slash-commands) — the `/` palette, UI-side commands, bridge-side commands, and the four session commands the engine executes itself.
- [Session presentation](features--session-presentation) — the revisioned engine-side rendering state (goal, RLM children, user bash, refinements, artifacts) and its plan-presentation sidecar.

Related surface pages elsewhere in the wiki: [projects and sessions](features--projects-and-sessions), [providers and models](features--providers-and-models), [OpenUI artifacts](features--openui-artifacts), [workspace browsing](features--workspace-browsing), and [managed kernels](features--managed-kernels). The wire-level details behind all of them are in [web API](api--web-api) and the [chat stream event](primitives--chat-stream-event) primitive.
