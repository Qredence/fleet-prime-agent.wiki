# Coding agent package (`packages/coding-agent`)

CLI SDK (`packages/coding-agent/src/core/sdk/`), session manager (`packages/coding-agent/src/core/session-manager.ts` — current session version 3, `CURRENT_SESSION_VERSION`), compaction (`packages/coding-agent/src/core/compaction/`), skills (`packages/coding-agent/src/core/skills/`), extensions (`packages/coding-agent/src/core/extensions/`), tools (`packages/coding-agent/src/core/tools/`), CLI args (`packages/coding-agent/src/cli/args.ts`), interactive mode (`packages/coding-agent/src/modes/`), daemon (`packages/coding-agent/src/modes/daemon/`), themes (`packages/coding-agent/src/theme/`), auth storage (`packages/coding-agent/src/core/auth-storage/`).

Public entry: `createAgentSession`, `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, `SessionManager`.

Related subpages: [Session runtime](packages--coding-agent--session-runtime), [CLI](packages--coding-agent--cli), [Daemon](packages--coding-agent--daemon), [Interactive mode](packages--coding-agent--interactive-mode), [Skills](packages--coding-agent--skills), [Extensions](packages--coding-agent--extensions), [Tools](packages--coding-agent--tools), [Refinement](packages--coding-agent--refinement), [RLM runtime](packages--coding-agent--rlm-runtime)
