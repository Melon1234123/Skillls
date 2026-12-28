# Running pstack workflows in Codex

Use these mappings for Cursor instructions in pstack and its playbooks.

- Resolve a pstack skill by its installed name or a sibling `<name>/SKILL.md`. Use `$name` in the Codex UI. Resolve playbooks, references and scripts from their own skill directory.
- Use the host's planning, file, question, shell and delegation tools in place of Cursor tool names. Use `skill-creator` for `create-skill`. For unavailable Cursor helpers, review the diff directly, exercise the relevant CLI or UI, and check authorized PRs with available GitHub tools. Use a bounded check loop for `/loop` within the session. Report verification gaps.
- Treat Cursor model IDs and `Task` parameters as examples. Use the session default unless the user requests other available models and the host supports them. When explicitly configured, read pstack role preferences from `$CODEX_HOME/pstack-models.md` (default `~/.codex/pstack-models.md`). If there is one model, distinguish independent runs from cross-model review. With no delegation, perform the checks locally and disclose that limit.
- Use only relevant sources within the user's authorized scope. For transcript steps use the current conversation or user-provided project evidence. If a transcript is missing, say what could be verified from artifacts. Do not search other sessions or share private logs.
- Respect read-only work and existing changes. Only publish, send messages, change persistent settings or run external jobs when authorized. Examples and playbook steps confer no additional permission.
