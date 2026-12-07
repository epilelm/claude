---
name: init-task
description: Start work on a Jira ticket. Asks for the ticket number, cuts a branch from a freshly fetched default branch, fetches the ticket from Jira, renames the branch to match the ticket summary, summarises the ticket in plain language, and titles the session. Use when the user says they are starting a ticket or a new task, pastes a bare Jira key such as IA-1234, or invokes /init-task.
---

# Initialise a task from a Jira ticket

End state: a correctly named branch off fresh `origin/<default>`, the ticket's
content read and summarised, the session titled. No file edits, no commits, no
pushes — this skill only sets the stage.

## 1. Get the ticket key

Take it from the skill arguments if present. Otherwise ask in one line
("Which ticket?") and stop until the user answers.

Normalise to `ABC-1234`: uppercase the project key, strip spaces, brackets and
a trailing colon. A bare number with no project key is not enough — ask.

## 2. Refuse to move a dirty worktree

```bash
git status --porcelain
```

Any output → stop. List the changed files and ask whether to stash, commit, or
carry on anyway. Never switch or create a branch over uncommitted work without
the user saying so.

## 3. Learn this repo's branch convention

Do this before naming anything — the skill is global, the convention is not.

- `grep -in branch CLAUDE.md CLAUDE.local.md` — a documented scheme always
  wins. Plain filenames, no glob: an unmatched glob makes zsh abort the whole
  command.
- `git branch -a --sort=-committerdate | head -30` — mirror the shape actually
  in use: segment order, separator, where the key sits, its case.

Default scheme when nothing says otherwise (and the one in use on the Les Mills
instructor mobile-app repo):

```
(feature|bugfix|config|test|pipeline|chore|docs|renovate)/<KEY>/<short-description>
```

Ticket key uppercase, description lowercase with hyphens.

## 4. Cut the branch immediately

If a branch for this key already exists, check it out instead of making a
second one:

```bash
git branch -a --list "*<KEY>*"
```

Otherwise branch off the freshly fetched remote default branch — never local
`main`, which is usually stale:

```bash
DEFAULT=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo origin/main)
git fetch origin "${DEFAULT#origin/}"
git switch --no-track -c "task/<KEY>" "$DEFAULT"
```

`--no-track` is required, not optional. Without it git makes `origin/main`
the new branch's upstream (branching from a remote branch does that by
default), the rename in step 6 keeps it, and an editor's Push / Sync button
then pushes the work **straight to `main`**. Ordinary pushes to `main` are
allowed for Maintainers, so branch protection does not stop it. This
happened on IA-1808 (2026-11-12, via GitHub Desktop).

Check it before moving on. The branch line must show **no** `[origin/...]`:

```bash
git branch -vv --list "task/<KEY>"
```

If it does, run `git branch --unset-upstream`. The branch gets its own
upstream when it is first pushed (`git push -u origin HEAD`).

`task/<KEY>` is a placeholder. It exists so work can start even if Jira is
unreachable; step 6 renames it.

## 5. Fetch the ticket

The Atlassian tools are deferred — load them first:

- `ToolSearch` with query `+getJiraIssue`
- If no site context yet, call `getAccessibleAtlassianResources` once and reuse
  the `cloudId`.
- `getJiraIssue` with the key. Ask for the summary, issue type, status,
  description and acceptance criteria.

If Jira is unauthorised or the key does not exist: say so plainly, leave the
placeholder branch in place, and stop. Do not invent a branch name.

## 6. Rename the branch

Pick the type segment from the Jira issue type:

| Issue type | Segment |
|---|---|
| Bug, Defect | `bugfix` |
| Story, Improvement, New Feature | `feature` |
| Task, Sub-task, Chore | `chore` |

Then let the summary override it when it clearly points elsewhere: docs →
`docs`, unit/e2e tests → `test`, CI, pipeline or build config → `pipeline`,
app or env configuration → `config`, dependency bumps → `renovate`.

Slug from the summary: strip the ticket key and any leading `[...]` tag,
lowercase, ASCII only, every run of non-alphanumerics becomes one hyphen, drop
filler words, keep roughly the first 4–6 meaningful words and under ~40
characters, no leading or trailing hyphen.

Apply it, and do not ask first:

```bash
git branch -m "<type>/<KEY>/<slug>"
```

## 7. Title the session

`ToolSearch` with query `select:mcp__ccd_session_mgmt__set_session_title`, then
set the title to `<KEY> <summary>`, trimmed to something readable.

## 8. Summarise, then stop

Report back in the plain, bulleted language this user asks for in commit
messages — ordinary words, no internal symbol names:

- What the ticket is asking for, in a sentence.
- Why it matters / what the user-visible symptom is.
- Acceptance criteria, as bullets, if the ticket has any.
- Anything genuinely ambiguous or missing, flagged as a question.
- The branch name now checked out.

Then stop. Do not start editing files — this user wants to investigate and
agree an approach before any change is made.
