# mx-pr

> **Deprecated.** Still works in this major version. The next major version moves it into `mx-flow` and removes the standalone `/mx-pr` command.

Draft a pull/merge request from the feature spec and git log, review it, then publish — or skip.

## Usage

```
/mx-pr <name>   # draft PR for named feature
/mx-pr          # name taken from the feature worktree or the branch name, or asked
```

## What it does

1. Reads `~/.mx/<project>/<name>/spec.md`, `.mx/<name>/plan.md` when it exists, and the git log since the branch left the remote base branch (`origin/develop` or `origin/main`) — the branch the PR is compared with, so an unpushed or stale local copy cannot drop or add commits
2. Drafts a structured PR description from the history — the body only names files that exist in the committed branch; local sources (spec.md, plan.md, anything under `~/.mx/` or `.mx/`) feed the content but are never cited
3. Adds a CHANGELOG entry (and commits it) when the repo has a `CHANGELOG.md` — otherwise that checklist item is dropped from the body
4. Saves draft to `.mx/<name>/tmp/pr-draft-<timestamp>.md` in the main repository, also when run from a linked worktree (timestamp prevents collisions); a draft from the last 24h is offered for reuse first; if git does not ignore `.mx/` yet, first adds it to git's local exclude file (`git rev-parse --git-path info/exclude`, usually `.git/info/exclude`) — local only, no commit
5. Shows you the draft — you decide to proceed or edit first
6. Asks where to publish, with the platform of the `origin` remote as the default
7. For a platform: pushes the branch (never with force) and publishes against the resolved base branch — if that platform's CLI is missing it falls back to hand-off instead of switching platforms. Hand off and Skip push nothing
8. GitLab only: after the MR's own pipeline appears, cancels the still-active branch pipeline that the push created for the same commit, so the two do not run concurrently
9. Reports the URL, the base branch, and the commit count; it does not wait on CI
10. Leaves draft in `.mx/<name>/tmp/` — cleaned up by `/mx-flow finish`

## Platforms supported

| Platform | CLI used |
|----------|----------|
| GitHub | `gh pr create` |
| GitLab | `glab mr create` |
| Bitbucket | `bb pr create` — experimental: requires the `bb` CLI, and the target branch has to be confirmed in the web UI |
| Hand off | Shows draft, you push and open the PR yourself |
| Skip | Don't publish now — nothing is pushed |

## PR draft format

Defined in `references/pr-template.md` — edit it to match your team's conventions.

Default sections and their sources:

| Section | Source |
|---------|--------|
| Summary | Design spec — What and How |
| Related issues | Issue numbers found in the branch name, commit messages, or the open issue list on GitHub or GitLab (omitted if none; under an orchestrator, open-issue matches are listed in the run output instead of the body) |
| Motivation | Design spec — Why |
| Changes | Git log since branch start, grouped by commit type |
| Test plan | Completed tasks from plan.md when the feature has one; otherwise the tests in the diff and the commands run |
| Notes | Design spec — Out of scope / trade-offs (omitted if empty) |
| Checklist | Fixed required items, plus conditional items the skill selects from the commit types, the spec and the diff |

## Notes

- Run after verification passes — the branch does not need to be pushed yet (Step 5 pushes it when you publish to a platform)
- Customize `references/pr-template.md` to add checklists, issue references, screenshots, etc.
- CHANGELOG entry format lives in `references/changelog-convention.md` — backs the "CHANGELOG updated" checklist item
- Draft is never deleted on failure — you can recover and retry
- After merge: run `/mx-flow finish <name>` to clean up
