### [Overview](overview)
  - [Architecture](overview--architecture)
  - [Getting started](overview--getting-started)
  - [Glossary](overview--glossary)

---

[By the numbers](by-the-numbers)

---

[Lore](lore)

---

[Fun facts](fun-facts)

---

### [How to contribute](how-to-contribute)
  - [Development workflow](how-to-contribute--development-workflow)
  - [Testing](how-to-contribute--testing)
  - [Debugging](how-to-contribute--debugging)
  - [Patterns and conventions](how-to-contribute--patterns-and-conventions)
  - [Tooling](how-to-contribute--tooling)

---

### [Packages](packages)
  - [Agent package (`packages/agent`)](packages--agent)
  - [AI package (`packages/ai`)](packages--ai)
    - [AI models (`packages/ai/src/models.generated.ts`)](packages--ai--models)
    - [AI providers (`packages/ai/src/providers/`)](packages--ai--providers)
  - [Coding agent package (`packages/coding-agent`)](packages--coding-agent)
    - [Session runtime (`packages/coding-agent/src/core/session-manager.ts`)](packages--coding-agent--session-runtime)
    - [Coding agent tools (`packages/coding-agent/src/core/tools/`)](packages--coding-agent--tools)
    - [CLI (`packages/coding-agent/src/cli/args.ts`)](packages--coding-agent--cli)
    - [Daemon (`packages/coding-agent/src/modes/daemon/`)](packages--coding-agent--daemon)
    - [Interactive mode (`packages/coding-agent/src/modes/`)](packages--coding-agent--interactive-mode)
    - [Skills (`packages/coding-agent/src/core/skills/`)](packages--coding-agent--skills)
    - [Extensions (`packages/coding-agent/src/core/extensions/`)](packages--coding-agent--extensions)
    - [Refinement (`packages/coding-agent/src/core/refinement/`)](packages--coding-agent--refinement)
    - [RLM runtime (`packages/coding-agent/src/core/rlm-runtime/`)](packages--coding-agent--rlm-runtime)
  - [Prime Agent runtime (`prime-agent-runtime/`)](packages--prime-agent-runtime)
  - [TUI (`packages/tui`)](packages--tui)
  - [Web app (`web/app`)](packages--web-app)
  - [Web design (`web/design`)](packages--web-design)
  - [Web protocol (`web/protocol`)](packages--web-protocol)
  - [Web server (`web/server`)](packages--web-server)

---

### [Features](features)
  - [Streaming chat](features--streaming-chat)
  - [Tool cards](features--tool-cards)
  - [Providers and models (`packages/ai`)](features--providers-and-models)
  - [Sessions and branching](features--sessions-and-branching)
  - [Slash commands](features--slash-commands)
  - [MCP](features--mcp)
  - [OAuth](features--oauth)

---

### [Primitives](primitives)
  - [Agent message (`AgentMessage`)](primitives--agent-message)
  - [Chat stream event (`ChatStreamEvent`)](primitives--chat-stream-event)

---

### [API](api)
  - [Daemon protocol (`packages/agent/src/protocol.ts`)](api--daemon-protocol)
  - [Web API (`web/app/src/routes/api/`)](api--web-api)

---

### [Deployment](deployment)
  - [Installer (`install.sh`)](deployment--installer)
  - [Release pipeline](deployment--release-pipeline)

---

[Security](security)

---

[How to monitor](how-to-monitor)

---

### [Background](background)
  - [Design decisions](background--design-decisions)

---

[Cleanup opportunities](cleanup-opportunities)

---

### [Reference](reference)
  - [Configuration (`packages/coding-agent/src/config.ts`)](reference--configuration)
  - [Data models](reference--data-models)
  - [Dependencies](reference--dependencies)

---

[Maintainers](maintainers)
