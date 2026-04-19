# CodexAPP Workspace Rules

## Local Skills

- Create project-specific skills under `.agents/skills/<skill-name>/`.
- Treat `D:\Datas\AI\CodexAPP\.agents\skills` as the default parent directory for new skills in this workspace.
- When using `skill-creator` for a workspace-local skill, always pass `--path D:\Datas\AI\CodexAPP\.agents\skills`.
- Do not place workspace-local skills under `$CODEX_HOME/skills` or `~/.codex/skills` unless the user explicitly asks for a user-scoped or global skill.
- Treat `.agents/skills` as the canonical location for skills that belong to this repository.
