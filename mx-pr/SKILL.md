---
name: mx-pr
description: >
  Deprecated: still works; joins mx-flow in the next major version.
  Draft a pull request from the feature spec and git log, then publish to
  GitHub or GitLab (Bitbucket experimental) — or hand off. Use when a feature
  branch is ready for PR, standalone or from mx-flow. Usage: /mx-pr [name]
author: Maxence Yang
github: https://github.com/maxence2997/mx-harness
source: https://github.com/maxence2997/mx-harness/tree/main/mx-pr
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Edit
  - Write
---

# mx-pr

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
/mx-pr <name>   ← draft PR for named feature
/mx-pr          ← name inferred as "Path resolution" describes, or asked
```

## Orchestrated mode

This skill has interactive pauses (Steps 2, 3 and 4). **When invoked from
an orchestrator that declares auto-proceed for its PR gate (e.g. mx-flow
GATE 4), the orchestrator's gate table overrides those pauses**: still
display everything you would have shown, but proceed without waiting —
pause only if you cannot determine how to proceed (no remote, ambiguous
platform, missing credentials, no feature name). "Cannot determine" means the command would
fail or target the wrong repo — not that you would like a second opinion.
If `git remote -v` names exactly one host, that is the platform; do not
ask. When invoked directly by the user, the pauses apply as written.

Step 5 publishes. That is the irreversible step: under auto-proceed,
publish without asking, but say what you are about to push and to which
base before you run it.

Because auto-proceed removes the human review of the draft, add one check
in its place: if a subagent tool (Agent/Task) is available, spawn a fresh
read-back agent on the draft before Step 5 — criteria: every factual claim
traces to spec.md or the git log; every referenced issue number exists;
the body names no local-only files (Step 2's committed-files-only rule).
Fix findings before pushing. If no subagent tool exists, re-check the
draft yourself against those criteria and label the result "self-checked,
single-context" in the output.

## Path resolution

Resolve the main repository before any file operation. Inside a linked
worktree, `.mx/` and the project name belong to the main repository, not
to the worktree directory; in a normal checkout the two are the same.

```bash
cd "$(git rev-parse --show-toplevel)"
MAIN_ROOT=$(cd "$(dirname "$(git rev-parse --git-common-dir)")" && pwd)
echo "main root: $MAIN_ROOT"
echo "project:   $(basename "$MAIN_ROOT")"
echo "checkout:  $(pwd)"
echo "branch:    $(git rev-parse --abbrev-ref HEAD)"
```

Later steps write the printed values out as `<main-root>` and `<project>`.

| Variable | Path | Used for |
|----------|------|----------|
| `GLOBAL_MX` | `~/.mx/<project>/<name>/` | Reading spec.md (permanent) |
| `LOCAL_MX` | `<main-root>/.mx/<name>/` | Reading plan.md; writing PR drafts to tmp/ (ephemeral) |

`<name>` is the argument. Without one, take the first that applies and say
which you used:

1. The checkout is a feature worktree — `<main-root>/.worktree/<name>/` or
   `<main-root>/.mx/<name>/worktree/` → that `<name>`.
2. The last segment of the branch name (`feat/login` → `login`), when
   `~/.mx/<project>/<it>/spec.md` or `<main-root>/.mx/<it>/plan.md` exists.
3. Otherwise ask the user, offering that last segment. A feature with no
   spec is fine — the name then only places the draft.

---

## Step 1 — Gather context

Read `GLOBAL_MX/spec.md` for the What/Why/How summary, and
`LOCAL_MX/plan.md` for the completed tasks behind the test plan. Either
may be missing; `references/pr-template.md` says what to use instead.

Resolve the base branch once — every later step uses this value (the log
below and the PR target in Step 5):

```bash
BASE_BRANCH=""
for cand in develop main; do
  if git rev-parse --verify --quiet "refs/remotes/origin/$cand" >/dev/null; then
    BASE_BRANCH="origin/$cand"; break
  elif git rev-parse --verify --quiet "refs/heads/$cand" >/dev/null; then
    BASE_BRANCH="$cand"; break
  fi
