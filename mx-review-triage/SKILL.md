---
name: mx-review-triage
description: >
  Triage review findings — from local mx-team-review reports or GitHub/GitLab PR
  comments — into fix / track / skip buckets by validity, severity (P0-P3), and
  cost, then execute approved decisions. Use after mx-team-review or when
  handling PR feedback before merge.
  Usage: /mx-review-triage [--source review | --source pr <id|url>]
author: Maxence Yang
github: https://github.com/maxence2997/mx-harness
source: https://github.com/maxence2997/mx-harness/tree/main/mx-review-triage
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Edit
  - Write
---

# mx-review-triage

## Auto-update

Unless another mx-* skill invoked this one, run
`bash "$HOME/.mx/.mx-harness-install.sh" --auto-update` before anything else,
if that file exists. It always exits 0 and prints nothing when there is no
news. Show the user anything it prints. If the output starts with
`mx-harness updated`, re-read this SKILL.md. Then continue with the skill; do
not run the command again during this skill run, even if it reported a failure.

## Trigger

```
/mx-review-triage                       ← auto-detect source
/mx-review-triage --source review       ← local mx-team-review report
/mx-review-triage --source pr <id|url>  ← GitHub / GitLab PR comments
```

## Orchestrated mode

An orchestrator that declares auto-proceed for its triage gate (e.g.
mx-flow GATE 3) changes only this:

- Step 1: it names the source; no auto-detect.
- Step 5: the `--source pr` approval is waived.
- Step 6: commits use `/mx-commit --auto`, and the test run is left to an
  orchestrator that runs the suite after triage (mx-flow does).

`--source review` never waits for approval of the table, orchestrated or
not; its Step 5 pause for a fix that leaves the reviewed diff or its cost
class applies in both.

**Hard gate**: with `--source pr`, the run reports the gate as passed
only when zero unresponded comments remain (Step 7).

---

## Step 1 — Determine source

### If `--source review`
Resolve the report directory with the rule `/mx-team-review` saves by:
`${CLAUDE_SKILL_DIR}/../mx-team-review/SKILL.md` Step 5, "Resolve the report
directory" (if that file is missing, ask the user for the report path). It
gives exactly one directory: the current branch's feature directory, or
this repository's fallback directory, which may hold a report made on
another branch — say which report you picked, with its timestamp. Use the
`review-*.md` in it with the latest modification time; never read a report
from any other directory. If it holds no report, report the error and stop.

### If `--source pr <id|url>`
Detect the platform from the repo's remote URL, then fetch every comment
with the calls in `references/platforms.md` (missing → say so and stop).

Filter out:
- Comments written by the current user, when the current user is the PR
  author (otherwise keep them and say the run is not by the author)
- Comments already replied to, as `references/platforms.md` defines it
- Bot-generated summary comments (e.g. Copilot review overview)

Individual line comments from bots MUST still be evaluated.

If the platform CLI is absent or its call fails for any reason (not installed, not
authenticated, network, 4xx/5xx), stop and report the exact error — never treat a
failed fetch as "no comments"; Step 7's gate cannot pass on an unread PR.
If the remote is neither GitHub nor GitLab, say so and ask the user for the comment
source.

If zero unresponded comments remain, report "No unresponded comments." and stop.

### If no argument (direct invocation only)

Auto-detect:
1. The report directory (resolved as under `--source review`) has a report modified within the last hour, and there is no open PR → use `--source review` and say so
2. Current branch has an open PR (`gh pr view` or `glab mr view` succeeds), and there is no such report → use `--source pr` and say so
3. Both available → ask user which source to use
4. Neither available → ask user

> When invoked by mx-flow, always use `--source review` directly — skip this step.

---

## Step 2 — Parse findings

For each finding, extract:
- **Location**: file and line (or `—` if not applicable)
- **Category**: `--source review` — the report's `[category]`, carried over
  unchanged; `--source pr` — one of bug, correctness, design, security,
  performance, style/nitpick, question, suggestion
- **Severity**: the finding's severity P0–P3, classified using `references/SEVERITY.md`,
  including its mapping from the report's 🔴 / 🟡 / 🔵 severities

---

## Step 3 — Triage each finding

Read the referenced code and assess every finding on three dimensions:

| Dimension | Evaluate |
|-----------|----------|
| **Validity** | Is the observation factually correct? Does it apply to the current code? |
| **Implementation cost** | Low (< 10 lines, single file) / Medium (multiple files, needs testing) / High (architectural, risky) |
| **Risk of not fixing** | What breaks or degrades if ignored? P0 items cannot be skipped. |

---

## Step 4 — Classify into action buckets

