# API

Public interfaces: agent session (`packages/agent/src/index.ts`), AI stream (`packages/ai/src/index.ts`), web wire contracts (`web/protocol/src/chat-protocol.ts`), daemon protocol (`packages/agent/src/protocol.ts`). Key contracts: `AgentEvent`, `AgentMessage`, `AgentTool`, `ChatStreamEvent`, `ChatAttachment`, `ProjectId`. Adapter (`web/server/src/prime-bridge.ts`) exposes HTTP surface consuming these contracts.

Related: [Daemon protocol](api--daemon-protocol), [Web API](api--web-api)
