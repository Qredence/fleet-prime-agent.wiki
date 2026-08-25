# Reference

Reference pages are the lookup layer of the wiki: exact configuration keys,
exact data shapes, exact dependency constraints, and who owns what. They
complement the narrative lenses — [Overview](overview),
[Packages](packages), [Features](features), and
[Primitives](primitives) — which explain behavior; this section
records facts.

Everything here was verified against the working tree and `git log` of the
repository on 2026-08-25. Configuration values quoted (defaults, limits,
paths) are read from source, not from documentation.

| Page | Covers |
| --- | --- |
| [Configuration](reference--configuration) | Every configuration surface: engine `SettingsManager` (`packages/coding-agent/src/core/settings-manager.ts`), the fleet config singleton (`web/server/src/prime-config.ts`), all environment variables actually read in code, `.npmrc`, `biome.json`, `tsconfig*.json`, `doctor.config.jsonc`, `skills-lock.json`, the `UPSTREAM` manifest, and Dependabot policy. |
| [Data models](reference--data-models) | Canonical shapes: `AgentMessage` roles and content parts, the `ChatStreamEvent` frame union (summary; depth in [primitives](primitives--chat-stream-event)), the JSONL `SessionEntry` transcript envelope, zod schema organization in `web/protocol/src/schemas/`, and the persisted attachment, plan-presentation, and presentation records. |
| [Dependencies](reference--dependencies) | Dependency profile of both install worlds (root npm workspace, `web/` pnpm workspace), the Python runtime deps of `prime-agent-runtime/`, the 7-day release-age freshness policy, and every pin/override and why it exists. |
| [Maintainers](maintainers) | Subsystem-to-person ownership map: `CODEOWNERS`, recent contributors per path from git history, last activity. Last page of the wiki. |

## Fast lookups

- "Where does my setting live?" → [Configuration: engine settings](reference--configuration#engine-settings-settingsmanager)
- "What env vars does the server read?" → [Configuration: environment variables](reference--configuration#environment-variables)
- "What does a `.jsonl` transcript line look like?" → [Data models: JSONL transcripts](reference--data-models#jsonl-transcript-entries)
- "Why is `react` exactly 19.2.8?" → [Dependencies: root npm workspace](reference--dependencies#root-npm-workspace)
- "Who reviews changes to `web/server`?" → [Maintainers](maintainers)
