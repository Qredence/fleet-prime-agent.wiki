# MCP

Active contributors: kt, Zachary BENSALEM

Model Context Protocol support lets the agent reach external services
(Linear, Notion, or any server you declare) without turning each service into
a native tool. Consistent with Prime Agent's single-tool design, MCP calls run
inside the IPython kernel through the Python `mcp` runtime shipped in
`prime-agent-runtime/`; the Node host side — `packages/coding-agent/src/core/mcp/`
— owns configuration, credential gating, and interactive login. Upstream user
documentation lives at `packages/coding-agent/docs/mcp-integrations.md`.

## Where the code lives

| File | Role |
| --- | --- |
| `packages/coding-agent/src/core/mcp/mcp-manager.ts` | Host registry: resolves integrations, registers OAuth providers, computes enablement, serves kernel host-requests |
| `packages/coding-agent/src/core/mcp/mcp-command.ts` | `mcp add/list/get/remove` parsing and validation, settings + credential writes |
| `packages/coding-agent/src/core/mcp/acp-mcp-types.ts` | Server configs supplied by ACP clients |
| `packages/ai/src/mcp/catalog.ts` | `BUILTIN_MCP_CATALOG` (Linear, Notion) |
| `packages/ai/src/mcp/oauth.ts` | `createMcpOAuthProvider` — discovery, DCR, PKCE login, refresh (see [OAuth](features--oauth)) |

## Configuring servers

User servers live in the `mcpServers` map of **global** settings
(`~/.prime/agent/settings.json`; field defined in
`packages/coding-agent/src/core/settings-manager.ts`). Execution
intentionally ignores project-scope entries — `getGlobalMcpServers()` reads
only the global layer, so a repository cannot start local processes or shadow
a user server.

Manage from the shell (exits without starting an agent) or the TUI after
`/mcp`:

```
prime-agent mcp add remote --url https://mcp.example.com/mcp --bearer-token-env-var EXAMPLE_TOKEN
prime-agent mcp add local --cwd /absolute/path --env TOKEN=EXAMPLE_TOKEN -- node server.js --stdio
prime-agent mcp list | get remote | remove remote
```

Validation enforced by `parseMcpAddArgs`: names match
`^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$`; built-in catalog names (`linear`,
`notion`) are rejected; `--force` replaces an existing entry; URLs must be
http(s) without embedded credentials; bearer tokens and stdio env values are
**environment-variable references only**, never literals (`--env
CHILD=SOURCE`). Adding a server drops any stored `mcp:<name>` credential
first (verified removal via `removeVerified`) so a token can never replay
against a retargeted URL. Removing a server removes its credentials too.

The full `McpServerConfig` shape (hand-editable in settings):

- `type: "http"` — `url`, optional `headers`, `bearerTokenEnvVar` (skips
  OAuth), `oauth: true` (opts into the generic OAuth flow),
- `type: "stdio"` — `command`, `args`, `cwd`, `env` (tagged `{env: "NAME"}`
  references),
- both — `enabled: false` force-disables, `enabledTools` /
  `disabledTools` filter at discovery and dispatch (`enabledTools` first,
  `disabledTools` second), `startupTimeoutMs` / `callTimeoutMs` bound
  connect and call time.

A hand-edited entry under a built-in name does not reconfigure the built-in;
it disables the built-in skill instead.

## Transports

Exactly two transports exist in source: `stdio` (command + args executed
directly, no shell) and `http` (streamable HTTP endpoints). There is no
SSE-only MCP transport — the `"sse"` value you can find elsewhere in settings
(`transport: "auto" | "sse" | "websocket"`) is the LLM provider streaming
transport, unrelated to MCP. HTTP servers may be anonymous, use static
`headers`, a `bearerTokenEnvVar` token, or OAuth.

## Built-in catalog

`BUILTIN_MCP_CATALOG` in `packages/ai/src/mcp/catalog.ts` ships two
integrations, each backed by an authored Python skill and OAuth login:
`linear` (`https://mcp.linear.app/mcp`) and `notion`
(`https://mcp.notion.com/mcp`). They ship disabled and become visible to the
model only once valid credentials exist — enablement is derived from
credentials, there is no separate on/off switch.

## How tools are exposed to the model

MCP tools are never registered as top-level agent tools. Two paths:

1. **Built-in skills** — `McpManager.getDisabledBuiltinSkillOverrides()`
   emits `-linear/SKILL.md`-style overrides for every catalog integration the
   user is not logged into, feeding the resource loader from
   `createAgentSessionServices` (`packages/coding-agent/src/core/agent-session-services.ts`).
   After login a resource reload enables the skill and the kernel installs
   and imports the package.
