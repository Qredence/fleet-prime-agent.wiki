# Web app

Active contributors: Zachary BENSALEM

## Purpose

`@prime-agent/web` is the TanStack Start browser application for Fleet Prime.
It mounts the chat workspace at `/`, owns browser state and project/session
navigation, and exposes server-only route wrappers under
`web/app/src/routes/api/`. Browser feature modules communicate with the server
through the typed client in `web/app/src/lib/pi/chat-client.ts`.

## Directory layout

```text
web/app/
├── src/routes/
│   ├── __root.tsx                 # document shell and providers
│   ├── index.tsx                  # "/" chat workspace
│   └── api/                       # TanStack Start server route wrappers
├── src/lib/pi/
│   ├── chat-client.ts             # typed HTTP/SSE client
│   ├── chat-fetch.ts              # fetch, schema parsing, NDJSON reader
│   ├── chat-stream-state.ts       # pure stream reducer
│   ├── use-pi-chat.ts             # session and conversation state
│   ├── use-pi-chat-messaging.ts   # turn transport and optimistic messages
│   ├── use-agent-tabs.ts           # main/subagent tabs
│   └── use-chat-workspace-data.ts # workspace view model
├── playwright/                    # browser smoke tests
├── scripts/                       # bundle checks
├── vite.config.ts
└── vitest.config.ts
```

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `ChatWorkspaceShell` | `web/app/src/lib/pi/chat-workspace-shell.tsx` | Composes sidebar, active conversation, tabs, panels, and dialogs |
| `useChatWorkspaceData` | `web/app/src/lib/pi/use-chat-workspace-data.ts` | Groups session, chat, composer, panel, and settings state |
| `chatClient` | `web/app/src/lib/pi/chat-client.ts` | Typed browser API surface |
| `usePiChat` | `web/app/src/lib/pi/use-pi-chat.ts` | Session lifecycle, messages, SSE, and actions |
| `applyChatStreamEvent` | `web/app/src/lib/pi/chat-stream-state.ts` | Pure event-to-state reducer |
| `useAgentTabs` | `web/app/src/lib/pi/use-agent-tabs.ts` | Main-agent and RLM child tab state |
| `useSubagentChat` | `web/app/src/lib/pi/use-subagent-chat.ts` | Child transcript hydration and live SSE |

## How it works

```mermaid
graph TD
    Root["__root.tsx"] --> Workspace["ChatWorkspaceShell"]
    Workspace --> Data["useChatWorkspaceData"]
    Data --> Queries["chat-queries.ts"]
    Data --> Pi["usePiChat"]
    Pi --> Client["chat-client.ts"]
    Client --> Routes["routes/api/*"]
    Routes --> Server["@prime-agent/web-server"]
    Workspace --> Design["@prime-agent/web-design"]
```

The root route provides React Query, the motion runtime, analytics setup, and
the document shell. The UI route renders one workspace rather than routing
between sessions. Session and project identity are state managed by
`useChatWorkspaceData` and persisted with `useChatStorage`.

![Fleet workspace showing the chat surface and right-side panels](../../images/web-app-workspace.png)

API files under `web/app/src/routes/api/` are thin `createFileRoute` wrappers.
They are server-only imports and do not make Prime Agent types available to
browser components. The boundary is checked by
`scripts/check-web-boundaries.mjs`.

## State and build constraints

TanStack Query handles catalogs, settings, resources, projects, and workspace
tree data. React state handles the push-based conversation and active stream.
`localStorage` stores active session/project metadata and UI preferences;
`sessionStorage` stores per-session SSE cursors.

Vite and TanStack Start are configured in `web/app/vite.config.ts`.
`web/app/scripts/check-bundle-budget.mjs` checks the eager client graph and
keeps heavy panels and dialogs lazy. Playwright uses
`web/app/playwright/`; unit tests use Vitest and happy-dom.

## Entry points for modification

Add a server capability in `web/server` and `web/protocol` before adding its
client method and API route wrapper. Change stream behavior in
`web/app/src/lib/pi/chat-stream-state.ts` or
`web/app/src/lib/pi/use-pi-chat-messaging.ts`; change shell composition in
`web/app/src/lib/pi/chat-workspace-shell.tsx`. Run the affected package tests
and the bundle check for layout or lazy-loading changes.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/routes/__root.tsx` | Root providers and document shell |
| `web/app/src/routes/index.tsx` | UI route |
| `web/app/src/routes/api/` | Server route wrappers |
| `web/app/src/lib/pi/chat-workspace-shell.tsx` | Workspace composition |
| `web/app/src/lib/pi/use-chat-workspace-data.ts` | View-model orchestration |
| `web/app/src/lib/pi/chat-client.ts` | Typed API calls |
| `web/app/src/lib/pi/chat-fetch.ts` | Fetch, errors, schema validation, NDJSON |
| `web/app/src/lib/pi/chat-stream-state.ts` | Stream reducer |
| `web/app/src/lib/pi/use-pi-chat.ts` | Conversation and session lifecycle |
| `web/app/scripts/check-bundle-budget.mjs` | Eager bundle contract |

See [chat state](packages--web-app--chat-state) and [API client](packages--web-app--api-client) for the
implementation details.
