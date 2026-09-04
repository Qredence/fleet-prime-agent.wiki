# How to monitor

**Active contributors:** Mario Zechner, Zachary BENSALEM

Fleet is a local process, so monitoring relies on one health endpoint, process
logs, stream recovery signals, and CI job results. The repository has no
metrics, tracing, or hosted alerting stack.

## Health endpoint

`GET /api/health`, mounted by
`web/app/src/routes/api/health.ts` and implemented in
`web/server/src/handlers/health.ts`, returns:

```json
{
  "ok": true,
  "kernel": { "ok": false, "reason": "not-started" },
  "uptimeMs": 123456
}
```

- `ok` is `true` when the HTTP process can answer.
- `kernel` reports readiness for the request workspace. It can be
  `not-started`, pending, ready, or an error state.
- `uptimeMs` exposes process restarts. Sessions survive in the Prime Agent
  session store, but pending dialogs and in-memory replay buffers do not.

`useKernelHealth` in `web/app/src/lib/pi/use-kernel-health.ts` polls this
endpoint every 15 seconds and exposes the kernel state to the UI.

## Daemon health

`web/server/src/daemon-runtime.ts` probes the per-user socket
`$TMPDIR/prime-agent-<UID>/daemon.sock` and checks the exact protocol identity
from the pinned runtime. An incompatible daemon on that socket is rejected.
An unreachable socket causes Fleet to spawn a detached daemon and poll until
the startup deadline.

For attachment failures, inspect the web process stderr and the socket owner
before stopping anything. A daemon from an incompatible installation can
answer the socket probe but fail to create workers; after it is stopped, the
next request can spawn the pinned runtime daemon.

## CI signals

CircleCI is defined in `.circleci/config.yml`:

| Job | Signal |
| --- | --- |
| `build-check` | Build, runtime pin, Biome, boundary, installer, rendering, typecheck, Changeset, and release-test results |
| `test-web` | Vitest results for `@prime-agent/web` and `@prime-agent/web-server` |
| `package-verify-linux` | Runtime archive, npm package allowlist, and packed-web smoke test |
| `package-verify-macos` | Exact packed artifact installation and launcher smoke test on macOS |
| `ci-success` | Aggregate validation status |
| `release-prepare` | Generated Changesets release pull request, when pending |
| `release-publish` | Guarded npm and GitHub publication, when the commit is a version commit |

The only checked-in GitHub Actions workflow is
`.github/workflows/changelog-fragment.yml`. Its package source filter is
currently a cleanup candidate because it targets a nonexistent package `src`
directory. See the [release pipeline](deployment--release-pipeline) for
publication details.

## Local checks

```bash
pnpm run check
pnpm run test:web
node scripts/check-web-release.mjs --package path/to/qredence-fleet-<version>.tgz
```

`pnpm run check` does not run Vitest. The packed-web smoke checks `/`,
`/api/health`, `/api/workspace/tree`, one client asset, clean shutdown, and
missing-module errors.

## Replay and resync

`web/server/src/ring-buffer.ts` retains 500 frames per channel by default.
When an SSE client resumes with a cursor older than the retained range,
`web/server/src/handlers/chat-events.ts` sends `resync-required`. The browser
then reloads the session snapshot and Fleet sidecars. This is expected
recovery behavior, not a daemon failure. Frequent resyncs indicate a stream
with more events than the in-memory buffer can retain.

## Logs and diagnostics

The packaged launcher prints its URL and writes request failures to stderr.
Set `PRIME_BRIDGE_DEBUG=1` for bridge/chat diagnostics. The browser can
inspect the SSE connection and its `connected`, `session_snapshot`, state,
and error frames. Do not include provider credentials or raw detailed model
reasoning in logs or bug reports.

For React diagnostics, read `web/doctor.config.jsonc` before treating a
finding as new. The [cleanup opportunities](cleanup-opportunities) page
lists current waiver and contract drift candidates.
