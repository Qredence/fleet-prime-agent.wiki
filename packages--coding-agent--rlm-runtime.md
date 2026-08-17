# RLM runtime (`packages/coding-agent/src/core/rlm-runtime/`)

Recursive language model (`rlm(...)`) spawns real child agents (`SubagentRuntimeHost`, `RlmSubagentRuntime`). Subagents run in parallel or background and return results programmatically. The RLM harness (`/refine`) uses trajectory evidence to update supplemental state; it does not modify the base prompt.

Related: [Coding agent index](packages--coding-agent), [Refinement](packages--coding-agent--refinement)
