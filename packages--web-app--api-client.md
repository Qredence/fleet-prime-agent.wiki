# API client

Active contributors: Zachary BENSALEM

## Purpose

`web/app/src/lib/pi/chat-client.ts` is the typed browser client for Fleet's
HTTP API and stream endpoints. It constructs project/session URLs, validates
requests before sending them, validates JSON responses with shared Zod
schemas, and exposes root and subagent SSE URLs.

## Key abstractions

| Abstraction | File | Description |
| --- | --- | --- |
| `ChatClient` | `web/app/src/lib/pi/chat-client.ts` | Interface for sessions, projects, catalogs, settings, attachments, and streams |
| `chatClient` | `web/app/src/lib/pi/chat-client.ts` | Default implementation |
| `fetchJson` | `web/app/src/lib/pi/chat-fetch.ts` | Fetches JSON and raises `ChatRequestError` |
| `fetchValidatedJson` | `web/app/src/lib/pi/chat-fetch.ts` | Parses a response with a Zod schema |
| `readChatStream` | `web/app/src/lib/pi/chat-fetch.ts` | Reads newline-delimited event frames |
| `resolveChatApiUrl` | `web/app/src/lib/pi/chat-runtime-url.ts` | Applies an optional remote runtime base URL |

## Request families

The client groups methods around session creation/resume/listing, project CRUD
and directory browsing, model/provider/settings catalogs, resources and
workspace reads, attachment upload, plan/OpenUI artifact persistence, dialog
answers, queue deletion, and active turn streaming.

Calls such as `createProject`, `forkSessionIntoProject`,
`discoverModels`, `updateSettings`, and provider updates parse their request
with schemas imported from `@prime-agent/web-protocol`. Responses go through
`fetchValidatedJson`, so a malformed server response fails at the client
boundary rather than reaching components.

## Errors and streaming

`ChatRequestError` captures status, body, Fleet error code, and remediation.
Helpers classify unknown sessions, daemon disconnects, and forbidden-session
messages for recovery UI. `readChatStream` splits response chunks on newline,
validates low-frequency structural frames, and uses a fast JSON path for
high-frequency deltas and legacy compatibility frames.

`openSubagentEvents` adds `parentSessionId`, `childId`, stream generation, and
last-event cursor parameters. The browser keeps root and child cursor storage
separate.

## Integration points

- API route wrappers live under `web/app/src/routes/api/`.
- Schemas come from `web/protocol/src/chat-protocol.zod.ts`.
- Server behavior is implemented by `web/server/src/handlers/`.
- React Query hooks in `web/app/src/lib/pi/chat-queries.ts` wrap catalog calls.
- `usePiChat` and `useSubagentChat` consume stream methods.

## Entry points for modification

Add a client method only after the protocol type/schema and server handler
exist. Use `fetchValidatedJson` for structured responses and keep endpoint
URL construction in this module. Add tests beside
`web/app/src/lib/pi/chat-fetch.ts` or `chat-client` consumers for malformed
responses, error envelopes, and cursor behavior.

## Key source files

| File | Purpose |
| --- | --- |
| `web/app/src/lib/pi/chat-client.ts` | Client methods and URL construction |
| `web/app/src/lib/pi/chat-fetch.ts` | Fetch, errors, parsing, and NDJSON |
| `web/app/src/lib/pi/chat-runtime-url.ts` | Runtime base URL selection |
| `web/app/src/lib/pi/chat-queries.ts` | TanStack Query wrappers |
| `web/protocol/src/chat-protocol.zod.ts` | Shared response/request schemas |
| `web/server/src/handlers/` | Endpoint implementations |

See [Web API](api--web-api) and [web protocol](packages--web-protocol).
