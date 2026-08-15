# How to monitor

Prime Agent is a local-first tool, not a hosted service: there is no metrics or tracing infrastructure, no dashboards, and no alerting. Observability is limited to CLI status commands, local log files, a health endpoint on the web server, and opt-in analytics telemetry. This page covers what exists.

## Process and session status

The `prime-agent` CLI exposes status commands implemented in `packages/coding-agent/src/cli/`:

- `prime-agent status` — inspect background service state.
- `prime-agent doctor [--fix]` — inspect or repair background services (kernel runtime, daemon, workers).
- `prime-agent ps` — list running daemon and worker processes (`packages/coding-agent/src/cli/daemon-ps.ts`, with formatting in `packages/coding-agent/src/cli/daemon-ps-format.ts` and `packages/coding-agent/src/cli/daemon-list-format.ts`).
- `prime-agent agents` — browse running, idle, and saved sessions.
- `prime-agent shutdown [--force]` — stop every agent, worker, and background service.

The daemon tracks active sessions itself (`packages/coding-agent/src/modes/daemon/daemon-session-list.ts`, `active-session-state.ts`), so `status` and `ps` report what the daemon believes is running, not just process table entries.

## Logs and local state

All runtime state lives under the config directory (`APP_NAME` and `CONFIG_DIR_NAME` in `packages/coding-agent/src/config.ts`, defaulting to `~/.prime/agent/`):

- `~/.prime/agent/logs/` — log files for the CLI, daemon, and worker processes.
- `~/.prime/agent/sessions/` — JSONL session transcripts (see [Data models](reference--data-models)).
- `~/.prime/agent/kernel-venv/` — the bootstrapped Python virtualenv for the IPython kernel.
- `~/.prime/agent/auth.json` — stored provider credentials.

## Web health endpoint

The web chat exposes `GET /api/health` (`web/app/src/routes/api/health.ts`), a thin wrapper over `handleHealthGet` in `web/server/src/handlers/`. It reports liveness plus kernel readiness (whether `IpythonKernelProvisioner.ensure()` has resolved). The browser polls it via the `useKernelHealth` hook (`web/app/src/lib/pi/use-kernel-health.ts`), which drives the kernel status chip in the web UI.

## Telemetry

`packages/coding-agent/src/core/telemetry.ts` implements opt-in analytics: events such as "agent started", "onboarding completed", "agent command used", "agent run completed", and "agent session ended" are batched (default batch size 10) and flushed on an interval (default 10s) to a configurable endpoint (default `https://api.primeintellect.ai/api/v1/agent-analytics/events`), with state persisted to `telemetry.json` and a 1.5s request timeout. Telemetry is off unless enabled by the user.

## Nightly stress runs

`.github/workflows/nightly-process-stress.yml` runs a process-level stress test nightly (cron `0 9 * * *`, plus manual dispatch) to catch daemon/worker lifecycle regressions outside the normal PR CI path.

## What does not exist

No metrics collection, no distributed tracing, no structured log aggregation, and no alerting. If you need to know what an agent is doing, attach to its session (`prime-agent attach`) or read its JSONL transcript.

## Related pages

- [Daemon](packages--coding-agent--daemon) — the service whose state these commands inspect
- [Debugging](how-to-contribute--debugging) — troubleshooting runbook for common failures
- [Web API](api--web-api) — the health endpoint reference
