# Cleanup opportunities

**Active contributors:** Zachary BENSALEM, Mario Zechner

These are bounded maintenance candidates found in the current tree. They are
not urgent defects, and each needs a focused change with the owning tests.

## `setDefaultCwd` has no active production caller

`PrimeConfig.setDefaultCwd` in `web/server/src/prime-config.ts` still
describes the old “Open project folder” flow. The current
`POST /api/workspace/root` route in `web/app/src/routes/api/workspace/root.ts`
is a deliberate 405 stub, and a production search finds no caller of
`setDefaultCwd`. The method is still used by the singleton compatibility guard
and tests, so removal needs a small interface and test refactor rather than a
blind delete.

**Effort:** M. **Risk:** Low, because the method is not part of the browser
API, but the HMR/singleton guard should be covered before changing it.

## `useResourceInstallRefresh` is a documented no-op

`web/app/src/lib/pi/use-resource-install-refresh.ts` keeps an exported hook
interface while doing no work. `web/app/src/lib/pi/use-chat-workspace-data.ts`
is its only production caller. The hook can be removed or replaced with an
explicit local comment after confirming that resource refresh behavior is not
expected from this path.

**Effort:** S. **Risk:** Low.

## Kernel readiness comments do not match the call sites

The `ensureKernelReady` comment in `web/server/src/prime-bridge.ts` says boot
callers await it and failures produce a `/api/chat` 503. Current callers
start it in the background, and first tool use handles readiness. Updating
the comment would remove misleading error-contract information without
changing behavior.

**Effort:** S. **Risk:** None, documentation-only.

## Changelog workflow watches an empty package source path

`.github/workflows/changelog-fragment.yml` checks a package-source path, but
the published package currently contains `bin/` and generated `dist/` rather
than a `src/` directory. The workflow therefore cannot require a fragment
for launcher changes. Decide whether
fragments should cover `packages/fleet-web/bin/`, Fleet-owned `web/` changes,
or neither, then update or remove the check.

**Effort:** S. **Risk:** Low, but it changes release-process policy.

## React Doctor waiver inventory needs periodic review

`web/doctor.config.jsonc` contains scoped waivers for registry components,
reserved UI files, package exports, and known effect patterns. The waivers are
reasonable when their stated contracts still hold, but the package
`deslop/unused-dependency` waiver and reserved-file groups should be revisited
when the workspace export graph or UI routing changes.

**Effort:** M. **Risk:** Low, with `pnpm run check` and the React Doctor guide
as the validation path.

## No broad TODO backlog found

The current tracked TypeScript, TSX, JavaScript, MJS, and Markdown source
contains no remaining `TODO`, `FIXME`, or `HACK` markers in the scanned
Fleet-owned paths. Future cleanup work should therefore be tied to a concrete
contract or waiver rather than a generic TODO list.

Use the [testing guide](how-to-contribute--testing) to validate changes to
these maintenance candidates.
