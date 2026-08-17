# Glossary

- Agent session: persistent IPython-backed conversation (`packages/coding-agent/src/core/session-manager.ts`).
- Daemon: background agent process (`DaemonAgentConnection`, `DaemonClient` in `packages/coding-agent/src/modes/daemon/`).
- Subagent / RLM: recursive agent (`rlm(...)`, `packages/coding-agent/src/core/rlm-runtime/`).
- Extension: importable package (`packages/coding-agent/src/core/extensions/`).
- Skill: executable package (`MarkdownSkill`, `PythonSkill`) loaded via `loadSkills`.
- Compaction: context trimming (`packages/coding-agent/src/core/compaction/`).
- Protocol / contract: `web/protocol/src/chat-protocol.ts` (stream events) + `fleet-contract.ts` (attachments/projects/OpenUI).
- BEUI: design token / component library (`web/design`).
- IPython kernel provisioner: `IpythonKernelProvisioner`; lazy-provisioned (`prime-agent-runtime`).

Related: [Overview](overview)
