# Features

Active contributors: Zachary BENSALEM

Fleet features are cross-cutting capabilities that span the wire protocol (`web/protocol`), the adapter server (`web/server`), and the browser UI (`web/app` + `web/design`). None of them lives in a single package: a feature like streaming chat is defined as much by the NDJSON frame contract as by the React reducer that folds those frames into a transcript, and slash commands are split between the client dispatcher and the upstream engine's session executor. The pages below trace each capability end to end.

## Feature pages

| Feature | Summary |
| --- | --- |
| [Streaming chat](features--streaming-chat) | Turn lifecycle over `POST /api/chat` NDJSON and the `GET /api/chat/events` SSE channel, including ring-buffer replay, reconnect, abort, and queued steering/follow-ups. |
| [Tool cards](features--tool-cards) | How `tool` stream frames become dedicated UI cards, and how `tool-Question` dialogs are answered through `POST /api/chat/question`. |
| [Projects and sessions](features--projects-and-sessions) | The project registry (`fleet-projects.json`), opaque project/session ids, and the create/resume/rename/delete/fork/clone session lifecycle. |
| [Providers and models](features--providers-and-models) | Provider authentication, the model registry, model discovery, and the composer's model/effort selection. |
| [OpenUI artifacts](features--openui-artifacts) | Model-generated HTML UI artifacts, sanitized and rendered in a strict CSP sandbox, with per-session artifact persistence. |
| [Session presentation](features--session-presentation) | The `PrimeAgentSessionPresentation` sidecar (user bash, RLM tree, refinements, goals, artifact runs, reasoning summary) and how it is persisted and hydrated. |
| [Slash commands](features--slash-commands) | The two command classes: backend session commands executed by the engine (`/compact`, `/refine`, `/goal`, `/autonomous`) and client-side commands dispatched in the browser, plus the autocomplete catalog. |
| [Workspace browsing](features--workspace-browsing) | Workspace tree and file endpoints backing the file panel, file previews, and `@`-references from the composer. |

## Where to go next

- [Architecture](overview--architecture) for the layer map and the two transport boundaries.
- [Web API](api--web-api) for the full endpoint reference.
- [Web server](packages--web-server) and [Web app](packages--web-app) for package-level internals.
