---
name: mx-flow
description: >
  Full development workflow orchestrator: brainstorm → plan → worktree →
  convergent TDD/review loop → verify → PR. One human gate (spec approval);
  all other gates auto-proceed. Use when starting a feature or significant
  change, with or without an existing spec. Usage: /mx-flow <topic|name>; /mx-flow status [name];
  /mx-flow finish <name>.
author: Maxence Yang
github: https://github.com/maxence2997/mx-harness
source: https://github.com/maxence2997/mx-harness/tree/main/mx-flow
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Edit
  - Write
  - Agent
  - Task
---

# mx-flow

## Auto-update

Unless another mx-* skill invoked this one, run
`bash "$HOME/.mx/.mx-harness-install.sh" --auto-update` before anything else,
if that file exists. It always exits 0 and prints nothing when there is no
news. Show the user anything it prints. If the output starts with
`mx-harness updated`, re-read this SKILL.md. Then continue with the skill; do
not run the command again during this skill run, even if it reported a failure.

## Trigger

```
/mx-flow <topic|name>     ← full pipeline: idea to PR; a feature that already has a spec continues from it
/mx-flow status [name]    ← where every feature stands, next command
/mx-flow finish <name>    ← post-merge cleanup (Phase 8)
```

## Route

Pick the route before Phase 0 and state it in one line; the user may overrule it.

| Route | When | What changes |
|---|---|---|
| **Direct** | One obvious edit with no design choice — a rename, a constant, a one-file fix | Not this skill: say so and do it directly (/mx-commit for the commit, /mx-pr if it needs a PR) |
| **Lite** | The approach is obvious, about 3 tasks or fewer, and nothing touches a public API, data migration, concurrency or auth/security | Phases 1 and 5b are shortened — `references/routes.md` |
| **Full** | Everything else | The phases as written below |

Lite keeps every Non-negotiable and GATE 1.

## Non-negotiables

Violating any of these is a workflow failure. They bind every phase and
every sub-agent this skill dispatches.

1. **Worktree before any code edit** — before making any code change,
   verify the working directory is a git worktree
   (`git rev-parse --git-dir` contains `worktrees/`). If not, STOP and run
   Phase 4 first.
2. **Iron Law — no production code without a failing test first.** Code
   written before its test exists must be deleted and reimplemented after
   the test is in place. No exceptions for a task that adds or changes
   behaviour; a task that changes none (`refactor`, `doc`, `chore`,
   test-only) proves that instead: full suite green before and after.
3. **Never weaken a gate to get green** — no `--no-verify`, no lint
   suppressions to silence a finding, no deleting/skipping a failing test,
   no rewriting a RED test to match broken behavior, no relaxed assertions,
   no widened timeouts. A gate fighting you is a design signal: apply the
   wrong-direction rubric (doctrine below) — change approach or ask.
4. **Review before verify** — do not enter Phase 6 unless mx-team-review
   and mx-review-triage have run on the current branch diff at least once
   in this session. If unsure, check for a review report in
   `.mx/<name>/tmp/`.
5. **Retry budget** — the same task failing verification twice at one tier
   (regardless of approach) → stop retrying there and hand it one tier up
   with the full failure trail (what was tried, exact diffs, exact errors):
   mid executor → strongest executor → the parent inline. No tier above →
   present that trail to the user with concrete options. Never a third
   identical attempt; 4 failed rounds on one task in total → stop and ask.
   (Small tier: ONE attempt — counting rule: mx-doctrine model-dispatch §6.)

## Gates

mx-flow pauses at **one human gate** (spec approval). All other gates
auto-proceed — reports are still shown for visibility. Gates are review
opportunities, not "y/n continue" prompts.

| Gate | Behaviour |
|------|-----------|
| **GATE 1 — Spec** | **Human.** Show the spec (new draft or existing file); discuss and adjust until the user explicitly confirms. Do not proceed without approval. With the approval, state the default execution mode (inline / delegated) for Phase 5a; the user may switch at any time. |
| **GATE 2 — Task list** | Auto. After the plan checks, show the task list for visibility, then proceed immediately. |
| **GATE 3 — Triage** | Auto. Show the triage report, auto-approve all "fix" items, execute immediately. |
| **GATE 4 — PR** | Auto. Draft and publish the PR autonomously; show the draft for visibility. Pause only if the agent cannot determine how to proceed (no remote, ambiguous platform, missing credentials). |

