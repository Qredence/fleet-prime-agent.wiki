# Features

Active contributors: Zachary BENSALEM

Fleet's features cross the browser, server adapter, protocol, and design
packages. Each page below follows the data flow rather than describing only
one implementation directory.

| Feature | What it covers |
| --- | --- |
| [Streaming chat](features--streaming-chat) | Active turns, NDJSON, SSE, replay, resync, and cancellation |
| [Projects and sessions](features--projects-and-sessions) | Project registry, session lifecycle, persistence, and forks |
| [Subagent conversations](features--subagent-conversations) | RLM child authorization, tabs, transcripts, and child streams |
| [Plans and queue](features--plans-and-queue) | Agent/plan modes, queued prompts, and durable plan decisions |
| [Session presentation](features--session-presentation) | Goals, recaps, artifacts, refinements, and revisioned sidecars |
| [Tool cards](features--tool-cards) | Tool normalization and user-facing activity rendering |
| [Providers and models](features--providers-and-models) | Catalogs, credentials, OAuth, custom providers, and model patterns |
| [OpenUI artifacts](features--openui-artifacts) | Generated UI, HTML validation, storage, and artifact access |
| [Workspace browsing](features--workspace-browsing) | Contained tree/file access and project directory selection |
| [Managed kernels](features--managed-kernels) | IPython provisioning and health reporting |
| [Slash commands](features--slash-commands) | Local and server-side command routing |

The packages that implement these features are listed in
[packages](packages). Shared event and presentation types are in
[the protocol primitives](primitives--chat-stream-event).
