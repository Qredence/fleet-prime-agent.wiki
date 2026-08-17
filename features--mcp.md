# MCP

Model Context Protocol integration allows external tool servers. The agent runtime (`packages/coding-agent/src/core/extensions/`) treats MCP servers as extensions; registered tools use the standard `AgentTool` interface (`execute`, `prepareArguments`). Extension runtime (`ExtensionAPI`) must include MCP-capable extensions behind a negotiated capability gate if they affect daemon behavior.

Related: [Extensions](packages--coding-agent--extensions), [Tools](packages--coding-agent--tools)
