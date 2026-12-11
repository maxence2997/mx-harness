# mx-harness findings log — dated lessons after the diagnosis

> Shipped with mx-harness. The append target for field lessons and
> environment truths (format and routing: `maintenance.md` §5). The
> 2026-07-07 diagnosis these lines refer to — Leaks, Focus risks, Error
> sources — is `diagnosis.md` in this directory. Newest entries last.

- `allowed-tools` frontmatter: verified against official docs 2026-07-07 —
  it is a **permission pre-grant, not a whitelist** (unlisted tools stay
  callable, with prompts). So mx-flow lacking Edit/Write was not a
  functional bug, but it meant permission interruptions mid-TDD; Edit/Write
  added where the procedure edits files. Related verified facts: the
  subagent tool is named `Agent` since Claude Code v2.1.63 (`Task` remains
  a valid alias); skill descriptions are truncated at 1,536 characters in
  the always-loaded listing (mx-flow's 1,200 bytes was near the cap);
  `${CLAUDE_SKILL_DIR}` is the documented substitution for the directory
  containing the running SKILL.md — the sibling-skill path convention in
  the rewritten files builds on it.
- mx-team-review dispatches reviewers at `model: "sonnet"` — reasonable,
  but with no escalation note for when the diff is high-risk; now routed
  to `model-dispatch.md`.
- README drift: minimal (verified by sweep 2026-07-07). Keep it that way
  via the three-places-sync rule in the repo CLAUDE.md.
- (2026-07-15) mx-flow's 5a-parallel batch execution was **removed**
  (observed slower than parent-serial: only model time overlaps, machine
  costs multiply, failure paths re-ran serially anyway — lesson in
  `model-dispatch.md` §2). `parallel-dispatch.md` no longer exists;
  the ~120-line 5a-parallel figure in `diagnosis.md` Leak 3 is a historical example
  from before the removal. Phase 3 was reframed the same day: scope
  analysis now runs inline in the parent and audits the plan's task
  split (ordering, granularity, overlap) instead of computing
  parallel-dispatch metadata.
- (2026-08-19, historical installer behavior; superseded 2026-09-11):
  `install.sh` fetched the remote main tarball and copied files through
  development skill symlinks into the repo working tree. Running it with
  unpushed commits reverted the working tree to remote main (recovered via
  `git checkout` — commits were unaffected). The former push-before-install
  workaround is superseded by the
  [installation contract](https://github.com/maxence2997/mx-harness#updates-and-migration):
  updates replace individual links without writing their checkout targets.
- (2026-09-06) Full-suite re-audit against Provencher's "Rethinking skills
  and prompts for GPT-6 Astra" (2026-09-04): 83 findings; report, data and
  raw agent reports at `~/.mx/mx-harness/skill-audit-2026-09-06/` on the
  owner's machine. Lessons: (1) undeclared pauses — mx-flow had 19
  "wait/ask" points with only 4 in its gate table; every pause outside the
  gate table is now evidence-gated or removed, and the pause inventory grep
  is part of the re-audit in `diagnosis.md`. (2) producer/consumer contracts drift
  silently — mx-status Stage 6 read a `PR:` line nobody wrote; reviewer
  severities (error/warning/suggestion) had no mapping to triage's P0–P3 —
  the mapping now lives in `mx-review-triage/references/SEVERITY.md`.
  (3) three executable defects hid in fenced bash (mx-pr base-branch
  resolution yielding an empty range; `git rebase --abort && git reset`
  short-circuit in content-check Pass 2; an unguarded `*.patch` glob) —
  fenced bash blocks are now syntax-checked by the re-audit script in `diagnosis.md`.
- (2026-09-07) Restructure for progressive disclosure: mx-flow/SKILL.md
  became a thin router (guards, gates, phase skeleton) with per-phase
  references (plan.md, worktree.md, tdd.md, verify.md, status.md,
  finish.md); Phase 3 scope analysis folded into Phase 2 as plan checks and
  scope.yaml removed; Phase 6.5 removed — the content check runs only in
  mx-pr, whose procedure was cut to goal + tree-invariant + rollback;
  mx-status folded into `/mx-flow status`; mx-brainstorm writes an ADR only
  when a real choice was made. Rationale: whole phases are executed once,
  so loading them on entry costs one Read and saves ~600 always-loaded
  lines; guards and gates stay in SKILL.md per Focus 2. Line counts:
  `maintenance.md` §6.
- (2026-09-11, installer review): Keep checkout targets separate from
  installed files while making installation and updates reach the same
  agent-visible copy. The initial rewrite left development links untouched,
  so those agents kept reading their checkout instead of the updated copy.
  The revised [installation contract](https://github.com/maxence2997/mx-harness#updates-and-migration)
  backs up individual links and repoints them; canonical links are copied
  into real files before updates. The review also found lost custom edits
  across multiple installations, an abandoned legacy XDG destination, and
  successful exit status after prune failures. The contract now covers
  reference conflicts, legacy migration, and retryable removal failures.
  ✅ Repoint an individual skill link after backing up the link itself.
  ❌ Write updated files through a skill or parent link into a checkout.
  Regression fixtures are run with the [installer checks](https://github.com/maxence2997/mx-harness#installer-checks).
- (2026-09-23) Prompt audit of the suite against Claude Opus 5.5 and
  Fable 5.1 (report, patches and evidence at
  `~/.mx/mx-harness/prompt-audit-2026-09-23/` on the owner's machine).
  Two executable defects: (1) the content-check rollback kept its
  pre-state in shell variables, which do not survive between Bash calls,
  so a pass that moved the tree could escape the invariant (reproduced:
  `git reset --hard ""` exits 128) — mx-pr now writes values that cross
  steps as `<placeholders>`, and the content check itself was removed at
  the user's decision: squash merges discard branch history, so reading
  every commit and force-pushing on every PR bought nothing, and it was
  the suite's most defect-prone procedure;
  (2) finish.md 8.1 (b) compared branch and base tips with a two-dot
  diff, which fails as soon as the base moves on after a squash-merge —
  it now asks `git merge-tree` whether merging the branch would change
  anything.
  ✅ Keep a value a later command needs in a file or ref, or print it and
  write it out literally. ❌ Set a shell variable in one fenced block and
  read it in the next.
- (2026-11-22, from PR #2) Three procedures failed in one PR run:
  (1) local `main` held an unpushed commit, so mx-pr's local-first base
  ref would have left `61719ac` out of the PR range — mx-pr and mx-flow
  4.2 now prefer `origin/<base>` (mx-flow also branches with `--no-track`);
  (2) mx-commit wrote a numbered body against this repo's `CLAUDE.md` —
  its Step 1 now lets a convention the repository documents win; (3) mx-pr
  wrote its draft under an unignored `.mx/` — mx-pr Step 2 and mx-flow
  Phase 0 now add `.mx/` to the clone's `info/exclude` (no commit, which
  would stay behind on the local base).
  ✅ Measure a PR against the remote base; follow the repository's own
  documented conventions. ❌ Trust a same-named local branch, or a skill
  default the repository contradicts.
- (2026-09-23, from a GitLab MR run, recorded 2026-12-11) mx-pr
  pushed the branch seconds before `glab mr create`, so GitLab started a
  branch pipeline and then an MR pipeline for the same commit; both ran on
  one runner and failed from contention. mx-pr now waits for the MR
  pipeline to be created and cancels the still-active push pipelines for that commit.
  ✅ After creating the MR, cancel the duplicate push pipeline for the same
  SHA. ❌ Assume a repo's "skip branch pipelines when an MR is open" rule
  covers a push made before the MR exists.
- (2026-12-11) Suite audit before the v1 minor release. Environment:
  the Agent tool gained an `effort` parameter and a fourth model name
  (`model-dispatch.md` §1). Paths: `basename` of `git rev-parse
  --show-toplevel` names the worktree, not the project, when a skill runs
  inside a linked worktree — skills now resolve the main checkout through
  `--git-common-dir`. Feature worktrees moved to `.worktree/<name>/`.
  ✅ Resolve project paths from the main checkout. ❌ Assume the current
  toplevel is the repository the feature belongs to.
- (2026-12-11, from the same audit) Rules decided with the owner after
  the audit: a task that changes no behaviour proves itself with the
  suite green before and after instead of a failing test; the retry
  ladder ends one way everywhere (two rounds a tier, four in total, then
  ask); review covers logic and security; operational-risk warnings are
  P1; mx-team-review no longer pauses after a direct run; triage runs the
  suite before committing a fix and undoes a failing fix by hand.
  ✅ State an ending once and point at it. ❌ Let three files each
  describe where escalation stops.