done
echo "base ref: ${BASE_BRANCH:-none found}"
```

The remote branch comes first because the platform compares the PR with
it: a local branch of the same name can hold unpushed commits or lag
behind, and the range below would then leave commits out or count extra
ones. A local branch is the fallback when the remote has no such branch.
Assign the ref you actually verified — `origin/<name>` for a remote
branch, never the bare name: when only the remote has the branch, the bare
name is not a valid object and every later command degrades to an empty
range in silence. If it prints `none found`, neither branch exists — ask
the user, do not guess.

If invoked from an orchestrator that already resolved a base branch (e.g.
mx-flow Phase 4.2), use that value instead.

Later commands write this value out, because each may run in a fresh
shell where `$BASE_BRANCH` is gone: `<base-ref>` below is the ref (e.g.
`origin/main`), `<base-branch>` the same name without `origin/`.

Read the commits and the diff summary since the branch left the base:

```bash
git log $(git merge-base HEAD <base-ref>)..HEAD --oneline
git diff $(git merge-base HEAD <base-ref>)..HEAD --stat
```

If `git merge-base HEAD <base-ref>` fails, or the log comes back
empty, stop and tell the user — never draft a PR from an empty commit
range.

Detect the platform from the host of `git remote get-url origin`: GitHub,
GitLab or Bitbucket. When a self-hosted name does not say which, it is the
one whose CLI lists that host under `gh auth status` / `glab auth status`.

Find related issues, in this order:
1. Branch name — any issue number (e.g. `fix/123-timeout` → `#123`)
2. Commit messages in the range — `#<number>`, `closes`, `fixes`,
   `resolves`
3. Open issues whose title matches the feature name, listed with the
   detected platform's CLI — `gh issue list --state open --limit 20` on
   GitHub, `glab issue list --per-page 20` on GitLab; skip this source on
   any other platform or when the CLI is missing or fails

If ambiguous, include all
candidates and let the user trim during review. Under Orchestrated mode
nobody reviews the draft, so only references found in the branch name or
commit messages go into the body; list title-keyword matches in the run
output as possibly related instead.

---

## Step 2 — Write draft to temp file

First look for a draft from an earlier run: a
`<main-root>/.mx/<name>/tmp/pr-draft-*.md` modified within the last 24h.
When one exists and the user invoked the skill, offer to reuse it instead
of regenerating — they may have edited it — and on yes go to Step 3 with
that file. Under Orchestrated mode write a new draft.

Read `references/pr-template.md` (located in the same directory as this
SKILL.md). It defines the PR sections, the source of each placeholder,
what to use when a source is missing, and the title rule.

Fill each placeholder using the context gathered in Step 1. Size each
section to what this change needs and keep to the sections the template
defines: the reader is a reviewer who wants what changed, why, and how it
was verified.

**Committed-files-only rule.** The published body is read by people who
can see only the repository — every file or path it names must exist in
the repo at the branch's HEAD (verifiable:
`git cat-file -e "HEAD:<path>"`). spec.md, plan.md, the draft file, and
anything under `~/.mx/` or `<main-root>/.mx/` are local-only: use them as
sources for the content, but never name them or their paths in the body.
For `{{test_plan}}` this means stating the verification itself (tests
added, commands run, results) rather than pointing at plan.md. The rule
covers text copied from the template as well as filled placeholders —
scan the assembled body once before Step 5 and strip any skill-local path
it carries in.

**CHANGELOG.** If the repo has one (`test -f CHANGELOG.md`), add an entry
following `references/changelog-convention.md` (same directory as this
SKILL.md) and commit it before Step 5. If the repo has no `CHANGELOG.md`,
drop the "CHANGELOG updated" checklist item from the body.

Before writing under `.mx/`, make sure git ignores it — otherwise the
draft shows up as an untracked file that a later commit can pick up. When
git does not ignore it yet, add `.mx/` to the clone's exclude file, which
is untracked, so the PR gains no commit:

```bash
cd <main-root>
git check-ignore -q .mx/ || echo '.mx/' >> "$(git rev-parse --git-path info/exclude)"
```

Write the filled template to
`<main-root>/.mx/<name>/tmp/pr-draft-<YYYYMMDD-HHmmss>.md` (current
timestamp, so repeated runs do not collide; create the directory if
needed). Later steps call this absolute path `<draft-path>`.

---

## Step 3 — Show draft and ask for review

Display the full draft inline, with `<draft-path>`.

When the user invoked the skill, wait for their choice: proceed to
Step 4, or edit first — they change the file at `<draft-path>` and run
/mx-pr again, where Step 2 picks the draft up. (Orchestrated mode:
continue with the draft as displayed — see "Orchestrated mode" above.)

---

## Step 4 — Select platform

Ask the user where to publish, with the platform detected in Step 1 as
the default:

```
Publish to:
  [1] GitHub      (gh pr create)
  [2] GitLab      (glab mr create)
  [3] Bitbucket   (experimental — requires bb CLI)
  [4] Hand off    (show draft path, you push and open the PR yourself)
  [5] Skip        (do nothing — branch stays local, come back later)
```

Wait for the user to choose. (Orchestrated mode: use the detected
platform and continue — see "Orchestrated mode" above.)

---

## Step 5 — Push and publish

**[4] Hand off and [5] Skip push nothing and call no platform CLI.** Hand
off: display the draft path and content for the user to use manually.
Skip: display the draft path. Either way go to Step 6.