The convergent-loop safety limit (3 iterations, Phase 5) always applies —
its escalation requires human input regardless.

**Orchestrated sub-skills:** mx-review-triage and mx-pr contain their own
approval pauses; this gate table overrides them at GATE 3/4, except that
triage still asks before a fix that leaves the reviewed diff or its cost class.
Each of them and mx-team-review carries an "Orchestrated mode" section; mx-commit is
orchestrated by passing `--auto` (no section needed); mx-brainstorm's only
pause is GATE 1, which stays human. (Invocation spelling per harness:
mx-doctrine model-dispatch §0.)

## Doctrine

Shared execution doctrine ships in the sibling `mx-doctrine` skill. Paths
resolve as `${CLAUDE_SKILL_DIR}/../mx-doctrine/references/<file>` — if a
file is missing (partial install), say so once and use the fallback noted
at each reference site.

- `model-dispatch.md` — model tiers for every sub-agent this flow spawns
  (§4 has a table of mx-flow's dispatch sites); escalation ladder (§6).
- `judgment-rubrics.md` — when done is done (§2), when to stop and ask
  (§3), wrong-direction signals (§4), quality floor (§5).
- `delegation-templates.md` — prompt shapes if you need an ad-hoc
  sub-agent beyond the ones this file specifies.

Fallback when mx-doctrine is absent: dispatch execution sub-agents at the
mid tier, decisions/reviews at the strongest available; apply
the Non-negotiables above literally.

## Path resolution

All phases use two base directories and one worktree path. Resolve them once at the start.

```bash
GIT_COMMON=$(git rev-parse --git-common-dir) || { echo "not a git repo"; exit 1; }
MAIN_ROOT=$(cd "$(dirname "$GIT_COMMON")" && pwd)
PROJECT=$(basename "$MAIN_ROOT")
```

`<repo-root>` below is MAIN_ROOT — the main checkout, also from inside the feature's
worktree. `not a git repo` → say so and stop (the status subcommand has its own rule).

| Variable | Path | Contains |
|----------|------|----------|
| `GLOBAL_MX` | `~/.mx/<project>/<name>/` | spec.md, adr.md (permanent) |
| `LOCAL_MX` | `<repo-root>/.mx/<name>/` | plan.md, tmp/ (ephemeral) |
| `WORKTREE` | `<repo-root>/.worktree/<name>/` | the feature's git worktree (ephemeral) |

- `~/.mx/<project>/ai-learning.md` is also in GLOBAL (project-level, not per-feature)
- Create directories as needed: `mkdir -p` for both GLOBAL_MX and LOCAL_MX (Phase 4 creates WORKTREE)
- A feature whose worktree already exists at `.mx/<name>/worktree/` keeps it there — use that directory as WORKTREE
- On Windows: `GLOBAL_MX` = `%USERPROFILE%\.mx\<project>\<name>\`

Each phase below is a skeleton — purpose, in/out, gate, guards; its procedure lives in `references/` and is read on entering the phase.

## Phase 0 — Initialize

1. Derive the feature name from the topic (kebab-case, ≤ 4 words).
   Example: `write-timeout-error-propagation`. A topic that is the name of
   an existing directory under `~/.mx/<project>/` is that feature.
2. Resolve GLOBAL_MX and LOCAL_MX per the path resolution section above and create both
3. **Keep `.mx/` out of git** — when git does not ignore it yet, add it to
   the clone's exclude file. That file is untracked, so no commit lands on
   the current branch, where it would stay unpushed and outside the
   feature's PR (Phase 4 branches from the remote base):
   ```bash
   cd <repo-root>
   git check-ignore -q .mx/ || echo '.mx/' >> "$(git rev-parse --git-path info/exclude)"
   ```
4. **Read relevant context** — the files the topic names, the code next
   to them, and any design docs or CLAUDE.md files that apply; enough that
   the clarifying questions are grounded in actual code
5. Announce clearly:

```
mx-flow started
Feature : <feature-name>
Route   : <lite | full>
Spec    : ~/.mx/<project>/<name>/spec.md (say which: written in Phase 1 / existing, confirmed at GATE 1)
Plan    : .mx/<name>/plan.md
Phase   : 1 — Brainstorm (Lite: short spec)
```

Do this before asking any questions.

## Phase 1 — Brainstorm

Read `references/routes.md` first when `GLOBAL_MX/spec.md` already exists
(written by /mx-brainstorm or an earlier run) or the route is Lite — in
both cases it replaces the brainstorm. A spec file on disk is never an
approval: GATE 1 still runs on it.

Otherwise run /mx-brainstorm with the following context:
- The feature name is `<name>` and GLOBAL_MX has already been created in Phase 0
- The topic is already provided — begin asking clarifying questions immediately, do not ask if the user wants to start

Follow mx-brainstorm's full procedure. It owns the spec and ADR output
(written to GLOBAL_MX). If mx-brainstorm is not installed, run GATE 1
yourself: propose the approaches that really differ (one is enough) with a recommendation, get an explicit approval, write
spec.md to GLOBAL_MX — do not skip the gate.

**GATE 1** (every route and entry path): Present the spec. Do not proceed until the user
approves in words that name approval — a question or a comment on the
content is not approval.

With the spec approval, state (do not ask) the Phase 5a execution mode — the default is
`inline`, the parent running the TDD cycle itself (both modes are defined in
`references/tdd.md`). Choose `delegated` instead when there is a tier gap: your main-loop
model sits above the strongest tier in your Agent tool's `model` enum (map by tier, not
by name — mx-doctrine model-dispatch §1). No Agent tool → inline, no choice to state. Say
it in one line and continue; the user can say "delegated" at any point and switch between
tasks (their instruction always wins). Record the mode for Phase 5a.

## Phase 2 — Plan

Decompose the approved spec into a concrete, ordered task list, then audit that list before any code is written.

- **In**: `GLOBAL_MX/spec.md` (approved at GATE 1) plus the existing code. **Out**: `LOCAL_MX/plan.md` — ordered tasks, one behaviour each, every one traceable to a sentence in the spec.
- Never skip the plan checks — they are the last cheap place to catch a bad task split. A vague or oversized task found here costs one plan edit; found in Phase 5 it costs TDD rounds against the retry budget.

**GATE 2**: after the plan checks, show the task list for visibility, then
proceed immediately. Announce: `Task list auto-approved.` The user may
still change the task list later: apply the change to plan.md and re-run
the plan checks. Lite route: check the list against the leaving conditions in `references/routes.md`.

Read `references/plan.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.

## Phase 4 — Worktree

Create an isolated git worktree for the feature branch: branch prefix from the plan's dominant
commit type, a verified base ref, dependencies installed, a detected test runner, green baseline.

- **In**: `LOCAL_MX/plan.md`. **Out**: branch + worktree at `.worktree/<name>/`, `Branch:` and `Base:` lines in plan.md, the runner command, the baseline count.
- The base ref (4.2) and the runner detection (4.4) resolved here are **canonical** — Phases 5b, 6 and 7 and mx-pr reuse both instead of re-deriving them.
- **If baseline fails:** report the failures and ask the user whether to proceed or investigate first. Do not proceed silently with a failing baseline.

Read `references/worktree.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.

## Phase 5a — TDD cycle (per task, strictly serial)

Execute the plan one task at a time, in plan order, in the execution mode chosen at
GATE 1 (no recorded choice → inline). Either mode is **strictly serial — one task in
flight, ever**; no parallel dispatch (why: mx-doctrine model-dispatch §2). The
user may switch modes between tasks; their instruction always wins. All rules in this
phase bind whoever types — parent or executor; Non-negotiables 1–3 govern every cycle.

**Exit condition checklist** — Before marking the task done, verify all seven conditions
(a no-behaviour task replaces the first two with "suite green before the change"):

```
□ RED observed: test failure was seen with actual output (not assumed)
□ GREEN confirmed: test passes after implementation
□ Full suite clean: no new failures introduced by this change
□ Deterministic test: the new test touches no real clock (no sleep, timer, timeout or polling) and no machine state; fixed instants / fake clock only
□ Comment policy: no WHAT-comments, no vague pronouns, magic numbers/workarounds explain WHY, every comment ≤3 lines
□ Plan updated: task marked [x] in .mx/<name>/plan.md
□ Committed: /mx-commit --auto completed for this task
```

If any item is unchecked, do not advance to the next task. After each task completes, take
the next `[ ]` task in plan order. Exit to 5b when all tasks are done or a milestone is reached.

Read `references/tdd.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.

## Phase 5b — Review (at milestone)

Run /mx-team-review on the diff since the branch was created, using the base branch
resolved in Phase 4.2, then /mx-review-triage with `--source review` (no auto-detect).
Lite route: one single-pass review round, per `references/routes.md`.

If either review skill is missing, say so once and satisfy Non-negotiable
4 with a single self-review of the branch diff labelled `single-context,
no team review` (per mx-doctrine model-dispatch §5); do not silently skip
Phase 5b, and do not treat the missing skill as permission to skip
Phase 6.

**GATE 3**: Show the triage summary, auto-approve all "fix" items, execute immediately
(commits go through `/mx-commit --auto`). "Track" items are written to TODOS.md in the
worktree and committed by mx-review-triage, "Skip" items noted in the report — both
without pausing. Announce:
`Triage auto-approved — executing <N> fixes.`

**Loop safety limit** — the convergent loop has a maximum of **3 iterations** (one
iteration = one full tdd → review → triage cycle). At 3 iterations without converging to
clean, do not continue automatically: show the escalation block from `references/tdd.md`
and wait for the user to choose.

Read `references/tdd.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.

## Phase 6 — Verify and commit

Final verification gate. No partial checks accepted.

- **In**: the runner from Phase 4.4 and `LOCAL_MX/plan.md`. **Out**: the full suite green with the count stated, every task `[x]`.
- A failing test or an open task sends you back to Phase 5a without asking; the reference names the two cases that stop for the user instead.

Read `references/verify.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.

## Phase 7 — PR

Run /mx-pr <name> from the feature worktree (if the mx-pr skill is not installed, tell the user the flow
ends here and hand them the branch name and base branch — do not improvise
a PR).

**GATE 4** applies: auto-proceed — draft the PR and publish directly. Show the draft for
visibility but do not wait for confirmation (mx-pr's "Orchestrated mode" section defers
to this gate). Only pause and ask the user if:
- No git remote is configured
- Multiple remotes exist and the target is ambiguous
- Platform credentials are missing or authentication fails
- Any other situation where the agent cannot determine the correct action

When mx-pr published, announce `PR auto-published.` and append its
`PR created: <url>` to `LOCAL_MX/plan.md` as a line `PR: <url>`. When it
handed off, append `PR: handed off` instead and say so. The status
subcommand reads that line to reach its PR stage.

Before announcing completion, report against mx-doctrine judgment-rubrics §2: restate
each spec acceptance criterion with its evidence, list every path created, and give an
explicit `Not done` section. Fallback if mx-doctrine is absent: tests + plan + PR URL +
what was deferred.

After /mx-pr completes (published or skipped), announce:

```
mx-flow complete.
After merge: /mx-flow finish <name>
```

## Phase 8 — Finish (post-merge cleanup)

Triggered by `/mx-flow finish <name>`, independently from the main pipeline. Summary:
establish merge evidence without asking (PR/MR state, or a
`git merge-tree` check that merging the branch changes nothing) → delete `plan.md`, preserve the spec and ADR under
`~/.mx/<project>/<name>/`, delete `.mx/<name>/tmp/` → `git worktree remove` on WORKTREE (never
`--force` automatically) → `git branch -d`, escalating to `-D` on the expected
squash-merge refusal once that evidence holds → record `finished` → summary. Still ask before `-D` when the
branch carries content the base does not have or has unpushed commits, and never force
past a dirty worktree.

Read `references/finish.md` and follow it in full. If the file is missing, say so and follow this summary literally.

## Status — `/mx-flow status [name]`

Report which mx-flow stage each feature in this project is at, its task progress, and the
next command to run; detect broken states and give recovery instructions. No argument →
every feature under `~/.mx/<project>/` and `<repo-root>/.mx/`; `<name>` → that one. The
output is a status block; **this subcommand modifies no file — read-only**. It reports
and stops: it never runs a phase on the user's behalf.

Read `references/status.md` and follow it. If the file is missing, say so and stop — do not improvise the phase.
