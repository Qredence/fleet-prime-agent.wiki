# Security

Active contributors: kt, Zachary BENSALEM, Sebastian Müller, Seth Karten

Fleet Prime is a single-user local tool. Its security model starts from that
premise: the web UI, adapter server, and agent runtime all run on the user's
machine under the user's own permissions, bound to loopback, with no
authentication layer. The protections that exist are containment of the
model-generated content surface and strict supply-chain pinning, not
multi-tenant isolation.

## Trust boundaries

### No auth by design

`web/app/src/lib/pi/chat-fetch.ts` states it directly:

```ts
// v1 (Fleet Prime web): no auth — local tool bound to 127.0.0.1.
function getChatAuthBearerToken(): string | null {
	return null;
}
```

There are no users, sessions tokens, or cookies. Any process that can reach
127.0.0.1 on the listening port has full access to the agent, including tool
execution. This is acceptable only because the server never leaves loopback
(see below). `web/app/ARCHITECTURE.md` lists this as an explicit gap:
"No multi-user auth (binds to `127.0.0.1`, no tokens)."

### Loopback enforcement

The production launcher `scripts/prime-agent-web-launcher.mjs` enforces
loopback at three levels:

| Check | Behavior |
| --- | --- |
| `--host` argument | `isLoopbackHostname` accepts only `127.0.0.1`, `localhost`, `::1`; anything else is a fatal startup error ("Fleet Prime accepts loopback hosts only") |
| `Host` header | Every request's Host header is parsed and must be a loopback hostname, or the request gets `403 Loopback requests only` (DNS-rebinding defense) |
| `Origin` header | When present, the Origin hostname must also be loopback, else 403 |

The dev server is bound the same way: `web/app/vite.config.ts` sets
`server.host: "127.0.0.1"` and restricts `server.fs.allow` to `web/app`, the
`web/` directory, and the repo-root `packages/` directory — so Vite will not
serve files outside the workspace tree.

### Code execution is not sandboxed

From `README.md` and `SECURITY.md`:

> Fleet Prime executes model-generated Python and project commands with your
> user permissions. Worker and kernel processes improve lifecycle isolation
> and recovery; they are not a security sandbox.

The IPython kernel and shell tool run as the user with full filesystem and
network access. The mitigations are procedural: review changes, use trusted
repositories/instructions/skills/extensions only. Do not point Fleet Prime
at untrusted content and let it run autonomously.

## OpenUI artifact sandbox

Model-generated HTML artifacts are the one place hostile markup could reach
the browser directly. `web/protocol/src/openui-artifact.ts`
(`validateAndNormalizeOpenUIHtmlArtifact`) validates and normalizes every
document before it is rendered in an allow-scripts, opaque-origin iframe.

### Injected CSP

Every accepted document gets a canonical CSP meta tag injected into `<head>`
(documents lacking html/head structure are wrapped in a full document shell):

```
default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline';
img-src data:; font-src 'none'; connect-src 'none'; frame-src 'none';
object-src 'none'; base-uri 'none'; form-action 'none'; media-src data:;
navigate-to 'none';
```

The scanner is hand-rolled linear-time HTML/CSS scanning, not regex over the
raw document (a previous quadratic-regex version was replaced after CodeQL
ReDoS findings; see `extractCssUrlValues`).

### Rejection rules

| Rule | Mechanism |
| --- | --- |
| Forbidden elements | `link`, `iframe`, `object`, `embed`, `base`, `form`, `portal`, `frameset` rejected outright |
| Meta tags | `<meta http-equiv=refresh>` rejected; any `<meta>` referencing `content-security-policy` that is not the exact canonical CSP tag rejected |
| Event handlers | Any `on*` attribute (`onclick`, `onerror`, …) rejected |
| External scripts | `<script src=…>` rejected (inline scripts are allowed by design, inside the sandboxed iframe) |
| CSS exfiltration | `@import` rejected; all `url(...)` values must pass the safe-URL check |
| Resource attributes | `src`, `href`, `action`, `formaction`, `poster`, `cite`, `background`, `xlink:href` values must pass the safe-URL check |
| Unsafe schemes | `javascript:`, `vbscript:`, `file:`, `blob:`, `filesystem:`, `about:`, `data:text/html`, `data:application/javascript` blocked |
| Data URLs | Only `data:image/{gif,jpeg,jpg,png,webp,svg+xml};` and `data:audio|video/` allowed, plus `#` fragment links |
| Network APIs | `fetch(`, `XMLHttpRequest(`, `WebSocket(`, `EventSource(`, `sendBeacon(`, `showModalDialog(`, `window.open(`, and navigation/location assignments rejected |
| Downloads/popups | `download` and `target` attributes rejected |
| Size cap | Document and normalized document each capped at 1 MiB (`MAX_OPENUI_HTML_ARTIFACT_BYTES = 1_048_576`); title capped at 240 bytes |

## Attachment limits

