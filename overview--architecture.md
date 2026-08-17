# Architecture

Prime Agent splits into an npm workspace (`packages/`) and a pnpm workspace (`web/`). The agent runtime (`packages/agent`) defines session events (`AgentEvent` in `packages/agent/src/types.ts`). The AI layer (`packages/ai`) abstracts providers (`packages/ai/src/providers/openai-completions.ts`, `anthropic.ts`, `bedrock-converse-stream`). Coding agent (`packages/coding-agent`) provides CLI (`packages/coding-agent/src/cli/args.ts`), interactive mode (`packages/coding-agent/src/modes/`), skills (`packages/coding-agent/src/core/skills/`), extensions (`packages/coding-agent/src/core/extensions/`), and compaction (`packages/coding-agent/src/core/compaction/`).

Web surface (`web/app`, `web/design`, `web/protocol`, `web/server`) consumes `createAgentSession` and `AgentSessionEvent` through `prime-bridge.ts`. The adapter links `@earendil-works/*` packages via `pnpm link:` (see `AGENTS.md`).

Key contracts: `chat-protocol.ts` (`NDJSON` stream events: `start`, `delta`, `tool`, `thinking`, `plan`, `state`, `queue`, `compaction`, `retry`, `done`, `error`); `fleet-contract.ts` (`ChatAttachment`, `ProjectId`, zod schemas); `openui-prompt.ts` (UI wire contract).

```mermaid
flowchart LR
  web/app --> web/server
  web/server --> packages/coding-agent
  packages/coding-agent --> packages/agent
  packages/agent --> packages/ai
  packages/ai --> providers
```

Related: [Overview](overview), [Packages index](packages)
