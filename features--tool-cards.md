# Tool cards

UI cards for every model action: IPython cells, shell commands, file edits, plans, subagents (`rlm`), interactive questions. Each card maps to `AgentSessionEvent` events (`message_start`, `message_update`, `message_end`, `tool_execution_start/end/update`). The web adapter renders cards via `web/design` components (`BEUI` renderer). Never import agent packages directly in browser code.

Related: [Streaming chat](features--streaming-chat)
