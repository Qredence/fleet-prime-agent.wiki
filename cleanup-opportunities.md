# Cleanup opportunities

**Active contributors:** Zachary BENSALEM, Mario Zechner

Verified leftovers in the current tree, each checked against source before listing. Effort: S (single file / hours), M (a focused PR), L (a design pass).

## POST /api/workspace/root stub vs its documentation

- **What.** The route is a deliberate 405 stub — `POST () => Response.json({ message: "The workspace root is fixed when Fleet starts" }, { status: 405 })` in `web/app/src/routes/api/workspace/root.ts`. Nothing calls it. But `web/app/ARCHITECTURE.md` still lists `POST /api/workspace/root` as "Rebind default cwd" in its wire-surface table.
- **Where.** `web/app/src/routes/api/workspace/root.ts`; stale row in `web/app/ARCHITECTURE.md`.
- **Why cleanup-worthy.** The stub itself is intentional (it documents the fixed-root policy over HTTP); the doc row is drift and misleads anyone building against the API.
- **Effort.** S. **Risk.** None — documentation only.

## setDefaultCwd kept for an API that no longer exists

- **What.** `PrimeConfig.setDefaultCwd` (`web/server/src/prime-config.ts`) rebinds the process-wide workspace root; its docstring says it is "Used by 'Open project folder'". The API that called it is now the 405 stub above — a repo-wide search finds no production caller, only the interface declaration, the implementation, the pre-upgrade-singleton type guard in `getPrimeConfig()` (`typeof existing.setDefaultCwd !== "function"`), and tests.
- **Where.** `web/server/src/prime-config.ts`, mirrored in tests in `web/server/src/__tests__/prime-config.test.ts`.
- **Why cleanup-worthy.** Dead capability with a stale docstring; the "Open project folder" UI (`web/design/.../open-project-folder-dialog.tsx`) is itself a reserved/future component (see below).
- **Effort.** M — removal must also rework the HMR singleton-upgrade check that uses the method's presence as the "pre-upgrade" signal, plus its tests. **Risk.** Low in production (no callers), but the guard logic is subtle, so this is a refactor with a test update, not a delete.

## use-resource-install-refresh: the documented v1 no-op

- **What.** `web/app/src/lib/pi/use-resource-install-refresh.ts` is an explicitly documented no-op hook ("v1 no-op … we remove the polling loop but keep the hook interface so routes/index.tsx doesn't need to be re-written"), called from `web/app/src/lib/pi/use-chat-workspace-data.ts`.
- **Where.** Both files above.
- **Why cleanup-worthy.** The stated reason ("so routes/index.tsx doesn't need to be re-written") describes a caller structure that has since changed; only one call site exists, so the compatibility shim no longer buys anything.
- **Effort.** S. **Risk.** Low — remove the hook and inline-no-op at the single call site, or delete both the hook and its invocation after confirming no resource-install flow regresses.

## Kernel readiness docstring contradicts the code (the "503" that never happens)

- **What.** `PrimeBridge.ensureKernelReady` is documented as "Late-boot kernel readiness gate. Boot-time callers await this; failures cause `/api/chat` to 503." In reality both callers (`PrimeBridge.createSession` and the `chat-new` handler) fire-and-forget it with comments saying failures surface on first tool use, and no 503 is produced anywhere in `web/server/src`.
- **Where.** `web/server/src/prime-bridge.ts` (docstring); actual behavior in `createSession` and `web/server/src/handlers/chat-new.ts`.
- **Why cleanup-worthy.** Pure doc drift on a core readiness concept — the next person wiring kernel gating will be misled about the error contract.
- **Effort.** S. **Risk.** None.

## changelog-fragment.yml checks a directory that cannot change

- **What.** The workflow's fragment check watches `packages/fleet-prime/src/**` and requires `packages/fleet-prime/.changes/<slug>.md` when it changes — but `packages/fleet-prime` has no `src/` (it ships `bin/` and the built `dist/`), so the fleet-prime leg of the check can never trigger. The changelog policy itself moved to PRs and release notes (`AGENTS.md`: "Do not add a changelog or change fragment to a copied upstream directory").
- **Where.** `.github/workflows/changelog-fragment.yml` (`const packages = ["fleet-prime"]`, `srcPrefix`).
- **Why cleanup-worthy.** A CI job that can never fail is noise on every PR; either point it at the paths that actually matter (e.g. `web/` or `packages/fleet-prime/bin`) or retire it.
- **Effort.** S. **Risk.** Low — but decide deliberately whether the fragment contract should apply to Fleet-owned paths before deleting; someone may want it back with correct globs.

## Intentional — do not clean up

These look like leftovers but are deliberate; verify against their comments before touching:

- **`PI_TOOL_RENDERERS` is an intentionally empty table** (`web/design/src/components/product/fleet-pi/pi/tool-renderers.tsx`). Its header comment explains it exists "so the chat shell stays type-safe without forking default renderers" until a runtime inventory warrants per-tool overrides, and `web/app/ARCHITECTURE.md` documents the same. If it ever bothers you, the fix is documenting the extension point more loudly, not deleting it (two imports type-check against it).
- **Reserved/future UI files** — `open-project-folder-dialog.tsx`, `chat-stop-control.tsx`, `effort-picker.tsx`, `model-picker.tsx`, `context-menu.tsx` and friends are waived in `doctor.config.jsonc` as "Reserved/future UI files … package-addressable and not safe to delete merely because the current app route does not import them". Same for the `plan-state.ts` machine ("reserved client plan-mode state machine") and the `message-turns.tsx` compatibility adapter ("until a documented major-version migration").
- **`blockExoticSubdeps: false`** in `pnpm-workspace.yaml` is not an oversight: the comment explains the upstream runtime's signed R2 tarball pins are hash-verified by `PRIME_AGENT_RUNTIME.json` and the release smoke test.
- **`packages/fleet-prime/package.json` version `0.1.0`** is the release-time placeholder stamped from the tag on CircleCI — see [design decisions](background--design-decisions).

## Bot-authored chore debt

None visible in Fleet-owned paths. Recent `web/`, `packages/`, `scripts/`, `.circleci/`, and `install.sh` history is human-authored (Zachary BENSALEM, Mario Zechner, kt, Kevin Thomas); the 91 `github-actions[bot]` commits and the Dependabot bumps are inherited upstream history, and Dependabot now runs under the same 7-day cooldown as `minimumReleaseAge`. The one bot-adjacent watch item is the aging `doctor.config.jsonc` waiver for `package.json` `deslop/unused-dependency`, explicitly scoped "until the doctor dependency graph can resolve its workspace package boundaries" — a revisit-when, tracked as diagnostic debt in [how to monitor](how-to-monitor).