| Bucket | Criteria |
|--------|----------|
| **Fix now** | High risk + low/medium cost. P0 always here. Bug, security, correctness, data loss. |
| **Track** | Passes all three conditions of the Track test below. Add to `TODOS.md`. |
| **Skip** | Low risk + high cost, false positive, fails the Track test, a nitpick that is not trivial to fix (the P3 default in `references/SEVERITY.md`), or already handled elsewhere. |

**Track test** — a finding that is not fixed now goes to `TODOS.md` only when all
three hold; otherwise it is Skip. When unsure, Skip: every TODO is a standing
maintenance cost, and a list full of maybes hides the entries that matter.
1. **Necessary** — you can name the concrete consequence (what breaks or degrades,
   for whom) and a trigger that realistically occurs with this code's actual inputs,
   callers, and deployment. A theoretical edge case with no plausible trigger fails.
2. **Worth maintaining** — the eventual fix addresses that consequence directly and
   adds less complexity than the problem it removes. A new abstraction, config
   option, extension point, or generalization for needs nobody has stated fails.
3. **Deferral is justified** — the fix needs design or falls outside this change's
   scope. A cheap in-scope fix is not deferred: fix it now or skip it.

---

## Step 5 — Present report

With 1–2 findings, skip the table: state each finding, its bucket and severity in a
sentence, then proceed under the Step 5 approval rule for the active source.

Otherwise show the full triage table, sorted by bucket then severity, with these
eight columns:
`# | Bucket | Sev | File:Line | Comment (summary) | Cost | Risk | Recommended action`
(a rendered sample is in `references/EXAMPLES.md`).

Briefly explain any non-obvious triage decisions after the table.

Then, by source:
- `--source pr`: replies and pushes are public and not retractable, so a
  direct run asks once here and makes no change, push or reply before the
  user approves; that one approval covers the Fix-now and `TODOS.md`
  commits, their push to the PR branch, and every reply. Only an
  orchestrator that declares auto-proceed for its triage gate waives it.
- `--source review`: execute the "Fix now" bucket immediately after showing the
  table; pause only for items whose fix touches files outside the reviewed diff or
  exceeds the cost class you assigned.

---

## Step 6 — Execute approved decisions

Once the decisions for the active source are settled (bucket assignments adjusted as
needed):

Before writing replies, read `references/EXAMPLES.md` (located in the same directory
as this SKILL.md) for the reply templates and a worked triage table; if the file is
missing, use the bare formats below.

**Fix now** — make the code changes and run the project's test suite
after each fix, before any commit, so a failure belongs to one fix
(skipped as "Orchestrated mode" says). Runner:
`${CLAUDE_SKILL_DIR}/../mx-flow/references/worktree.md` 4.4; if that file
is missing: the Makefile's `check` or `test` target, else the package
manifest's test script, else the language's standard test command, else
ask. A fix that fails the suite is not committed, pushed or replied to:
undo only the edits you made for it, by reversing them by hand — never
`git restore`, `git checkout`, `git stash` or `git reset`, which would
also discard the user's uncommitted work — report it with the failing
output, and continue with the rest. Then:
- `--source review`: commit with `/mx-commit` (`--auto` when orchestrated)
- `--source pr`: commit each fix; once every Fix-now commit and the
  Track commit (if any) exist, push the branch once (plain `git push`, never force — if it is rejected, stop
  and report instead of replying), then reply on the PR/MR, placed as
  `references/platforms.md` says: `Fixed in {hash}. {what changed and why}`

**Track** — append the entry to `<repo root>/TODOS.md`, creating the file with a
`# TODOS` heading if it does not exist. Entry format:
`- [ ] <sev> <file:line> — <finding>; <consequence if left> (from review <date>)`
`<repo root>` is the checkout the fixes are made in
(`git rev-parse --show-toplevel` — inside a worktree, the worktree). Commit
`TODOS.md` as one commit, the way Fix now commits for the active source.
- `--source pr`: push as under Fix now — also when there is no Fix-now
  commit — then reply `Tracked in TODOS.md — {reason}`

**Skip (won't fix)**:
- `--source pr`: reply `Won't fix. {clear reasoning}`

**Skip (not applicable)**:
- `--source pr`: reply `Not applicable — {explanation}`

Duplicate or related findings may reference each other: `Same reasoning as #{N} above — {brief}`.

---

## Step 7 — Final check

- `--source review`: report findings resolved. If fixes were made, note which commits.
- `--source pr`: run the Step 1 fetch and filter again. Zero comments left
  passes the gate. Otherwise list each remaining comment with the reason
  it is unanswered (rejected push, failing fix, not approved) and say the
  gate has not passed. This is a hard gate before merge.
