# Installer

`install.sh` and `fleet-prime.sh` are the entire user-facing install surface. The installer turns an empty directory (or an existing checkout) into a built, globally linked Fleet Prime installation. Both files are checked by `npm run check:installer` (`scripts/check-source-installer.mjs --static`) on every CI run.

## `install.sh`, step by step

Entry: `./fleet-prime.sh install` or `sh install.sh`. The script is POSIX `sh` with `set -eu`; any failure aborts with a non-zero exit and no partial state beyond whatever step failed.

1. **Argument gate.** `-h`/`--help` print usage; any positional argument dies with `unknown argument`. The installer takes none.
2. **Tool checks.** Requires `git`, `node`, `npm` on PATH, then verifies Node >= 22.8.0 by parsing `process.versions.node` in a child `node -e`.
3. **Checkout resolution** (`prepare_checkout`). Two acceptable states for the current directory:
   - An existing checkout whose `remote.origin.url` matches the target repository — normalized by stripping trailing `/` and `.git` — either the configured URL or any of the four hardcoded `Qredence/fleet-prime-agent` https/ssh spellings. It prints `Using existing Qredence/fleet-prime-agent checkout:` and reuses it.
   - A completely empty directory (checked via glob expansion of `./*` and `./.??*`). Anything else dies with `the current directory is not an empty Qredence/fleet-prime-agent checkout; refusing to overwrite it`.
   - Empty directories get `git clone --branch <ref> --single-branch` of `PRIME_AGENT_REPOSITORY_URL` (default `https://github.com/Qredence/fleet-prime-agent.git`) at `PRIME_AGENT_REPOSITORY_REF` (default `main`).
4. **pnpm selection** (`select_pnpm`). If a system pnpm exists with major version 11, use it (`system` mode). Otherwise fall back to `ephemeral` mode: every pnpm invocation runs through `npm exec --yes --package="pnpm@$PRIME_AGENT_PNPM_VERSION"` (default `11.15.1`).
5. **Build** (`build_checkout`), in order:
   - `npm ci --no-audit --no-fund` at the repo root.
   - `run_pnpm install --dir web --frozen-lockfile` for the web workspace.
   - `npm run build` (engine bundles).
   - `pnpm --dir web --filter @prime-agent/web build`, then `node scripts/build-web-release.mjs` — this produces `packages/coding-agent/dist/web/launcher.mjs`, which is what makes the installed launcher prefer the packaged runtime.
6. **Global link** (`link_cli`). Runs `npm link --force .` from the checkout root, then `hash -r`. The root `package.json` declares two bins: `prime-agent` -> `packages/coding-agent/dist/bundle/cli.js` and `fleet-prime` -> `fleet-prime.sh`. If `prime-agent` resolves afterward, it prints the checkout path and command location. If not, it looks up `npm prefix -g` and tells the user to add `<prefix>/bin` to PATH — the link exists but is not reachable.
7. **No uninstall story.** There is no uninstall/cleanup command in either script. Removal is manual: delete the checkout directory and the global links (`npm unlink -g` or remove `$(npm prefix -g)/bin/{fleet-prime,prime-agent}` plus their `lib/node_modules` targets). Re-running the installer over an existing matching checkout is safe and rebuilds in place without pulling, resetting, or cloning.

Environment overrides exist for pinned-source installs and testing only: `PRIME_AGENT_REPOSITORY_URL`, `PRIME_AGENT_REPOSITORY_REF`, `PRIME_AGENT_PNPM_VERSION`.

## `fleet-prime.sh`: launcher behavior

The launcher has two modes separated by the first argument:

### Symlink resolution first

Because npm links install the script as a symlink (`~/.npm-global/bin/fleet-prime` -> somewhere in the checkout), the launcher resolves its own real path before doing anything else:

```bash
SOURCE="${BASH_SOURCE[0]}"
while [ -h "$SOURCE" ]; do
	DIR="$(cd -P "$(dirname "$SOURCE")" >/dev/null 2>&1 && pwd)"
	SOURCE="$(readlink "$SOURCE")"
	[[ $SOURCE != /* ]] && SOURCE="$DIR/$SOURCE"
done
SCRIPT_DIR="$(cd -P "$(dirname "$SOURCE")" >/dev/null 2>&1 && pwd)"
```

This loop follows each hop and re-prefixes relative link targets, so `SCRIPT_DIR` ends up at the checkout root regardless of how the command was invoked. Everything below runs relative to `SCRIPT_DIR`.

### Mode 1: `fleet-prime install`

