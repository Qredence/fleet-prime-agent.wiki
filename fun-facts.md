# Fun Facts

Verified trivia from the repository's history. Every item below was measured or read directly; nothing is folklore. Dates and figures cross-check against [by-the-numbers.md](by-the-numbers) and [lore.md](lore).

## 1. The name is on its third owner, but the `pi` never left

This codebase descends from Mario Zechner's [pi-mono](https://github.com/badlogic/pi-mono) (the README thanks that lineage explicitly), passed through Prime Intellect, and now ships as Qredence's Fleet product — yet every npm package still carries the founding prefix: `@earendil-works/pi-ai`, `pi-agent-core`, `pi-tui`, `pi-coding-agent`. The "Earendil" scope arrived on 2026-05-07 in commit `3e5ad67e0 "chore: migrate pi packages to earendil works scope"`. Eärendil is Tolkien's mariner who carries a star's light across the sky — an apt namesake for an agent product, though the repo only records *when* the name changed, not why. The fleet half of "Fleet Prime" dates to 2026-08-13, when commit `8a9fe581e` rebranded the web app and added the `fleet-prime.sh` launcher.

## 2. An entire host abstraction was executed by ADR

[docs/adr/0001-kill-interactivemode-localsessionhost.md](../docs/adr/0001-kill-interactivemode-localsessionhost.md) is the repo's first architecture decision record, and it does not mince words: `InteractiveModeLocalSessionHost` was a "legacy" backdoor that handed terminal UI code raw `AgentSession`, `SessionManager`, and `ExtensionRunner` objects. Every feature built through it silently broke daemon mode, so rather than patch call sites one by one, the team deleted the whole class of escape hatch. The removal ran as three coordinated PRs on 2026-08-11 and bumped the daemon wire protocol to v8 in the process. `CONTEXT.md` now bans the very vocabulary — "local host", "host services", "legacy bridge" are listed anti-terms. It is rare for a codebase to outlaw not just a pattern but its name.

## 3. The oldest surviving code is tab completion

Five TypeScript files from the very first commit (`a74c5da11`, 2025-08-09, "Initial monorepo setup") still sit at their original paths: `packages/agent/src/agent.ts`, `packages/tui/src/autocomplete.ts`, and `packages/tui/src/index.ts`, among others. Git blame shows lines in them dated 2025-08-09 — day zero. Through three owners, two renames, and 4,600+ commits, pressing Tab has been completing things with code written before anything else in the tree existed.

## 4. Two TODOs guard the exit door

The entire fleet-plus-engine source tree contains exactly **two** TODO comments, and both live at the end of the same file, `packages/coding-agent/src/core/kernel/index.ts`:

> Line 1823: `// TODO: plumb AbortSignal through AgentSession.prompt so disposal can cancel long-running child loops.`

> Line 1838: `// TODO: replace this best-effort hard-exit path if Node exposes an awaitable process-exit cleanup hook.`

Both are about shutdown hygiene — cancelling runaway child work and exiting cleanly. For a self-improving agent whose whole job is spawning processes, the known debt concentrates precisely on how to stop.

## 5. A generated file dwarfs everything humans wrote

The largest file in the repository is `packages/ai/src/models.generated.ts` at **22,331 lines** — a machine-generated model catalog that no human maintains (the root `UPSTREAM` manifest even whitelists it from sync verification). The largest handwritten file, `packages/coding-agent/src/core/agent-session.ts` at 11,748 lines, is barely half its size. And the third-largest file overall is a single test suite, `test/daemon-mode.test.ts`, at 10,356 lines.

## 6. Fifty-five releases in ninety-nine days

Between the first tag (`v0.0.1-demo.1`, 2026-05-14 — followed by five more demo tags the same day) and `v0.8.0` (2026-08-21), this lineage cut **55 release tags**, including four minor versions in eighteen days during August 2026. Six of those demo tags share a single birthday, which may be a record for release-day enthusiasm.

---

Related: [by-the-numbers.md](by-the-numbers) · [lore.md](lore) · [overview/architecture.md](overview--architecture)
