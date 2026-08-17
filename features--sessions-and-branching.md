# Sessions and branching

Persistent sessions (`packages/coding-agent/src/core/session-manager.ts`, version 3). Branch summaries (`createBranchSummaryMessage`) and compaction (`prepareBranchEntries`) keep transcripts manageable. Sessions resume via `--resume` (CLI) or `attach` (daemon). Parent/child session links (`parentSession`, `rlmDepth`) track subagent spawning. Session entries include `message`, `custom_message`, `compaction`, `branch_summary`, `git_state`.

Related: [Session runtime](packages--coding-agent--session-runtime)
