# prime-agent-runtime (Python kernel shim)

Active contributors: kt, Sebastian Müller, Seth Karten

## Purpose

The kernel-side half of Prime Agent's recursion story. `prime-agent-runtime/` is
a small Python package (import name `rlm`) installed into the managed Jupyter
kernel's venv, giving Recursive Language Model (RLM) subagents, harness state,
MCP clients, and a typed request bridge back to the TypeScript host. It is
vendored verbatim alongside `packages/` and must never be edited locally (see
[overview](overview)).

## Package layout

```
prime-agent-runtime/
├── pyproject.toml        # hatchling build; wheel ships src/rlm
├── uv.lock               # locked deps
├── test/                 # pytest suite (harness, mcp, mcp_base, skills)
└── src/rlm/
    ├── __init__.py       # rlm facade: spawn/model/subagent API + host_request
    ├── harness.py        # HarnessState CRUD store (prompts, memories, skills, subagents)
    ├── skill.py          # tyro-based CLI helpers for Python skills
    ├── mcp.py            # generic kernel-owned MCP client registry
    └── mcp_base.py       # McpIntegration base class for authored integrations
```

`prime-agent-runtime/pyproject.toml` declares:

- `requires-python = ">=3.11"`; dependencies exactly `ipykernel`, `mcp>=2,<3`,
  `nest-asyncio`, `tyro`
- `[build-system]` hatchling, wheel target `packages = ["src/rlm"]`

