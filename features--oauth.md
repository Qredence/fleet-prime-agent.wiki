# OAuth

Active contributors: Mario Zechner, kt, Zachary BENSALEM

Fleet Prime Agent supports interactive OAuth login for a fixed set of model
providers plus every MCP integration, in both the TUI and the web Settings
UI. All flows converge on one credential store: `AuthStorage`, persisted to
`~/.prime/agent/auth.json` (`packages/coding-agent/src/core/auth-storage.ts`,
path from `getAuthPath()` in `packages/coding-agent/src/config.ts`).

## Which providers support OAuth

The registry in `packages/ai/src/utils/oauth/index.ts` seeds three built-in
providers; MCP providers register dynamically under `mcp:<server>` ids
(see [MCP](features--mcp)):

| Provider id | Name shown | Grant | Callback |
| --- | --- | --- | --- |
| `anthropic` | Anthropic (Claude Pro/Max) | Authorization code + PKCE | Loopback `http://localhost:53692/callback` (port overridable via env, host via `PI_OAUTH_CALLBACK_HOST`) |
| `openai-codex` | ChatGPT Plus/Pro (Codex Subscription) | Authorization code + PKCE | Loopback `http://localhost:1455/auth/callback` |
| `github-copilot` | GitHub Copilot | Device code flow | None — poll against `https://github.com/login/oauth/access_token`; optional GitHub Enterprise domain prompt |

Everything else in the provider catalog is API-key only. The web Settings UI
derives per-row flags from this same registry: `resolveProviderAuthFields`
in `web/server/src/handlers/chat-providers.ts` sets
`supportsOAuth: true` and either `authType: "oauth"` (OAuth-only rows) or
`"apiKey"` for dual-mode providers.

## The TUI flow

`/login` opens an overlay selector with Providers and MCP Connections tabs
(`OAuthSelectorComponent`,
`packages/coding-agent/src/modes/interactive/components/oauth-selector.ts`;
options built by `getLoginProviderOptions` in
`packages/coding-agent/src/modes/interactive/auth-flows.ts`). Choosing a row
calls `AuthStorage.login(providerId, callbacks)`.

Callback-server providers open a local listener and a login dialog that shows
the authorization URL plus a paste box racing the browser redirect — if the
browser runs on another machine you paste the final redirect URL instead.
GitHub Copilot prompts for an optional enterprise domain, then shows the
verification URL and user code while polling with `authorization_pending` /
`slow_down` handling. On success credentials land in `auth.json` and
`ModelRegistry.refresh()` re-reads everything.

`/mcp login <name>` uses the same dialog machinery for MCP servers;
`runMcpLogin` resolves the already-registered `mcp:<server>` provider first.

## The Fleet web flow

Browser route: `web/app/src/routes/api/chat/providers/oauth.ts` maps
`POST /api/chat/providers/oauth` to `handleChatProvidersOAuthPost`
(`web/server/src/handlers/chat-providers-oauth.ts`). The handler is a small
state machine over in-memory sessions keyed by a random `loginId`, each with
a 16-minute TTL and an `AbortController`.

1. **Start** — `{providerId}` validates the id against `getOAuthProvider()`,
   creates a session, and invokes `config.authStorage.login(providerId,
   callbacks)` from the process-wide Prime config singleton
   (`web/server/src/prime-config.ts`). Engine callbacks update the session:
   `onAuth` records `authUrl` (and extracts the device-flow code from
   instructions), `onPrompt` parks a question for the browser,
   `onManualCodeInput` offers a redirect-URL paste box, `signal` wires
   cancellation.
2. **Poll / continue / cancel** — the same POST endpoint multiplexes by body
   shape: `{loginId}` polls, `{loginId, promptAnswer}` resumes a parked
   prompt, `{loginId, cancel: true}` aborts and drops the session. Responses
   are `ChatProviderOAuthLoginResponse` snapshots with status
   `waiting | success | error`
   (`web/protocol/src/chat-protocol.ts`). On success the handler calls
   `config.reloadAuth()` so live bridge sessions pick up new credentials.
3. **UI** — `useOAuthLoginFlow`
   (`web/design/src/components/fleet-pi/pi/config-panel/sections/use-oauth-login-flow.ts`)
   starts logins, polls every 1.5 s, cancels stale generations on unmount,
   and toasts success. `ProviderOAuthSignIn` (sibling file) renders it:
   "Open sign-in page" button for `authUrl`, the mono-spaced user code for
   device flows, an input for prompts/pasted redirects, and cancel. Entry
   points: Settings > Providers (also opened by the `/login` slash command,
   which resolves locally to "open providers"), and `/logout` explains that
   sign-out is handled through Fleet Prime CLI commands rather than the web.

