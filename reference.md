# Reference

Index of the reference pages. Each page documents a cross-cutting surface of the repository: how the agent is configured, the data shapes it persists and streams, and the dependency landscape that holds the workspace together. These pages cut across the per-package deep dives in [Packages](packages).

- [Configuration](reference--configuration), every way the agent is configured: environment variables, the JSON settings manager, `auth.json` credentials, `packages/coding-agent/src/config.ts` constants, and the toolchain config files.
- [Data models](reference--data-models), the core data shapes: the session JSONL transcript format, the web `ChatStreamEvent` wire union, `AgentMessage`, the model registry `Model` type, and the daemon protocol version constants.
- [Dependencies](reference--dependencies), the dependency landscape: the workspace package graph (npm `packages/*` vs pnpm `web/`), key third-party dependencies per package, and the version policy.

Related reading: [Glossary](overview--glossary) defines the project-specific terms these pages use, and [Patterns and conventions](how-to-contribute--patterns-and-conventions) records the release and versioning rules that apply to dependency changes.
