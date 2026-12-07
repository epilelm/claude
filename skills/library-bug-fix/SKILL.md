---
name: library-bug-fix
description: Before fixing a bug that lives in a third-party library, search that library's GitHub issues, pull requests and changelog for the same bug, and cite what you find in the MR description, the patch notes and a code comment. Use when the cause of a bug is in a package under node_modules, when adding or changing a patch-package file in patches/, when considering a library upgrade to fix a bug, or when invoked as /library-bug-fix.
---

# Library bug fix

When a bug's cause is inside a third-party library, someone else has often hit
it already. Find that first. An upstream issue or fix tells us whether to
upgrade, copy an existing fix, or write our own, and the link lets reviewers
check our reasoning.

Do this **before** writing the fix, not after.

## 1. Pin down the library

- Package name, and the **exact installed version** — read it from
  `node_modules/<pkg>/package.json`, not the range in our `package.json`.
- Its source repo — the `repository` field in that same `package.json`.
- If a patch already exists in `patches/`, read its entry in
  `patches/README.md` first; it may already cite an upstream issue.

## 2. Search upstream

There is no `gh` CLI on this machine. Use web search and fetch the GitHub pages
directly.

Search for:

- **Issues, open and closed** — the exact error message, the function or class
  where it fails, and the symptom in plain words, each combined with the
  platform (iOS / Android) where it matters.
- **Pull requests, open and merged** — a fix may exist that was never released,
  or was released after our version.
- **Changelog and releases** between our version and the latest — look for
  the symptom or the code area.

Run several searches with different wording before concluding there is no
match. Open the candidates and read them: a matching title is not a match. It
counts only if the cause or the stack trace matches ours, not just the symptom.

## 3. Decide what the result means

- **Fixed in a newer release.** Note the version. Say whether we can upgrade
  to it, respecting pinned-version rules already in place (for example, stay
  on react-native-video v6). If we can't upgrade, base our patch on the
  upstream fix.
- **Known but not fixed.** An open issue, or an unmerged PR. If there's a PR,
  base our fix on it where it fits, and say how ours differs.
- **Nothing found.** Say so, and list the search terms used, so the next
  person doesn't repeat the same searches.

Tell the user what you found, with the links, before starting the fix.

## 4. Cite it

Put the link in each of these:

- **MR description** — one bullet, for example:
  - `* Upstream: <link> (open, no fix yet)`
  - `* Upstream: <link> (fixed in 6.20.0, can't upgrade because …)`
  - `* Upstream: no matching issue found (searched: "…", "…")`
- **`patches/README.md`** — in that patch's entry, when the fix is a patch.
- **Code comment** — one short line above the patched code, giving the link.
  No ticket numbers in comments.

## Rules

- **Never invent or guess a link.** Only cite a URL you actually opened and
  read. If nothing matches, write "No matching upstream issue found".
- Cite the most specific match — the PR with the fix beats the issue that
  reported it. Cite both if both help.
- Say how close the match is when it is not exact: "same crash, different
  trigger".
- Don't comment on, open, or react to upstream issues or PRs. If nothing was
  found and an upstream report would help, offer to draft one for the user to
  file themselves.
