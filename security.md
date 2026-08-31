# Security

**Active contributors:** Zachary BENSALEM

Fleet is a local tool with a local threat model. It has no accounts, no multi-user access, and no TLS — by design, not by omission. This page walks the trust boundaries as built, what protects each hop, and what is deliberately out of scope.

## Trust boundaries

```mermaid
graph LR
    B["Browser tab<br/>(localhost)"] -- "HTTP: NDJSON POST + SSE" --> S["Local web server<br/>web/server handlers"]
    S -- "daemon socket<br/>$TMPDIR/prime-agent-&lt;UID&gt;/daemon.sock" --> D["Prime Agent daemon<br/>(pinned engine 0.8.1)"]
    D -- "spawned workers" --> W["Agent sessions<br/>+ managed IPython kernel"]
    W -- "runs as your user" --> F["Local filesystem,<br/>shell, network"]
```

The boundary between the browser and the server is the loopback interface plus the validations below. Everything from the server outward is the agent acting with **your** user permissions. `SECURITY.md` states the scope plainly: worker and kernel processes improve lifecycle isolation and recovery; **they are not a security sandbox**. Model-generated Python and project commands run as you, so review changes and use trusted repositories, instructions, skills, and extensions only. Vulnerabilities go through GitHub private vulnerability reporting (see `SECURITY.md` for the process).

## Loopback binding

The launcher (`scripts/prime-agent-web-launcher.mjs`) enforces local-only access twice:

- **Bind time:** the default host is `127.0.0.1`, and `--host` accepts only `127.0.0.1`, `localhost`, or `::1`; any other value aborts startup before a socket is opened.
- **Request time:** every request is checked against the `Host` header (and the `Origin` header when present) against the same loopback set; anything else gets `403 Loopback requests only`.

There is no auth, no TLS, and no multi-user support on this surface. On a single-user machine the loopback is the access control; anyone who can reach the port is already running code as your user. The [deployment model](deployment) is one process on one machine — there is no hosted variant where these controls would need to become stronger.

## Workspace path containment

File reads through the web API are contained to the workspace root:

- `web/server/src/workspace-paths.ts` canonicalizes the root with `realpathSync` first (so macOS `/var` → `/private/var` style symlink roots behave), resolves the requested path relative to it, rejects absolute escapes and `..` traversal, then **realpaths the resolved candidate and re-checks containment** so a symlink pointing outside the root is refused (`resolveContainedWorkspacePath` returns `undefined` → 403). This mirrors the engine's own `canonicalizePath` algorithm, kept local because it is not on the package's public surface.
- `web/server/src/workspace-file.ts` caps file reads at `WORKSPACE_FILE_MAX_BYTES` = 1 MiB (larger files return a `too-large` status instead of content) and sniffs the first 8 KiB for NUL bytes, returning binary files as `unsupported` with empty content rather than dumping bytes into the UI.
- The launcher's static file serving has the same escape check on the client directory (`resolveStaticPath` rejects any path resolving outside `clientRoot`).
- The workspace root itself is fixed at startup: `POST /api/workspace/root` is a deliberate 405 stub ("The workspace root is fixed when Fleet starts"), so there is no API that re-points file access at an arbitrary directory.

## Artifact sandboxing

OpenUI HTML artifacts (model-generated UI documents) get **dual validation** and an **opaque-origin sandbox**:

