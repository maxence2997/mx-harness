---
name: mx-commit
description: >
  Deprecated: still works; joins mx-flow in the next major version.
  Commit pending changes as one commit per logical concern, following the
  project's message convention. Use when the working tree holds several
  changes or the convention must be enforced. Usage: /mx-commit [--auto]
author: Maxence Yang
github: https://github.com/maxence2997/mx-harness
source: https://github.com/maxence2997/mx-harness/tree/main/mx-commit
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# mx-commit

## Auto-update

Unless another mx-* skill invoked this one, run
`bash "$HOME/.mx/.mx-harness-install.sh" --auto-update` before anything else,
if that file exists. It always exits 0 and prints nothing when there is no
news. Show the user anything it prints. If the output starts with
`mx-harness updated`, re-read this SKILL.md. Then continue with the skill; do
not run the command again during this skill run, even if it reported a failure.

## Deprecated

This skill still works and mx-flow still calls it. The next major version
moves it into mx-flow and removes the standalone command. When the user
invoked it directly, say so in one line at the end of the run; under an
orchestrator, say nothing.

## Trigger

```
/mx-commit          # interactive — shows the drafts and waits for approval
/mx-commit --auto   # non-interactive — commits all units immediately
```

Use `--auto` when invoked from an orchestrating skill (e.g. mx-flow). Use the default when invoked directly by the user.

## Hard Rules (never violate)

- Never use `--no-verify` or `--no-gpg-sign` unless the user explicitly requests it.
- Never amend a commit that has already been pushed.
- Never commit files that likely contain secrets (`.env`, credentials, private keys such as `*.pem` or `*.key`).

## Step 1 — Load the convention

Read `references/commit-message.md` (located in the same directory as this SKILL.md): the default format, types, rules and examples.

Then check whether the repository documents its own commit convention: a section on commit messages in `CLAUDE.md`, `AGENTS.md` or `CONTRIBUTING.md` at the repo root, or in `.github/CONTRIBUTING.md`. Where it differs from the defaults (subject format or length, body style, types, language), follow the repository, and keep the defaults for anything it leaves unsaid. Say which file you followed.

## Step 2 — Group by logical concern

Look at all pending changes, staged and unstaged together. If there are none, tell the user and stop.

Screen the file list before grouping: a file the secrets rule above covers goes into no unit — name it in the output and leave it uncommitted.

Group the rest into **logical units**, one commit each:

- A unit is one coherent change with exactly one commit type.
- Files of the same behaviour change belong together; test files go with their implementation.
- Unrelated changes are split into separate units, committed dependencies first.

If everything is one concern, say so in one line and use a single unit. A trivial change (typo, bump, comment) gets a subject and no body; Step 1's subject format and length limit still apply.

## Step 3 — Draft and commit

Draft one message per unit in Step 1's convention. Without `--auto`, present all drafts grouped by unit and wait for approval before committing any of them. With `--auto`, commit every unit without pausing.

Commit the units in order. Stage only the files of the unit being committed, by file name (`git add <file1> <file2> ...`).

If `git commit` exits non-zero (hook rejection, empty commit, signing failure), stop the
run — that unit is not committed. Report the hook output verbatim, list which units were
committed and which were not yet attempted, and leave the working tree as it is.
Never retry with `--no-verify`.

If a commit needs correcting afterwards — this run's or an earlier one — the amend rule above decides how: amend only when `git branch -r --contains <hash>` prints nothing; otherwise add a new commit.

## Step 4 — Report

Show the commits this run made — short hash, subject, files changed — from a single `git log -<n> --oneline --stat` call, where n is the number of commits this run made. Never report a unit as committed when its `git commit` exited non-zero: no commit exists for it, so report it as failed with the hook output.
