# Patterns and conventions

Fleet's engineering boundaries are explicit in `AGENTS.md` and
`ARCHITECTURE.md`. The patterns below are the conventions that most often
affect a change across the web packages.

## Keep runtime knowledge server-side

Browser modules in `web/app` and presentation modules in `web/design` must not
import upstream runtime packages. Add or change an HTTP handler under
`web/server/src/handlers/`, export it from `web/server/src/index.ts`, and mount
it through a thin route wrapper in `web/app/src/routes/api/`.
`scripts/check-web-boundaries.mjs` scans the browser source roots and fails on a
forbidden runtime import.

Use the supported `AgentConnection` seam. Do not pass `AgentSession`,
`SessionManager`, extension callbacks, kernel handles, or other mutable
process-local objects into the browser or protocol package.

## Treat protocol types as a shared contract

Put browser-safe event, request, response, and presentation shapes in
`web/protocol/src/`. Add matching Zod validation under
`web/protocol/src/schemas/` when a value crosses HTTP or persistence
boundaries. The server validates incoming requests; the browser validates
responses and stream frames through `web/app/src/lib/pi/chat-client.ts` and
`web/app/src/lib/pi/chat-fetch.ts`.

Prefer additive protocol changes. If a change alters required fields, ordering,
meaning, or privacy, use an explicit capability or protocol version. Clients
must tolerate unknown optional capability names.

## Map typed lifecycle signals, not model prose

`web/server/src/event-mapper.ts` is the source of browser-facing lifecycle
frames. Add a presentation field only when an authoritative typed runtime event
supports it. Do not infer execution state from arbitrary assistant text, and
do not expose raw detailed reasoning as a message, diagnostic, export, or
fallback.

Presentation sidecars are Fleet state, not transcript entries. Validate them
when loading and writing, persist them atomically, and account for session
delete, fork, replacement, and compaction behavior.

## Keep reducers and adapters testable

Pure state transitions such as `applyChatStreamEvent` in
`web/app/src/lib/pi/chat-stream-state.ts` should remain separate from React
effects and network calls. Keep transport code in
`web/app/src/lib/pi/chat-client.ts`,
`web/app/src/lib/pi/chat-fetch.ts`,
`web/app/src/lib/pi/use-pi-chat-messaging.ts`, and the server handlers. Use
deterministic in-process connection doubles from
`web/server/src/in-process-test-connection.ts` for adapter tests.

## Handle lifecycle and failure explicitly

Wrap HTTP handlers with `wrapApiHandler` from
`web/server/src/wrap-api-handler.ts`. Return the shared `FleetErrorEnvelope`,
scrub local filesystem details, and preserve actionable remediation codes.
Distinguish a missing or unresumable session from a server fault.

For streams, preserve the difference between active-turn NDJSON and
out-of-turn SSE. Keep sequence and generation semantics explicit. A bounded
replay buffer is not a durable event log; overflow and process restart must
lead to hydration or resync.

## Respect bundle and component checks

Heavy chat surfaces stay lazy when the browser bundle contract requires it.
`web/app/scripts/check-bundle-budget.mjs` checks the eager graph and forbidden
chunks. Design changes should pass the generated OpenUI, component registry,
message identity, plan contract, and rendering checks in
`web/design/package.json`.

Use top-level imports, precise TypeScript types, and normal workspace package
boundaries. Avoid `any` unless an external boundary truly cannot be modeled.
Use pnpm from the workspace root; do not add a root `package-lock.json`.

## Release changes

Changes to the published `@qredence/fleet` package need a Changeset unless
they are documentation-only, CI-only, or internal. Runtime engine changes
belong upstream; keep Fleet's pin and adapter compatibility aligned with
`PRIME_AGENT_RUNTIME.json`. Do not publish or deploy as a local validation
step.

## Source references

- `AGENTS.md` — repository-wide execution and product-boundary rules.
- `ARCHITECTURE.md` — ownership, lifecycle, privacy, and dependency direction.
- `docs/reference/adapter-contract.md` — durable browser/server semantics.
- `docs/guides/upstream-runtime.md` — runtime pin procedure.
- `CONTRIBUTING.md` — branch, test, Changeset, and pull-request workflow.

See [development workflow](how-to-contribute--development-workflow) for the normal change
cycle and [testing](how-to-contribute--testing) for focused validation.