- **Server side**, `web/server/src/handlers/chat-openui-artifact.ts` runs every submitted artifact through `validateAndNormalizeOpenUIHtmlArtifact` in `web/protocol/src/openui-artifact.ts` before persisting it. **Client side**, `web/design/src/components/openui/html-artifact.tsx` re-runs the same function before rendering, so a document that was tampered with or stored by an older version still cannot render unsanitized.
- The validator is a linear-time scanner (a previous regex version backtracked quadratically — fixed in commit 943710ad3) that rejects: forbidden elements (`link`, `iframe`, `object`, `embed`, `base`, `form`, `portal`, `frameset`), custom `<meta http-equiv=refresh>` or any CSP meta other than the canonical one, inline event-handler attributes, external `<script src>`, CSS `@import`/unsafe `url(...)`, unsafe resource URL schemes (`javascript:`, `data:text/html`, etc.), network APIs (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`, `window.open`, location assignment), and `download`/`target` attributes. Documents are capped at 1 MiB (413) and titles at 240 bytes.
- The validator **injects a canonical CSP** (`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; frame-src 'none'; …`) into the document head unless the exact canonical meta is already present, and refuses any other CSP.
- At render time the document is placed in `<iframe sandbox="allow-scripts" srcDoc=… referrerPolicy="no-referrer">`: scripts may run in an opaque origin with no same-origin access to the app, no network (`connect-src 'none'`), and no top-level navigation.

## Supply chain

The engine and the toolchain are pinned against substitution:

- **Engine tarballs.** `PRIME_AGENT_RUNTIME.json` pins `prime-agent` 0.8.1 with its SHA-256; the tarball URL (Qredence's R2 mirror) is cross-checked against `packages/fleet-prime/package.json`, `web/server/package.json`, the `pnpm-lock.yaml` specifier **and** its integrity entry by `scripts/check-prime-agent-runtime.mjs`. With `PRIME_RUNTIME_VERIFY_TARBALL=1` (set on the CircleCI release job) the script downloads the tarball and verifies both SHA-256 against the manifest and SHA-512 against the lockfile. `pnpm-workspace.yaml` sets `blockExoticSubdeps: false` for exactly this reason and documents that the upstream runtime's own R2 tarball pins are hash-verified here and by the release smoke test.
- **Dependency policy.** `minimumReleaseAge: 10080` (7 days, mirrored by the Dependabot cooldown) keeps freshly-published versions out until they have soaked; `trustPolicy: no-downgrade` rejects packages published without provenance where an earlier version had it, with four documented exclusions (`@pierre/theme@2.0.0`, `semver@5.7.2`/`6.3.1`, `undici-types@6.21.0`).
- **Security pins with reasons** (all in `pnpm-workspace.yaml`): `rimraf: 6.1.2`, `shell-quote: ^1.10.0`, `nanoid: ^3.3.18` (GHSA-2v37-7h3g-55p8 — nanoid < 3.3.18 can loop indefinitely, via postcss), `cytoscape: 3.34.0` (3.34.1 shipped without provenance — trust downgrade), `shiki: 4.4.2` (unify streamdown/pierre type surface), `rolldown: 1.2.4` (1.2.5 re-chunks the client graph +24% eager, tripping the bundle contract).
- **Known unfixable advisory.** GHSA-jmr9-qjv8-65gv (high): `extract-zip <= 2.0.1` unvalidated symlink path traversal. It is reachable through the pinned runtime's dependency tree (`packages/fleet-prime > prime-agent > extract-zip` and `web/server > prime-agent > extract-zip`). There is no patched release to override to (the latest extract-zip is 2.0.1, from 2020), so it **cannot be fixed from Fleet** — the dependency belongs to upstream. Blast radius: the vulnerability is only exploitable where extract-zip actually unzips an attacker-influenced archive inside the agent's work; the code runs with your user permissions either way, which is the same trust the agent has everywhere else. `docs/guides/upstream-runtime.md` mandates rechecking the advisory on every runtime bump and reporting upstream before adopting a release that still resolves 2.0.1.

## Secrets handling

- **No tokens in the repo.** The pipeline stores exactly one credential: a fine-grained `GITHUB_TOKEN` in the CircleCI `github-release` context (Contents read/write on this repository only, used to create the GitHub release). npm publishing uses OIDC trusted publishing — `NPM_ID_TOKEN` is minted per job from the CircleCI OIDC endpoint with audience `npm:registry.npmjs.org`; no `NPM_TOKEN` exists anywhere. See [release pipeline](deployment--release-pipeline).
- **Provider keys stay in the environment.** The server maps each built-in provider to its canonical env var (`web/server/src/prime-provider-env-map.ts`, e.g. `openai → OPENAI_API_KEY`, `deepseek → DEEPSEEK_API_KEY`) and uses it only to label the Settings field where you paste a key; keys are handled by the engine's own `AuthStorage`, not by Fleet code paths.
- **Transcript-derived labels are scrubbed.** `redactSessionLabelSecrets` in `web/protocol/src/session-label.ts` strips credential-shaped values (`sk-…`, `github_pat_`/`ghp_…`, Slack `xox…`, Google `AIza…`) and `name: value` pairs keyed by api key/token/password/secret patterns **before** a label derived from a transcript reaches browser chrome.
- **npm package hardening.** `docs/guides/releasing.md` recommends (post-bootstrap) requiring 2FA and disallowing tokens on the npm package so only the trusted publisher can publish.

## Intentionally not present

- **Authentication and multi-user support** — the tool serves one user on one machine over loopback; adding auth would add secrets to manage without closing a real boundary.
- **TLS on the local loopback** — a self-signed cert for `localhost` buys nothing against a local attacker who is already your user, and breaks the zero-config launcher.
- **Sandboxed execution of agent actions** — per `SECURITY.md`, worker/kernel isolation is for lifecycle and recovery, not containment. The product trusts the user; the user is expected to review what the agent does.