The engine pins the interpreter to Python 3.11 (`PYTHON_VERSION` in
`packages/coding-agent/src/core/kernel/bootstrap.ts`) and installs this source
tree directly (see [provisioning](#venv-provisioning)). The kernel subsystem
that hosts it is documented in [coding-agent kernel](coding-agent/kernel.md);
the TS recursion layer is [coding-agent rlm-runtime](coding-agent/rlm-runtime.md).

## Module-by-module

### `src/rlm/__init__.py` — the `rlm` facade

Everything the model sees inside a cell hangs off one object:

```python
handle = await rlm("sub-task")          # spawn a child; returns once admitted
models = await rlm.find_models("sonnet")
kids   = await rlm.list_subagents()
await rlm.delete_subagent(handle.rlm_child_id)
```

Key mechanics:

- **`host_request(type, payload)`** opens a Jupyter comm on target
  `host.request` (`HOST_COMM_TARGET`), sends `{...(payload), type}`, and awaits
  a dict reply with `status: "ok"` (resolves the remaining keys) or
  `"error"` (raises `RuntimeError`). `_install_control_comm_handlers()` copies
  the kernel's `comm_msg`/`comm_close` handlers onto the control channel so
  replies arrive even while an `execute_request` is in flight.
- **Typed payloads**: replies are validated field-by-field into frozen
  dataclasses — `RLMSpawnHandle` (`rlm_child_id`, `name`, `session_dir`,
  `model`), `RLMModel`, `RLMSubagent` — so a malformed host reply fails loudly
  instead of leaking `None`s into agent code.
- **Spawn semantics**: `run()` returns when the child task is *admitted*, never
  with the child's answer. Results arrive later through explicit
  `agent_message` replies or files (this contract is restated in
  `HarnessState.overview()` so the model reads it in-context).
- **Callable module**: `sys.modules[__name__].__class__` is swapped for
  `_CallableModule`, so plain `await rlm(...)` also works; `rlm` itself is a
  `_RLMCallable` instance carrying `harness` and `get_harness_state`.
- **`_HarnessProxy`** resolves harness state *on every attribute access*
  rather than at import time. The kernel forkserver preimports `rlm` in a
  template process before per-session env vars exist; binding state then would
  freeze an env-less resolution into every forked kernel. Unconfigured local
  stores degrade to an in-memory view whose writes raise instructively.
- **Lazy MCP exports**: `McpIntegration`/`McpToolError`/`NotEnabled` resolve
  through a module-level `__getattr__`, so `import rlm` never requires the
  optional `mcp` SDK.

### `src/rlm/harness.py` — reset-free refinement state

`HarnessState` is a JSON-file CRUD store for four entry kinds — `prompt`
notes, `memory`, `skill`, `subagent` specs — plus an append-only list of
`RefinementEvent`s. Points worth knowing:

- **Location resolution** (`_state_file`): local scope uses
  `RLM_HARNESS_STATE_DIR`, falling back to `$RLM_SESSION_DIR/harness`;
  missing both raises. Global scope uses `RLM_GLOBAL_HARNESS_STATE_DIR` or the
  agent dir (`PRIME_AGENT_CODING_AGENT_DIR` > `PI_CODING_AGENT_DIR` >
  `~/.prime/agent`). Set-but-empty env values count as unset.
- **Local/global scoping**: methods accept `global_=True` (and tolerate
  `[global:id]` / `[local:id]` id prefixes copied from `overview()` output),
  delegating to the cached global store.
- **Out-of-process sync guard**: the long-lived kernel caches its instance;
  `_sync_from_disk()` compares the file mtime recorded at last load/save and
  reloads when another process (the host `/refine` command) rewrote it, so a
  stale in-kernel save cannot clobber host edits.
- **Skill entries** require a validated Python reference (`type: "python"`,
  an `import`/`python_import`, and a `callable`/`call_pattern`) plus an
  `arguments` contract; title/content-only updates preserve them.
- `create()`/`update()` sync once and then mutate, so create-or-fail cannot be
  silently turned into an update by a second reload.
- The TS side mirrors these paths: `packages/coding-agent/src/core/agent-session.ts`
  injects `RLM_DEPTH`, `RLM_MAX_DEPTH`, `RLM_SESSION_DIR`,
  `RLM_HARNESS_STATE_DIR`, `RLM_GLOBAL_HARNESS_STATE_DIR`, and
  `PRIME_AGENT_CODING_AGENT_DIR` into the kernel environment
  (`_rlmKernelEnv()`).

### `src/rlm/skill.py` — the Python-skill CLI contract

Two tiny helpers behind the "installed skills are runnable CLIs" convention:

- `run_cli(func)` parses argv with `tyro.cli(func)` (async functions are
  awaited) and prints any non-None result.
- `cli()` is the console-script entry point: it derives the module name from
  the script filename (`Path(sys.argv[0]).stem`), imports it, and runs its
  `run()`. The script name must match the skill import name exactly
  (underscores, not dashes) — mismatches raise a `RuntimeError` naming the fix.

### `src/rlm/mcp_base.py` — authored MCP integrations

Base class for Python skill packages that wrap one MCP server, letting cells
write ordinary Python:

```python
import linear
issues = await linear.list_issues(team="Engineering")
```

- **Credentials**: read from the host's `auth.json` under provider id
  `mcp:<server>`; a `bearer_token_env` static token wins over OAuth. OAuth
  tokens expire with a 30-second skew; expired tokens trigger
  `host_request("mcp.refresh", ...)` and re-read. Interactive login always
  happens host-side.
- **Transport**: a fresh streamable-HTTP `ClientSession` per tool call
  (`_resolve_streamable_http()` tolerates several `mcp` SDK signature
  generations, using its own `httpx2` client with 30s/300s timeouts and no
  redirects when required). Per-call connects survive kernel snapshot/restore
  and token rotation.
- **Auto-binding**: `__getattr__` discovers tools on first use and binds each
  server tool as an async method, complete with docstring built from the tool
  description and JSON-Schema arguments. Unknown names raise with the
  available-tool list. `call_tool(name, args)` is the explicit escape hatch.
- **Errors**: `NotEnabled` (installed but not logged in — the message tells
  the agent to relay `/mcp login <server>` to the user) and `McpToolError`
  (server flagged the result as an error).
- `_parse_result` prefers structured content, falls back to joined text blocks,
  and dumps non-text content blocks as plain dicts.

### `src/rlm/mcp.py` — user-configured MCP registry

A kernel-owned registry (`list_tools`, `call_tool`, `reload`, `close`) for the
user's declared `mcpServers`, complementary to `mcp_base`:

- **Config is host-owned**: `_config(server)` fetches the server's settings
  entry via `host_request("mcp.config", ...)`; disabled or undeclared servers
  fail fast. HTTP auth uses endpoint-bound credentials (`_bound_auth`: a token
  stored for a different URL is never attached) or a `bearerTokenEnvVar`.
- **Transports**: `http` (streamable HTTP with Bearer headers) and `stdio`
  (spawned subprocess with a scrubbed environment — only safe-listed vars pass
  through, and configured env values must use `{"env": "NAME"}` references).
- **Generations**: `_Generation` ties one connection to one config snapshot;
  when the config changes, the old generation closes and a new one opens.
  `enabledTools`/`disabledTools` gate individual tools (`PermissionError`
  otherwise). Defaults: 20s startup timeout, 60s per-call timeout, 2.5s
  shutdown timeout — deliberately below the host's 5s kill deadline.
- **Diagnostics hygiene**: stdio stderr flows through a bounded pipe-backed
  tail (`_StderrTail`, 8 KiB / 40 lines) that strips ANSI escapes/control
  chars and redacts configured secrets and private values before any of it
  appears in an `McpStartupError`.
- **Loop discipline**: all registry state belongs to one owner asyncio loop
  (`bind_owner`/`_dispatch`); other loops get futures marshalled via
  `run_coroutine_threadsafe`. `install_shutdown_hook()` monkeypatches
  `kernel.do_shutdown` once so `close()` drains in-flight operations and
  closes generations when the kernel shuts down — this is what the TS
  bootstrap cell invokes.

## How it boots inside the kernel

1. **Provisioning** guarantees a Python where `RUNTIME_READY_CHECK` passes:
   `import rlm`, `McpIntegration`, `rlm.mcp.list_tools/call_tool`, `rlm.run`,
   callable `rlm`, `host_request`, `find_models`, `harness` proxies, and the
   full harness CRUD surface (see below).
2. **First cell**: the `ipython` tool injects the bootstrap code from
   `packages/coding-agent/src/core/tools/ipython.ts` (`RLM_BOOTSTRAP_BASE_CODE`):
   `nest_asyncio.apply()`, `import rlm`, bind `rlm`/`mcp` names, and call
   `mcp.install_shutdown_hook()`. If `rlm` fails to import, a
   `_PrimeAgentMissingRlm` stub raises an instructive error pointing at
   removing `~/.prime/agent/kernel-venv` or setting `PRIME_AGENT_KERNEL_PYTHON`.
   Installed Python skills get callable-module wrappers in the same cell.
3. **Fast boots (Linux)**: the forkserver
   (`packages/coding-agent/src/core/kernel/fork-server-script.ts`) preimports
   `IPython`, `ipykernel`, `jupyter_client`, `nest_asyncio`, and best-effort
   `rlm` once in a template process, `gc.freeze()`s the heap, and forks
   kernels per request; children apply their own cwd/env post-fork and rebuild
   the `IPKernelApp` singleton. This is why `_HarnessProxy` defers env
   resolution to first access.

## TS ↔ Python boundary

One mechanism carries everything: Jupyter comms on target `host.request`,
with newline-free JSON payloads in both directions.

```mermaid
sequenceDiagram
    participant Cell as Python cell
    participant RLM as rlm shim
    participant KM as KernelManager (TS)
    participant H as HostRequestHandlers

    Cell->>RLM: await rlm("sub-task")
    RLM->>KM: comm open host.request {"type":"rlm.run",...}
    KM->>H: handleHostRequest(data) + cellSourceCode
    H-->>KM: {rlm_child_id, name, session_dir, model}
    KM-->>RLM: comm_msg {status:"ok", ...}
    RLM-->>Cell: RLMSpawnHandle
    Note over Cell,H: results arrive later via agent_message / files
```

Host-side registration lives in
`packages/coding-agent/src/core/agent-session.ts` (`_createKernelHostHandlers`)
using adapters from `packages/coding-agent/src/core/rlm-runtime.ts`:
`rlm.run`, `rlm.find_models`, `rlm.list_subagents`, `rlm.delete_subagent`,
`model.info`, optionally `goal.*`, `compact.*`, `refine.*`,
`rlm_heartbeat.*`, `agent_message.*`, `agent_observe.*`, plus
`mcp.config`/`mcp.refresh` from
`packages/coding-agent/src/core/mcp/mcp-manager.ts`.
`packages/coding-agent/src/core/kernel/index.ts` owns the transport:
`handleCommMessage` recognizes the target, dedupes per comm id, tags requests
with the triggering cell's source, and answers `status: ok|error` on the
control channel.

## Venv provisioning

`scripts/setup-kernel-venv.sh` is a two-line wrapper around
`npx tsx packages/coding-agent/src/core/kernel/bootstrap-cli.ts`, i.e. it runs
`ensureKernelPython()` outside a session:

- Env override `PRIME_AGENT_KERNEL_PYTHON` is validated (ipykernel, current
  runtime, default packages) and used verbatim; otherwise a uv-managed venv is
  built at `~/.prime/agent/kernel-venv` (XDG-data-home fallback), installing
  Python 3.11, `ipykernel`, this package (source path in dev/dist layouts,
  registry name otherwise), `dill` for namespace snapshots, and the default
  extra packages (requests, httpx, pandas, numpy, scipy, bs4, lxml, pydantic,
  tyro, ...).
- uv installation is opt-in via `PRIME_AGENT_INSTALL_UV=1` (interactive
  confirm otherwise).
- Rebuilds are content-driven: `.bootstrap-version` records a sha256 identity
  of every `src/rlm/*.py` plus `pyproject.toml` (schema 8); any runtime or
  dependency change invalidates the venv. Concurrent bootstraps serialize
  through a `.bootstrap.lock` directory with stale-PID recovery.
- Per-project Python skills are installed editable, topologically sorted by
  their inter-dependencies; failures warn and skip instead of blocking boot.

Deleting the venv forces a clean rebuild on the next kernel boot.

## Testing

`prime-agent-runtime/test/` holds pytest coverage for harness CRUD/scoping,
both MCP modules, the skill CLI contract, and the agent-message skill; the TS
side exercises the boundary through `packages/coding-agent/test/suite/` with
the faux provider.

## Key source files

| File | Contents |
|---|---|
| `prime-agent-runtime/pyproject.toml` | Package metadata; hatchling wheel of `src/rlm` |
| `prime-agent-runtime/src/rlm/__init__.py` | `rlm` facade, `host_request`, dataclass payload validation |
| `prime-agent-runtime/src/rlm/harness.py` | `HarnessState` persistence and scoping |
| `prime-agent-runtime/src/rlm/skill.py` | tyro CLI helpers for skills |
| `prime-agent-runtime/src/rlm/mcp_base.py` | `McpIntegration` base class |
| `prime-agent-runtime/src/rlm/mcp.py` | Generic MCP registry + shutdown hook |
| `scripts/setup-kernel-venv.sh` | Provisioning entry point |
| `packages/coding-agent/src/core/kernel/bootstrap.ts` | `ensureKernelPython`, ready checks, versioning |
| `packages/coding-agent/src/core/tools/ipython.ts` | Kernel bootstrap cell wiring `rlm` |
