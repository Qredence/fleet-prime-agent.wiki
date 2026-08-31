# How to monitor

**Active contributors:** Mario Zechner, Zachary BENSALEM

Fleet is a local process, so monitoring is a mix of one HTTP endpoint, the health behaviors visible in the UI, and two CI dashboards. There is no metrics stack, no APM, no alerting — the signals below are what the code actually exposes.

## The health endpoint

`GET /api/health` (handler: `web/server/src/handlers/health.ts`, mounted by `web/app/src/routes/api/health.ts`) returns:

```json
{
  "ok": true,
  "kernel": { "ok": false, "reason": "not-started" },
  "uptimeMs": 123456.789
}
```

- `ok` is always `true` while the server is up — the endpoint answers, therefore the process lives. It is deliberately informational and never blocks on anything (the Playwright smoke notes it "doesn't hold back /api/health").
- `kernel` is the managed IPython kernel readiness for the request's workspace, one of: `{ ok: false, reason: "not-started" }` before any session creation, `{ ok: false, reason: "pending" }` while `IpythonKernelProvisioner.ensure()` runs, `{ ok: true }` when warm, or `{ ok: false, reason: <error message> }` after a failure (e.g. the 30-second bootstrap timeout). The kernel is prewarmed fire-and-forget at session creation; failures surface on first tool use, not as a health failure.
- `uptimeMs` lets you detect restarts (a shrinking uptime means the server rebooted — sessions survive on disk in `~/.prime/agent/sessions`, pending dialogs do not).

The UI polls it every 15 seconds via `useKernelHealth` (`web/app/src/lib/pi/use-kernel-health.ts`) and reflects failures as a kernel status with the `reason` string.

## Daemon health

The web server attaches to the per-user daemon socket `$TMPDIR/prime-agent-<UID>/daemon.sock` whenever that daemon answers the protocol probe; the daemon embeds the install path it was started from. The failure mode to watch for (documented with recovery steps in `docs/guides/web-interface.md`): after a workspace reinstall or layout change (such as the pnpm unification), a stale daemon keeps accepting connections but cannot spawn session workers, and every chat send fails after 30 s with `Timed out after 30000ms waiting for the Prime Agent daemon response to "create"`. Diagnosis: check attached clients with `lsof` on the socket, stop the orphaned daemon, and let the next request spawn a fresh one from the pinned runtime. Sessions persist; nothing is lost.

## CI dashboards

Two systems, same shape — watch both for a full picture.

**GitHub Actions:**

| Workflow | Cadence | What it tells you |
| --- | --- | --- |
| `ci.yml` — Build and check / Test (web) | every push/PR to `main` | full build + `pnpm run check` + vitest suites; the `build-check-test` job is the single green/red gate |
| `nightly-sanity.yml` | daily at 09:00 UTC (plus manual `workflow_dispatch`) | build + check + full web test on a fresh machine — catches dependency drift that a warm cache hides |
| `changelog-fragment.yml` | PRs (non-bot) | enforces the changelog-fragment contract |

**CircleCI** (`.circleci/config.yml`):

| Workflow | Cadence | What it tells you |
| --- | --- | --- |
| `ci` — `build-check`, `test-web`, `ci-success` | pushes/PRs (tags ignored, scheduled triggers excluded) | same validation as GH Actions, with JUnit test results and artifacts stored per job |
| `release` | `v*` tags only | the [release pipeline](deployment--release-pipeline) — this is the job whose green check means "published to npm" |

For release confidence specifically, read the CircleCI `release` job log: the "Run checks with runtime tarball verification" step proves the engine tarball hash-verified, and the "Smoke test packed artifact" step proves the exact packed tarball boots and serves.

## Local smoke checks

- `pnpm run check` — the full local gate (runtime manifest cross-check, biome, installer checks, rendering contracts, typechecks; does not run tests).
- `node scripts/check-web-release.mjs` — the release smoke without cutting a release: packs (or takes `--package path/to/tgz`), installs into a temp prefix, boots the launcher from an empty workspace, and verifies `GET /`, `/api/health` (`ok: true`), `/api/workspace/tree` root reporting, one client JS asset, clean `SIGTERM` shutdown, and no missing-module errors. If a packaged build is suspect, this is the reproduction.
- `pnpm run test:web` — vitest suites for `web/app` and `web/server` (run from the package root); the web-server tests use deterministic doubles, never real providers.
- Playwright smoke specs live in `web/app/playwright/`.

## Replay overflow as an observability point

Every session's events flow through a 500-frame ring buffer (`web/server/src/ring-buffer.ts`). SSE clients reconnect with `Last-Event-ID`; if the cursor is older than the oldest retained frame, the buffer returns `overflowed: true` and `web/server/src/handlers/chat-events.ts` emits a `state` frame with `name: "agent_settled"`, `message: "resync-required"`, and the client refetches the session instead of replaying. If you see `resync-required` in a session, the event rate exceeded replay capacity — it is the system's one built-in signal that event volume outran the buffer, and the recovery path proves the refetch-and-rehydrate machinery works.

## Waivers as diagnostic debt

`doctor.config.jsonc` is the ledger for accepted React Doctor / deslop findings: every waived diagnostic carries a comment stating why (dated decisions like Q6/Q7 from 2026-08-11, false-positive proofs, reserved-future-UI groups). When investigating UI code smells, read the waiver file first — a diagnostic you see firing in a local scan may already be adjudicated there. Conversely, a waiver whose justification has gone stale (for example the `package.json` `deslop/unused-dependency` waiver, explicitly scoped "until the doctor dependency graph can resolve its workspace package boundaries") is debt waiting to be retired; see [cleanup opportunities](cleanup-opportunities).
