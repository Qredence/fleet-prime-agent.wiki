# Skills (`packages/coding-agent/src/core/skills/`)

Executable packages: `MarkdownSkill`, `PythonSkill`. Loaded via `loadSkills`, `loadSkillsFromDir`. Skills register as extensions (`ExtensionRuntime`, `ExtensionAPI`) and add tools/commands/shortcuts. Skill packages are importable Python or markdown-based; the built-in skill creator turns recurring workflows into personal or project-level skills.

Related: [Extensions](packages--coding-agent--extensions), [Refinement](packages--coding-agent--refinement)