Shifts the argument off and `exec`s `$SCRIPT_DIR/install.sh "$@"`, forwarding any remaining flags.

### Mode 2: bare `fleet-prime` (web server)

Parses options:

| Option | Forms | Default |
| --- | --- | --- |
| Host | `--host <h>` and `--host=<h>` | `127.0.0.1` |
| Port | `--port <p>` and `--port=<p>` | `3000` |
| Help | `--help` | prints usage |

Anything else exits 1 with `Unknown option`.

Then it picks a runtime, preferring the packaged release build:

```bash
LAUNCHER="$SCRIPT_DIR/packages/coding-agent/dist/web/launcher.mjs"
if [[ -f "$LAUNCHER" ]]; then
	exec node "$LAUNCHER" --host "$HOST" --port "$PORT"
fi

cd "$SCRIPT_DIR/web/app"
exec ../node_modules/.bin/vite dev --host "$HOST" --port "$PORT"
```

So after a completed install you always get the production launcher; the Vite dev-server fallback only runs when the release build is missing (fresh clone without `install`, or a wiped `dist/`). Note that `--host 0.0.0.0` passes through the shell launcher, but the packaged runtime underneath (`scripts/prime-agent-web-launcher.mjs`) rejects non-loopback hosts with `Fleet Prime accepts loopback hosts only.` — see [troubleshooting](#troubleshooting).

## Troubleshooting

Failure modes visible directly in the code, with the exact messages:

- **`<tool> is required. Install it and run this installer again.`** — missing `git`, `node`, or `npm`.
- **`Node.js 22.8.0 or newer is required; found ...`** — old Node. Upgrade before retrying.
- **`the current directory is not an empty Qredence/fleet-prime-agent checkout; refusing to overwrite it`** — installer run from a populated directory that is not a matching clone. Move to an empty directory, or into your existing fleet-prime-agent checkout.
- **Installer clones the wrong place or wrong ref** — check `PRIME_AGENT_REPOSITORY_URL` / `PRIME_AGENT_REPOSITORY_REF` are not set to stale values in the environment.
- **`Fleet Prime was linked, but <prefix>/bin is not on PATH.`** — `npm link --force .` succeeded but the global bin dir is unreachable. Add `$(npm prefix -g)/bin` to PATH.
- **`Unknown option: ...` / `error: unknown argument: ...`** — flag passed to the wrong entry point; `fleet-prime --help` shows both modes.
- **`Fleet Prime accepts loopback hosts only.`** — packaged runtime got a non-loopback `--host`. Loopback (`127.0.0.1`, `localhost`, `::1`) is enforced by design; see [Deployment](deployment) posture.
- **`Invalid web port: ...`** — port must be numeric, 0-65535 (`--port 0` lets the OS pick, which is what the smoke checks use).
- **Launcher falls back to Vite dev server unexpectedly** — `packages/coding-agent/dist/web/launcher.mjs` is missing; the build step of `install.sh` did not complete. Re-run `./fleet-prime.sh install`.
- **Wrong package manager in the wrong place** — running `pnpm install` at the repo root or `npm install` inside `web/` corrupts workspace linking. Recovery is documented in `AGENTS.md`: delete the stray root `pnpm-workspace.yaml` and `pnpm-lock.yaml`, then re-run `npm install`.

## Verification hooks

- `npm run check:installer` — static assertions on `install.sh`: required markers (`git clone`, `npm ci`, `--frozen-lockfile`, `npm run build`, `scripts/build-web-release.mjs`, `npm link --force .`) must be present; release-only strings (`__PRIME_AGENT_DOWNLOAD_BASE_URL__`, `R2_PUBLIC_BASE_URL`, `install-beta.sh`, ...) must be absent. This keeps the source installer free of channel/download logic.
- `npm run test:source-installer` — full smoke test (`check-source-installer.mjs --smoke`): installs from a temporary git mirror into an empty dir, asserts the reuse path on a second run, verifies both global bins exist, boots the web runtime and probes `/`, `/api/health`, `/api/workspace/tree`, a client asset, and the refusal path on a non-empty directory.
- The release pipeline smoke-tests the *packed* variant of the same flow via `scripts/check-web-release.mjs` (see [Release pipeline](deployment--release-pipeline)).

## Related pages

- [Getting started](overview--getting-started) — quickstart from the user's point of view.
- [Release pipeline](deployment--release-pipeline) — where the rendered download-installers (`install.sh`, `install-beta.sh`) come from.
- [Design decisions](background--design-decisions) — why the engine is vendored rather than forked.
