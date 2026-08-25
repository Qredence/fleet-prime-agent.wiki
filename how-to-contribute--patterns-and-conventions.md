# Patterns and conventions

Cross-cutting rules from `AGENTS.md` and patterns observed in the code. The full text of `AGENTS.md` is authoritative; this page highlights what matters most in practice.

## Hard boundaries

- **Never edit `packages/` or `prime-agent-runtime/`.** They are verbatim upstream copies; `npm run check:upstream` fails on any drift. Change `web/`, `scripts/`, root files, or contribute upstream.
- **No engine imports in browser code.** `web/app/src` and `web/design/src` talk HTTP only. Only `web/server` may import `@earendil-works/*`.
- **Package managers are location-bound**: npm at the repo root, pnpm with `--dir web` for the web workspace.
- **All keybindings configurable**: never hardcode key checks; add defaults to `DEFAULT_EDITOR_KEYBINDINGS` / `DEFAULT_APP_KEYBINDINGS`.

## TypeScript

- No `any` unless truly unavoidable.
- No inline/dynamic imports (`await import(...)`, `import("pkg").Type`). Top-level imports only.
- Never fix type errors by deleting functionality when a dependency could be upgraded instead.
- Check `node_modules` type definitions instead of guessing external APIs.

## Comments and style

- Comments only where ambiguity is serious; otherwise code explains itself (Biome enforces formatting; see `biome.json`).
- Technical prose everywhere: no emojis in commits, issues, PRs, or code.

## Error handling

Web server handlers return typed protocol errors as JSON responses; `wrap-api-handler.ts` centralizes try/catch and status mapping. Engine-side, tools surface failures as tool-result errors (`output-error`) rather than exceptions so streams continue. Event-mapper stays total: unknown events map to generic frames rather than throwing.

## Testing conventions

- Engine tests live under `packages/coding-agent/test/` with the faux provider harness (`test/suite/harness.ts`); no real API keys ever.
- Issue regressions go in `packages/coding-agent/test/suite/regressions/` named `<issue-number>-<short-slug>.test.ts`.
- Web tests colocate with sources (`*.test.ts(x)`) using vitest + testing-library.

## Git discipline

The repo explicitly supports multiple agents working in one tree:

- Commit only files you changed; list them explicitly with `git add <paths>`.
- `git add -A`, `git add .`, `git reset --hard`, `git stash`, and `git clean -fd` are forbidden.
- Include `fixes #<n>` / `closes #<n>` when applicable.
- Feature branches until requirements are met; merges require user approval.

## Dependency policy

7-day minimum release age for all dependency updates (`.npmrc` `min-release-age=7`, matching dependabot cooldown). Urgent security patches override explicitly with `npm install --min-release-age=0 <pkg>`.

## Adapter-contract coupling

When an upstream sync touches exports the adapter consumes (`createAgentSession`, `AgentSessionEvent`, `ExtensionUIContext`, `IpythonKernelProvisioner`, `SessionManager`) or bumps daemon protocol constants, update `web/server` in the same PR and review `web/docs/architecture/fleet-adapter-contract-v1.md`.

## Key source files

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Full development rules |
| `biome.json` | Formatter/linter config |
| `.npmrc` | Dependency freshness enforcement |
| `web/docs/architecture/fleet-adapter-contract-v1.md` | Adapter contract spec |

## Related pages

- [How to contribute](how-to-contribute) — workflow overview
- [Development workflow](how-to-contribute--development-workflow) — branch/PR cycle
- [Tooling](how-to-contribute--tooling) — check pipeline details
