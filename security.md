# Security

Active contributors: Mario Zechner, kt, Zachary BENSALEM

## Trust model

The posture is stated plainly in `SECURITY.md`:

> Prime Agent executes model-generated Python and project commands with your
> user permissions. Worker and kernel processes improve lifecycle isolation
> and recovery; they are not a security sandbox. Review changes and use
> trusted repositories, instructions, skills, and extensions only.

In other words: the agent runs bash commands, IPython cells, edits, and
extension/skill code as you, on your machine, with your file and network
access. There is no privilege separation between "the model decided to run
this" and "you ran this". Only point the agent at repositories,
instructions, skills, and extensions you trust. Supported versions receive
security updates only on the latest release line (0.7.x at time of writing).

## What isolation does exist

Isolation mechanisms target lifecycle safety and crash recovery, not
containment:

- **Kernel worker process** — the IPython subsystem runs Python in a separate
  `ipykernel` process supervised by `KernelManager`
  (`packages/coding-agent/src/core/kernel/index.ts`). A hung cell cannot freeze
  the Node host; interrupts go over the ZMQ control channel. The connection
  file is loopback-only, HMAC-SHA256 signed, and written with mode 0600.
  Details: [coding-agent kernel](packages--coding-agent--kernel).
- **Session leases** — `packages/coding-agent/src/core/session-lease.ts`
  refuses to open a session already held by a live owner
  (`SessionAlreadyActiveError`) and reclaims stale leases from dead owners.
  Gated by `PRIME_AGENT_INTERNAL_SESSION_LEASES`.
- **Orphan journaling** — spawned process groups are recorded append-only in
  `packages/coding-agent/src/core/orphan-process-journal.ts`; a later start
  reaps leftovers using process-start identities so PID reuse cannot cause it
  to kill the wrong process.
- **Output guard** — despite the name,
  `packages/coding-agent/src/core/output-guard.ts` is stdout/stderr rerouting
  for terminal rendering, not a content filter or escape hatch control.

None of these restrict what the kernel or shell can touch.

## Telemetry phones home (opt-out available)

This is the one outbound data flow beyond model providers, documented
prominently because it is easy to miss:

- `packages/coding-agent/src/core/telemetry.ts` batches product-analytics
  events and POSTs them to `https://api.primeintellect.ai/api/v1/agent-analytics/events`
  (override with `PRIME_AGENT_TELEMETRY_ENDPOINT`). Events: `agent started`,
  `onboarding completed`, `agent command used`, `agent run completed`,
  `agent session ended`.
- Payloads are primitive-typed counters and categories only: app version, OS,
  architecture, install method, execution mode, durations, token/cost totals,
  provider/model/error categories, and a random installation id persisted in
  `~/.prime/agent/telemetry.json` (mode 0600). Prompts, code, tool outputs,
  and message content are never included.
- **Telemetry is on by default** (`SettingsManager.getTelemetryEnabled()`
  defaults to `true`; `createAgentSessionServices` installs it for every
  top-level session). It is disabled by any of:
  - setting `telemetry.enabled: false` (global, project, or runtime layer)
    in `settings.json`
  - environment variable `PRIME_AGENT_TELEMETRY=false` (or `0/no/off`)
  - `DO_NOT_TRACK=true` or `PI_OFFLINE=true`
  - `NODE_ENV=test`

If your threat model treats the analytics endpoint as exfiltration surface,
set one of the opt-outs before first launch.

## Network exposure

The web product is a localhost-only, single-user tool with **no
authentication**:

- The dev server binds to `127.0.0.1:3000`; there are no auth tokens.
  `web/app/ARCHITECTURE.md` lists this in its Gaps section: "No multi-user
  auth (binds to `127.0.0.1`, no tokens)."