`web/protocol/src/fleet-contract.ts` caps uploads at
`MAX_ATTACHMENT_BYTES = 25 MiB` per file and
`MAX_TURN_ATTACHMENT_BYTES = 100 MiB` per turn. The zod schemas enforce the
per-file cap on both the upload metadata and the chat attachment union, and
`web/server/src/workspace-file.ts` refuses to preview files over 1 MiB
(returning a `too-large` status) or binary files (`unsupported` status).

## Path exposure policy

The browser never sees raw filesystem paths:

- **Opaque project IDs.** `web/server/src/project-registry.ts` issues
  `crypto.randomUUID()` project IDs; `web/protocol/src/fleet-contract.ts`
  documents `ProjectIdSchema` as "Opaque server-owned project identifier. The
  browser must never infer a path from it." Projects surface only a
  `pathLabel` produced by `safePathLabel`, which collapses the home directory
  to `~` and truncates deep paths to `…/<last-two-segments>`.
- **Directory tokens.** Directory browsing returns random
  `directoryToken`/`parentToken` values with a 10-minute TTL
  (`TOKEN_TTL_MS`) instead of paths; expired tokens are rejected. Browse
  results are capped at 200 entries and skip dotfiles.
- **Workspace containment.** `web/server/src/workspace-file.ts` resolves
  every requested path through `resolveContainedWorkspacePath` and returns
  403 "Path is outside the workspace root" for escapes; the protocol's
  `WorkspaceRelativePathSchema` rejects absolute paths, NUL bytes, and `..`
  segments at the schema layer. The launcher's static file server
  (`scripts/prime-agent-web-launcher.mjs`) similarly refuses resolved paths
  outside `dist/web/client/`.
- **Atomic writes.** The project registry and models.json are written via
  temp-file-then-rename, so a crash cannot leave a half-written registry.

## Secrets handling

Provider credentials live in `~/.prime/agent/auth.json` (`AuthStorage`).
`web/server/src/custom-provider-store.ts` records only the **env-var name**
of a key in `models.json` (`apiKey` holds names like
`OPENAI_CHAT_COMPLETIONS_API_KEY` or `CUSTOM_<PROVIDER>_API_KEY`); the
comment is explicit: "Stored as the env-var reference name; the secret itself
lives in auth.json." Custom-provider discovery
(`isDiscoverableEntry`) only probes `http:`/`https:` base URLs, so key
material is never sent to non-HTTP endpoints. `web/server/src/prime-config.ts`
notes that config singletons are pinned on `globalThis` partly so Vite HMR
restarts do not re-read sensitive files mid-request.

## Reasoning privacy

Adapter contract v1 (`web/docs/architecture/fleet-adapter-contract-v1.md`)
makes raw model reasoning a privacy surface: raw `thinking_delta` is never
forwarded to the browser, stored in transcript parts, promoted to assistant
text, copied, or exported. The server advertises the `reasoning-summary-v1`
capability and emits only a controlled summary vocabulary (Preparing run,
Reviewing workspace context, Planning next step, …) that is structurally
unable to contain raw thought text. See
[OpenUI artifacts](features--openui-artifacts) and
[packages/web-server](packages--web-server--event-mapper).

## Supply chain

| Control | Mechanism |
| --- | --- |
| Runtime pin | `PRIME_AGENT_RUNTIME.json` records package, version, R2 tarball URL, and SHA-256; `scripts/check-prime-agent-runtime.mjs` fails `npm run check` on any drift between manifest, `packages/fleet-prime/package.json`, `web/server/package.json`, and both lockfiles |
| Tarball verification | With `PRIME_RUNTIME_VERIFY_TARBALL=1` (set in the release workflow), the checker downloads the tarball and verifies SHA-256 against the manifest and SHA-512 integrity against the lockfile |
| Release age floor | `.npmrc` sets `min-release-age=7` — npm (>= 11.10) never resolves a package version published less than 7 days ago; urgent security patches override with `npm install --min-release-age=0 <pkg>` |
| Dependabot | `.github/dependabot.yml` applies the same 7-day `cooldown` to npm (root and `/web`) and GitHub Actions updates; engine-managed dependencies (`@anthropic-ai/sdk`, `@google/genai`, `@mistralai/mistralai`, `chalk`, `esbuild`) are ignored at the root because they arrive via the runtime pin |
| Release integrity | The packed launcher ships with a `SHA256SUMS` file on each GitHub release; prior releases stay downloadable for rollback |
| Action pinning | Workflow actions are pinned to full-length commit SHAs |

## Vulnerability reporting

`SECURITY.md` asks for private disclosure through GitHub private
vulnerability reporting on the repository's Security tab — never a public
issue. Reports should include a minimal reproduction, affected version, and
impact; acknowledgment is promised within 5 business days. Only the latest
release line receives security fixes (the file's table lists `0.7.x` as
supported; treat "latest release line" as the operative rule).

## Related

- [Deployment](deployment) — state locations under `~/.prime/agent/`
- [Release pipeline](deployment--release-pipeline) — verified build and publish
- [OpenUI artifacts](features--openui-artifacts) — artifact rendering feature
- [Web API](api--web-api) — the HTTP surface these controls protect