Because the server-side session holds the real OAuth state, multiple browser
tabs or a refresh mid-login cannot corrupt anything — unknown/expired
loginIds simply return an error snapshot.

## What actually happens on the wire

All grant logic is engine-side (`packages/ai/src/utils/oauth/`):

- **Anthropic** (`anthropic.ts`): PKCE S256 challenge, fixed client id,
  scopes including `user:inference` and `user:sessions:claude_code`, token
  exchange at `https://platform.claude.com/v1/oauth/token`. Note the TUI
  uses `state = verifier` here (unlike MCP's independent state).
- **OpenAI Codex** (`openai-codex.ts`): PKCE S256, scope `openid profile
  email offline_access`, extra authorize params
  (`codex_cli_simplified_flow`, `originator`), token exchange at
  `https://auth.openai.com/oauth/token`. The access token is a JWT; the
  ChatGPT account id is extracted from the
  `https://api.openai.com/auth` claim and required — login fails without it.
  Credentials store `accountId`.
- **GitHub Copilot** (`github-copilot.ts`): standard RFC 8628 device flow on
  github.com or a GHE domain, then a second exchange of the GitHub token for
  a short-lived Copilot token at
  `https://api.<domain>/copilot_internal/v2/token`. After login it best-effort
  enables all known Copilot models via their policy endpoints, and
  `modifyModels` rewrites Copilot model base URLs from the token's
  `proxy-ep=` field (or `https://copilot-api.<domain>` for enterprise).
- **MCP servers** (`packages/ai/src/mcp/oauth.ts`): full OAuth 2.1-style flow
  — RFC 9728 protected-resource metadata discovery (via unauthenticated probe
  honoring `WWW-Authenticate: resource_metadata`), RFC 8414/OIDC
  authorization-server metadata, Dynamic Client Registration when no client
  id is preconfigured, PKCE S256 with an independently random `state`, and an
  RFC 8707 `resource` indicator on both authorize and token requests. The
  callback server tries ports 53700-53709 so concurrent logins never wedge.

## Token storage

Credentials are `{type: "oauth", access, refresh, expires, ...extras}`
entries in `~/.prime/agent/auth.json`, keyed by provider id. The file is
created mode `0600` inside a `0700` directory and every read-modify-write
runs under a `proper-lockfile` lock (`FileAuthStorageBackend`), which is what
makes concurrent daemon/UI processes safe. MCP entries additionally carry
`tokenEndpoint`, `clientId`, and endpoint-binding fields; Copilot stores
`enterpriseUrl`; Codex stores `accountId`.

## Refresh behavior

Refresh is lazy, on read. `AuthStorage.getApiKeyWithSourceToken` compares
`Date.now()` against `expires` and, if stale, calls
`refreshOAuthTokenWithLock`: it re-reads `auth.json` under the async lock
(another process may have refreshed already), delegates to the provider's
`refreshToken`, merges the result into the file atomically, and returns the
new access token. If the locked refresh throws, the code reloads once more
to accept a peer's successful refresh before giving up; failure keeps the old
credential so a later `/login` can retry.

Expiry bookkeeping differs slightly: Anthropic and MCP subtract a 5-minute
buffer from `expires_in`; Copilot derives `expires` from the server's
`expires_at` minus 5 minutes; Codex stores the raw value.

Credential resolution order around the stored token: runtime `--api-key`
override first; for Prime Inference also env var and Prime CLI config ahead
of `auth.json`; for other providers stored OAuth beats environment variables.
Non-OAuth credential paths (API keys, models.json custom providers) are
covered in [Providers and models](features--providers-and-models).

Failure surfaces as ordinary auth errors; the engine appends "Run /login to
update credentials." guidance (`packages/coding-agent/src/core/auth-guidance.ts`)
when a message looks like a 401/403 or expired-token error.

Related pages: [MCP](features--mcp) for `mcp:<server>` providers and their
endpoint-bound tokens, [security](security) for file permissions and
the trust model, [configuration](reference--configuration) for where
`agentDir` comes from, and [slash commands](features--slash-commands) for the
`/login`, `/logout`, and `/mcp` entry points.
