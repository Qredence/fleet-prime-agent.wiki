# Web API (`web/app/src/routes/api/`)

HTTP routes (`post-chat`, `attach`, etc.) receive NDJSON stream events and emit SSE out-of-turn events (`AgentSessionEvent`). Adapter (`web/server/src/event-mapper.ts`) maps agent events to web events. The adapter is the only web package importing `@earendil-works/*`. Contracts (`chat-protocol.ts`, `fleet-contract.ts`) must stay synchronized with adapter updates.

Related: [Web server](packages--web-server), [Web protocol](packages--web-protocol)