- `web/app/src/lib/auth-stub.ts` stubs the entire auth layer ("v1: no auth —
  local tool on 127.0.0.1"): `useOptionalUser()` always returns `null` and
  chat bearer-token accessors return `null`.
- Anyone or anything that can reach the loopback port can drive the agent:
  create sessions, run turns, read workspace files through the API, and
  answer approval dialogs (`POST /api/chat/question`). Local processes run as
  your user anyway, but browser-based CSRF-style attacks against
  `http://127.0.0.1:3000` are a real consideration — do not expose the port
  beyond loopback (no `--host`, no port forwarding, no reverse proxy without
  adding auth in front).

## Where credentials live

| Location | Contents | Protection |
| --- | --- | --- |
| `~/.prime/agent/auth.json` | Provider API keys and OAuth tokens (`packages/coding-agent/src/core/auth-storage.ts`) | Directory created mode 0700, file chmod 0600, `proper-lockfile` write locking |
| Environment variables | Keys resolved at runtime (see below) | Never written to disk by the app |
| `~/.prime/agent/models.json` | Custom-provider definitions; `apiKey` field stores an env-var **reference name**, not the secret (`web/server/src/custom-provider-store.ts`) | Plain JSON, no secret material |
| `~/.prime/agent/settings.json` | Preferences including `telemetry.enabled` | Plain JSON |

Env-var mapping per built-in provider is mirrored for the Settings UI in
`web/server/src/prime-provider-env-map.ts` (for example
`OPENAI_API_KEY`, `PRIME_API_KEY`, `HF_TOKEN`). When a key is entered through
the Settings UI for a custom provider, the secret value goes to `auth.json`
through the engine while `models.json` keeps only the env-var name.
Credential resolution order (`stored`, `runtime`, `environment`, `prime_cli`,
`models_json_*`, `stale`) is reported by the engine's `AuthStatus`.

Secret hygiene rules for development live in `AGENTS.md`: tests must use the
faux provider rather than real keys or paid tokens, and project titles shown
in the UI pass through `redactSessionLabelSecrets`
(`web/server/src/handlers/projects.ts`) to avoid echoing key-shaped strings.

## Approval gates

Destructive or interactive actions surface as user-gated dialogs:

- The engine's `ExtensionUIContext` hooks (`confirm`, `select`, `input`) are
  bridged by `web/server/src/pending-dialogs.ts` into a registry of pending
  questions rendered as `tool-Question` cards in the UI. Each entry has a
  60-second timeout after which it auto-cancels and the agent-side await
  rejects — nothing silently approves itself.
- Answers come back only through `POST /api/chat/question`; aborts cancel all
  pending dialogs. On the terminal side the same dialogs render in the TUI.
- Note the boundary: this gates actions the tools explicitly route through
  dialogs. Bash commands and IPython cells execute according to the engine's
  own tool policies — the dialog layer is not a blanket command firewall.

## Workspace path containment

File reads served by the web adapter are contained:

- `web/server/src/workspace-paths.ts` (`resolveContainedWorkspacePath`)
  canonicalizes the root (handling macOS `/var` → `/private/var`), resolves
  the requested path against it, then `realpath`s both sides so a symlink
  cannot carry a read outside the bound root. Escapes (`..`, absolute paths,
  symlink-outs) return `undefined` and the handler errors.
- The bound root comes from `web/server/src/workspace-root.ts`:
  `PRIME_AGENT_WORKSPACE_ROOT` if set, otherwise the nearest `.git` ancestor
  of the start directory; rebinding requires `POST /api/workspace/root` with
  an existing directory.
- Two deliberate exceptions: `/api/workspace/browse` is unconstrained because
  it is the directory picker used to choose a new root, and the agent's own
  file/bash tools follow the engine's cwd semantics — containment applies to
  the web file-preview surface, not to the agent itself (consistent with the
  trust model above).

## Supply-chain defenses

- **7-day dependency cooldown**: `.npmrc` sets `min-release-age=7` so version
  resolution never picks packages published less than 7 days ago (requires
  npm >= 11.10). `.github/dependabot.yml` matches with a 7-day `cooldown`;
  security-advisory PRs are exempt by design. Urgent patch override:
  `npm install --min-release-age=0 <pkg>` (explicit, auditable).
- **Vendored engine pinning**: `packages/` and `prime-agent-runtime/` are
  verbatim copies of an upstream tag pinned in the root `UPSTREAM` manifest;
  `check:upstream` fails CI on any drift, and Dependabot is configured to
  never open dependency PRs against them.
- **CodeQL**: activated via default setup with the config in
  `.github/codeql/codeql-config.yml` using the `security-extended` query pack
  over Actions, JavaScript/TypeScript, and Python. Vendored engine paths are
  excluded (`paths-ignore`) because their findings belong upstream;
  Fleet-owned code stays covered (see commit `3f13bb13a`, "Fix CodeQL
  scanning for Fleet-owned code").
- **Workflow hardening**: all workflows in `.github/workflows/` declare
  top-level `permissions: contents: read`, pin `actions/checkout` by commit
  SHA (with version comment), and set `persist-credentials: false` on every
  checkout (`ci.yml`, `nightly-process-stress.yml`,
  `release-prime-agent.yml`).

## Reporting a vulnerability

Per `SECURITY.md`: report privately through GitHub private vulnerability
reporting on the repository's Security tab — never a public issue. Include a
minimal reproduction, affected version, and impact description. Expect an
acknowledgment within 5 business days and a status update on the fix
timeline.

## Hardening ideas

Grounded in the documented gaps and current behavior:

1. Token-protect the HTTP surface before ever binding off loopback — the
   `auth-stub.ts` seam exists precisely so real auth can slot in later
   (`web/app/ARCHITECTURE.md` gap).
2. Persist pending dialogs across server restart so an unanswered approval
   does not vanish mid-restart (documented gap).
3. Daemon-backed attach (`AgentConnection`) instead of fully in-process
   sessions would give crash isolation for long runs (documented gap).
4. Document or default telemetry off for fleet deployments where the
   analytics endpoint is unwanted; today opting out requires knowing about
   `PRIME_AGENT_TELEMETRY` / `DO_NOT_TRACK`.
5. Consider scrubbing credential-shaped strings from JSONL transcripts and
   `~/.prime/agent/logs/agent.jsonl`, which otherwise capture whatever the
   session touched.
6. For untrusted-code workloads, run the whole app inside a container/VM;
   nothing in-tree provides that boundary by design.

## Related pages

- [Deployment](deployment) — running instances
- [Web API](api--web-api) — endpoint reference, including `/api/health`
- [Coding-agent kernel](packages--coding-agent--kernel) — kernel lifecycle detail
- [Design decisions](background--design-decisions)