2. **Generic servers** — `McpManager.getEnabledGenericServers()` lists
   user-declared servers (name-pattern-valid, authenticated, non-catalog,
   enabled) plus ACP-supplied servers. `buildSystemPrompt` turns this into a
   "# Generic MCP Connections" section
   (`formatGenericMcpGuidance` in `packages/coding-agent/src/core/system-prompt.ts`)
   telling the model to discover and call through the pre-imported Python
   object: `await mcp.list_tools("remote")` /
   `await mcp.call_tool("remote", "<tool>", arguments)`. The kernel readiness
   check asserts these functions exist (`RUNTIME_READY_CHECK` in
   `packages/coding-agent/src/core/kernel/bootstrap.ts`).

## Rendering in the Fleet UI

The adapter maps engine tool events to typed parts:
`tool_execution_start/update/end` become `tool-*` parts via `makeToolType`
(`web/server/src/event-mapper.ts`). The design system additionally parses
MCP-shaped part types — `tool-mcp__<server>__<tool>` plus the builtin
`ListMcpResources`/`ReadMcpResource` names — in `parseMcpToolType`
(`web/design/src/components/agents/tools/tool-registry.ts`) and renders them
as an `McpTool` card (`web/design/src/components/agents/tools/mcp-tool.tsx`):
verb-aware titles ("Listing issues"), a two-argument subtitle, and output as
a JSON/text code block. Because today's engine routes MCP work through the
kernel, users mostly see IPython-cell cards; the artifact panel still tags
any tool name containing "mcp" as `kind: "mcp"`
(`artifactKind` in `web/design/src/components/fleet-pi/pi/prime-agent-artifacts.ts`),
and the `mcp` artifact kind is part of the presentation contract
(`web/protocol/src/fleet-contract.ts`).

## Connection lifecycle

- **Registration**: `createAgentSessionServices` and the SDK path construct
  an `McpManager`, which resolves catalog + user entries and registers OAuth
  providers (`mcp:<server>` ids). Because `ModelRegistry.refresh()` resets
  the process-global OAuth registry, the manager re-registers user providers
  via the `setOnOAuthProvidersReset` hook
  (`packages/coding-agent/src/core/model-registry.ts`).
- **Connect**: lazy per kernel. First use initializes the connection and
  discovers tools; the connection is then reused by that kernel. Config
  changes swap the connection on the next call; `await mcp.reload()` closes
  all current connections. Kernel shutdown closes HTTP sessions and
  terminates stdio children.
- **Host requests**: the manager exposes `mcp.config` (resolved URL/config so
  Python connects to the same endpoint the host authenticated),
  `mcp.refresh` (refreshes credentials through
  `AuthStorage.getApiKey`, rewriting `auth.json` under lock), and
  `mcp.begin_login` (only wired when an interactive login surface exists).
- **ACP**: clients may pass per-session servers
  (`replaceAcpServers` on `AgentSession`, guarded by an owner id). They use
  client-supplied headers/env directly, never touch `auth.json`, and report
  `credentialSource: "acp"`.
- **Mid-turn logins**: a reload triggered while a turn streams is deferred;
  run `/reload` afterwards to activate the integration.

## Failure modes

- Calling an unauthenticated built-in raises `NotEnabled` from the Python
  wrapper (the fix is `/mcp login <name>`); service-side tool errors raise
  `McpToolError`.
- Credential refresh failures surface instead of masking as "not enabled":
  `mcp.refresh` throws so the kernel reports the real error.
- Tokens are endpoint-bound. For user-declared HTTP servers, `isAuthed`
  compares the stored credential's `endpoint` against the configured URL;
  mismatches count as logged out, and `refreshToken` refuses replay to a
  different URL/resource/issuer. The Fleet adapter recognizes this exact
  error and rewrites it into actionable guidance
  (`withOAuthBindingGuidance` in `web/server/src/event-mapper.ts`).
- OAuth callback port exhaustion (all of 53700-53709 busy) fails loudly with
  a retry hint; leaked concurrent logins cannot wedge later ones.
- Timeouts are bounded separately for startup and calls; a hung stdio child
  dies with the kernel.
- Invalid input never reaches runtime: NUL bytes in stdio argv, non-env-var
  secret values, embedded-credential URLs, and duplicate options are rejected
  by `parseMcpAddArgs`.

Related pages: [OAuth](features--oauth) for the login flows behind `oauth: true` and
`mcp:*` providers, [Slash commands](features--slash-commands) for `/mcp`,
[configuration](reference--configuration) for settings storage,
[security](security) for how `auth.json` is protected, and
[coding-agent kernel](packages--coding-agent--kernel) for the Python
runtime the `mcp` object lives in.
