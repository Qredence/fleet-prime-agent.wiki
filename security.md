# Security

Trust model: agent executes model-generated Python/shell with user permissions. Workers and kernels improve isolation but are not a security sandbox (`SECURITY.md`). Credentials (`packages/coding-agent/src/core/auth-storage.ts`) resolve via env vars, `auth.json` (mode `0600`), runtime overrides, or OAuth (`packages/ai/src/env-api-keys.ts`). `FileAuthStorageBackend` uses `proper-lockfile` for concurrent refresh. `auth.json` supports API-key and OAuth types; `setRuntimeApiKey` keeps CLI keys in memory only. Web server binds to `127.0.0.1`; no multi-user auth (`web/app/ARCHITECTURE.md`). `--no-env` strips ambient keys. `DAEMON_CLIENT_ENV_KEYS` (`packages/coding-agent/src/modes/daemon/daemon-protocol.ts`) limits forwarded env vars. Sandbox extension (`packages/coding-agent/examples/extensions/sandbox/index.ts`) adds OS-level sandboxing via `@anthropic-ai/sandbox-runtime`; disabled by default.

Related: [Web API](api--web-api), [Deployment](deployment)
