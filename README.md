# claude

My Claude Code skills.

## Skills

- `skills/init-task` — start work on a Jira ticket: cut a branch from a fresh
  `origin/main`, fetch the ticket, name the branch after it and summarise it.

## Using a skill in a project

Link the skill folder into the project's `.claude/skills/`, so edits made in
either place change the same file:

```bash
ln -s ~/Projects/claude/skills/init-task <project>/.claude/skills/init-task
```
