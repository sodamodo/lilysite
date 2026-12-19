# Lilysite

## poteto-mode

This project uses poteto-mode from the pstack skill set in `.claude/` (copied from MiscLife).

- Invoke the `poteto-mode` skill (`/poteto-mode`) with the Skill tool before any other work, and follow it for the whole task.
- The coordinator dispatches implementation to subagents. Every subagent brief starts with the same instruction, plus the absolute path `C:/Users/admin/.t3/projects/lilysite/.claude/skills/poteto-mode/SKILL.md` to read in full if the skill isn't in the subagent's list.
- When a subagent reports back, check that it ran poteto-mode. If it didn't, send the task back.
- Agents may invoke the skill themselves: `.claude/skills/poteto-mode/SKILL.md` has no `disable-model-invocation` flag. Keep it that way.