For a platform, first check its CLI is present (`command -v gh`,
`command -v glab` or `command -v bb`). If it is missing, do not
substitute another platform — say which CLI was missing, still run the
push below so the branch is on the remote, then hand off as in [4].

Then put the branch on the remote:

```bash
git push -u origin "$(git rev-parse --abbrev-ref HEAD)"
```

Never force-push. A rejected push means the remote branch has commits this
one lacks — surface the error and stop; do not retry blindly.

Create the PR with the platform's command. The CLIs take a branch
**name** — `<base-branch>`, without any `origin/` prefix — and read the
body from `<draft-path>`; the `test -s` guard stops the command when that
file is missing or empty. `<title>` follows the title rule in
`references/pr-template.md`.

```bash
# GitHub
test -s <draft-path> && gh pr create --title "<title>" --body "$(cat <draft-path>)" --base <base-branch>
# GitLab
test -s <draft-path> && glab mr create --title "<title>" --description "$(cat <draft-path>)" --target-branch <base-branch>
# Bitbucket
test -s <draft-path> && bb pr create --title "<title>" --description "$(cat <draft-path>)"
```

Bitbucket: no verified CLI target-branch flag exists for `bb` — after
creating, confirm the PR targets `<base-branch>` and correct it in the web
UI if it does not.

### GitLab only — cancel the redundant push pipeline

GitLab evaluates a rule such as
`$CI_OPEN_MERGE_REQUESTS → when: never` when it *creates* a pipeline, not
when the pipeline runs. The push above always lands before the MR exists,
so GitLab creates a branch pipeline (`source=push`) first regardless of
that rule, and the MR pipeline (`source=merge_request_event`) that follows
once the MR exists duplicates it — the two then run concurrently for the
same commit and can fail from runner contention. The wait below is only
for the MR pipeline to be *created*, never for it to finish running —
this skill does not wait on CI (Step 6).

Run it only when `glab mr create` succeeded. This cleanup never fails the
skill — the MR already exists by this point, so report any problem here
and continue to Step 6. Without `jq` the block prints the manual check
and cancels nothing.

```bash
SHA=$(git rev-parse HEAD)
BRANCH=$(git rev-parse --abbrev-ref HEAD)

if ! command -v jq >/dev/null; then
  echo "jq not found — check and cancel the push pipeline manually: glab api \"projects/:id/pipelines?sha=$SHA&source=push\""
else
  # MR pipelines are created asynchronously — poll briefly for one to appear.
  MR_PIPELINE=""
  for i in 1 2 3 4 5 6; do
    MR_PIPELINE=$(glab api "projects/:id/pipelines?sha=$SHA&source=merge_request_event" | jq -c '.[0] // empty')
    [ -n "$MR_PIPELINE" ] && break
    [ "$i" -lt 6 ] && sleep 5
  done

  if [ -z "$MR_PIPELINE" ]; then
    echo "No MR pipeline found for $SHA after ~30s — nothing to cancel (this repo's CI may not produce MR pipelines; the push pipeline is the only CI and must keep running)."
  else
    PUSH_IDS=$(glab api "projects/:id/pipelines?sha=$SHA&ref=$BRANCH&source=push" \
      | jq -r '.[] | select(.status as $s | ["created","waiting_for_resource","preparing","pending","running","scheduled"] | index($s)) | .id')
    if [ -z "$PUSH_IDS" ]; then
      echo "MR pipeline found; no active push pipeline to cancel."
    else
      for id in $PUSH_IDS; do
        glab api -X POST "projects/:id/pipelines/$id/cancel" >/dev/null \
          && echo "Canceled redundant push pipeline $id" \
          || echo "Cancel failed for #$id — cancel it manually"
      done
    fi
  fi
fi
```

---

## Step 6 — Report

**Done** = the PR/MR URL is printed, its base branch is
`<base-branch>`, and the body contains no unfilled
`{{placeholder}}` and no path that fails `git cat-file -e "HEAD:<path>"`.
Do not wait on CI; if the platform CLI reports checks, name them and
stop — CI failures are the user's next action, not this skill's. For
[4] Hand off and [5] Skip there is no URL: done means the draft path
is printed and you have said what was and was not pushed.

```
PR created: <url>          ← if published
Base: <base branch>  ·  <N> commit(s)
Draft kept at: <draft-path>
GitLab pipeline cleanup: <canceled #<id>[, #<id>...] | cancel failed for #<id> — cancel it manually | none — <reason>>   ← GitLab only

Next: after merge, run /mx-flow finish <name> (will clean up .mx/<name>/tmp/)
```

The cleanup `<reason>` is one of: no MR pipeline appeared within the wait
window, no active push pipeline existed, or `jq` was unavailable.

Do not delete the draft file here. `/mx-flow finish` handles all
`.mx/<name>/tmp/` cleanup.
