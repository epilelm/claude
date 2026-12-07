# claude

My Claude Code skills.

## Skills

- `skills/init-task` — start work on a Jira ticket: cut a branch from a fresh
  `origin/main`, fetch the ticket, name the branch after it and summarise it.
- `skills/library-bug-fix` — before fixing a bug inside a third-party library,
  look for the same bug upstream and cite the link in the MR and patch notes.
- `skills/review-subagents` — review a change with three subagents in parallel
  (adversarial, regression, edge cases), verify their findings, report only.

## Using a skill in a project

Link the skill folder into the project's `.claude/skills/`, so edits made in
either place change the same file:

```bash
ln -s ~/Projects/claude/skills/init-task <project>/.claude/skills/init-task
```
