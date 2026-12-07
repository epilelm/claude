---
name: review-subagents
description: Review a change with three independent subagents run in parallel — an adversarial reviewer, a regression reviewer and an edge-case hunter — then verify every finding against the code before reporting. Report only; no code is changed. Starts three subagents, so only run it when the user invokes /review-subagents or asks for it by name, never on your own initiative.
---

# Review with subagents

Three reviewers look at the same change from different angles, each without
seeing the others' work or your opinion. You then check every finding yourself
and report only what holds up.

## 1. Work out what to review

- **Default:** everything on the current branch not yet on `origin/main`,
  plus uncommitted changes:
  ```bash
  git fetch origin main
  git diff $(git merge-base origin/main HEAD)
  ```
- If the user named a branch, commit, MR or files, review that instead.
- If the diff is empty, say so and stop.

Collect, for the reviewers:

- The changed file list and the diff. For a large diff, give the file list and
  tell reviewers to read the files themselves rather than pasting everything.
- The Jira ticket key from the branch name, if there is one.
- **The goal**: one or two sentences on what the change is meant to do, taken
  from the ticket, commit messages or the user. Facts only — not your view of
  whether it works.

## 2. Start the three reviewers

Start all three in **one message** with the Agent tool so they run in
parallel. Use the general-purpose agent type, so they can read files, search
and run git and tests.

Each prompt must stand on its own. Give every reviewer:

- the goal, the ticket key, and the files and diff (or how to get them)
- the repo path, and that it is a React Native / Expo app on iOS and Android
- that it must **not edit any files, commit or push** — read and run only
- the report format in step 3

Do **not** give them your own opinion of the change or any suspected bugs —
an agent handed a hypothesis tends to confirm it.

### Adversarial reviewer

> Your job is to prove this change is wrong. Assume it has a bug and find it.
> Check whether it actually achieves the stated goal, or only appears to.
> Question every assumption it makes about state, ordering, timing, threads
> and data shape. Look for race conditions, stale state, double calls,
> unhandled promise rejections, and missing cleanup. Ask: what is the simplest
> way to make this fail?

### Regression reviewer

> Your job is to find things that worked before this change and may not now.
> Find every caller of each changed function, hook, component, type and
> config value, and check that each still behaves correctly. Check the other
> platform — a fix for iOS can break Android and vice versa. Check tests that
> should have changed but didn't, and existing tests the change could break.
> Check interactions with patched libraries in `patches/`, and with feature
> flags, persisted state, and data saved by older app versions.

### Edge-case hunter

> Your job is to find inputs and situations this change does not handle.
> Work through: empty, null, undefined and missing data; zero, one and very
> many items; very long text and other languages; going offline or a slow
> network mid-action; the app moving to the background and back; the screen
> being left mid-action; rapid repeated taps; first launch and fresh install;
> permission denied; a logged-out or expired session; device rotation and
> small screens. Only report cases the changed code actually reaches.

## 3. What each reviewer returns

Ask each reviewer to return a list of findings. Each finding has:

- **Where** — file and line.
- **What** — the defect, in one or two sentences.
- **Failure scenario** — concrete steps: "do X, then Y, and Z happens".
- **Impact** — what the user or the business loses if this ships, in one
  sentence, plus a level: high (crash, data loss, broken main flow), medium
  (wrong behaviour in a real case), low (minor, cosmetic or unlikely).
- **Effort to fix** — small (a few lines, one file), medium (several files or
  needs new tests), large (a redesign, a native or patch change, or needs
  device testing on both platforms), with a short note on what the fix
  involves.
- **Confidence** — confirmed (traced in the code or reproduced in a test) or
  suspected.

Reviewers don't set priority — that needs all findings side by side, so you
set it in step 4.

An empty list is a valid answer. Tell them so — padding with weak findings is
worse than reporting nothing.

## 4. Verify every finding

Reviewers can be confidently wrong. For each finding:

- Open the code and trace the failure scenario yourself.
- **Keep** it if the scenario really happens. **Drop** it if the code already
  handles it, the path can't be reached, or it misreads the code.
- Merge duplicates found by more than one reviewer, and note that several
  found it — that is a useful signal.
- Correct the impact or effort if the reviewer got it wrong.
- **Set the priority** from the impact, how likely the scenario is, and the
  effort:
  - **P1 — fix before merge.** High impact and likely, or any data loss or
    crash in a main flow.
  - **P2 — should fix.** Real wrong behaviour that users will meet, or a high
    impact that is unlikely. Fix in this MR if the effort is small.
  - **P3 — can wait.** Low impact or rare. Fine as a follow-up ticket.

Do not report a finding you have not checked.

## 5. Report

- Start with a summary table of the confirmed findings, sorted by priority
  (P1 first), then by smallest effort within each priority:

  | # | Priority | Impact | Effort | Found by | Finding |
  |---|----------|--------|--------|----------|---------|
  | 1 | P1 | High | Small | Adversarial, Edge cases | Playlist keeps playing after delete |

  "Found by" names every reviewer that reported the issue: Adversarial,
  Regression or Edge cases.

- Then, for each finding: file and line, what is wrong, the failure scenario,
  priority, impact (level and sentence), effort to fix (size and what the fix
  involves), and which reviewer found it.
- Write in plain language, the way commit messages are written in this repo.
- After the list, a short line on what was dropped and why, for example
  "Dropped 4: two already handled by the guard in X, two unreachable".
- If nothing survived, say so plainly.
- End with a **usage table**, one row per reviewer and a total:

  | Reviewer | Tokens | Tool uses | Time | Reported | Kept |
  |----------|--------|-----------|------|----------|------|
  | Adversarial | 48,210 | 31 | 2m 10s | 5 | 2 |
  | Regression | … | … | … | … | … |
  | Edge cases | … | … | … | … | … |
  | **Total** | … | … | … | … | … |

  Take tokens, tool uses and time from the usage figures the Agent tool
  returns with each reviewer's result. "Reported" is how many findings the
  reviewer sent back; "Kept" is how many survived your check. If a figure
  wasn't returned, write "not reported" — never estimate it. This table
  covers the three reviewers only, not your own verification work; say so
  under the table.

Then ask which findings to fix. **Do not change any code** until the user
says which.
