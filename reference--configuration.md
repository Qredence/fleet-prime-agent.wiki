# Configuration (`packages/coding-agent/src/config.ts`)

Config directory (`~/.prime/agent/`) holds `auth.json` (mode `0600`), session transcripts (`sessions/`), logs (`logs/`), kernel venv (`kernel-venv/`). `APP_NAME` and `CONFIG_DIR_NAME` define paths. `DAEMON_CLIENT_ENV_KEYS` (`packages/coding-agent/src/modes/daemon/daemon-protocol.ts`) controls env forwarding. `PRIME_AGENT_KERNEL_PYTHON` selects Python environment for `prime-agent-runtime`.

Related: [Data models](reference--data-models), [Dependencies](reference--dependencies)
