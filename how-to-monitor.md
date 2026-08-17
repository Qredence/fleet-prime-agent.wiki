# How to monitor

Local-first; no dashboards. Commands: `prime-agent status`, `doctor [--fix]`, `ps`, `agents`, `attach`, `shutdown`. Logs under `~/.prime/agent/logs/`. Web health endpoint (`GET /api/health`, `web/app/src/routes/api/health.ts`) reports kernel readiness (`useKernelHealth`). Telemetry (`packages/coding-agent/src/core/telemetry.ts`) is opt-in; events batched to `telemetry.json`. Nightly stress test (`.github/workflows/nightly-process-stress.yml`). No distributed tracing.

Related: [Daemon](packages--coding-agent--daemon), [Web API](api--web-api)
