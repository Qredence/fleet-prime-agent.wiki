# Prime Agent runtime (`prime-agent-runtime/`)

Python IPython kernel shim (requires Python >= 3.10, `ipykernel`, `prime-agent-runtime` installed). Provides `IPythonKernelProvisioner`, lazy-provisioned on first use. The `rlm` bridge uses Python runtime functions (`packages/coding-agent/src/core/rlm-runtime/`). Settings (`PRIME_AGENT_KERNEL_PYTHON`) allow using an existing environment instead of the managed runtime.

Related: [Coding agent index](packages), [TUI](../tui/index.md)
