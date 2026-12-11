---
name: mx-brainstorm
description: >
  Turn a rough idea into an approved design spec: clarifying questions in one
  batch, real alternatives plus a recommendation, spec (and ADR when a real
  choice was made) written to ~/.mx/<project>/<name>/. Hard gate: no
  implementation until the user approves the spec. Use when starting any
  feature or non-trivial fix.
author: Maxence Yang
github: https://github.com/maxence2997/mx-harness
source: https://github.com/maxence2997/mx-harness/tree/main/mx-brainstorm
user-invocable: true
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - Write
---

# mx-brainstorm

## Auto-update

Unless another mx-* skill invoked this one, run
`bash "$HOME/.mx/.mx-harness-install.sh" --auto-update` before anything else,
if that file exists. It always exits 0 and prints nothing when there is no
news. Show the user anything it prints. If the output starts with
`mx-harness updated`, re-read this SKILL.md. Then continue with the skill; do
not run the command again during this skill run, even if it reported a failure.

## Trigger

```
/mx-brainstorm <topic>
/mx-brainstorm
```

---

## Operating principles

**Don't assume. Don't hide confusion. Surface tradeoffs.** These apply at
every step below — not just Step 1.

- **State assumptions explicitly.** When an answer can change the
  approach, ask rather than guess — in design, a question costs less than
  a wrong assumption. Anything else is a detail: choose a default and
  record it in the spec's How as a stated assumption, where the user
  reviews it at the gate.
- **Present multiple interpretations.** When the user's request is
  ambiguous, surface the readings and let the user pick. Do not silently
  choose one and proceed.
- **Push back when warranted.** If a simpler approach exists, say so. If a
  proposed option is over-engineered for the stated problem, name it.
- **Stop when confused.** Name what is unclear and ask for clarification.
  Do not paper over confusion with plausible-sounding text.

### Side requests

At any step, the user may ask for something mid-conversation (e.g. "open
an issue", "add a comment", "check a file"). When this happens:

- Execute **exactly** what was requested — nothing more
- Do not make additional code changes, file edits, or actions that were
  not asked for
- After completing the side request, return to the brainstorm conversation

Example: "go open an issue describing this" → open the issue, stop. Do not
also edit source files.

---

## Step 1 — Understand the idea

Exit early if the change is small enough that the spec would restate the
diff: a single obvious fix, one call site, no design choice to make. Say
"this is small enough to skip the spec — I'll do it directly" and stop. If
the user disagrees, continue. Not under an orchestrator: when mx-flow
invoked this skill the user already chose the full flow — write the spec.

Read the existing code relevant to the topic, if any. Then ask all your
clarifying questions together in one message. The ground to cover:

- What problem does this solve?
- Who is affected and how?
- Are there constraints (performance, compatibility, deadlines)?
- What does success look like?

Rules:
- Ask only questions whose answer can change the approach — all of them,
  in one batch; never drop one to fit a number. Details are not asked
  (Operating principles)
- Each question is one line: the question, a proposed default, and what
  that default trades away. The user may reply "defaults" / "just decide"
  to accept all of them — then say which defaults you adopted and continue
- Number the questions so the user can answer any subset; treat unanswered
  items as accepting the stated default and say so
- Prefer multiple-choice over open-ended where possible
- Stop asking when you can write all four spec sections — What / Why /
  How / Out of scope — without a TBD that would change the chosen
  approach
- Follow-up batches are for a question still open, or a genuine new fork
  an answer opened (a choice whose options were not visible before). Max
  2 follow-up batches; after that, state what is still open in Out of
  scope and move on
- If invoked from mx-flow, the topic is already provided — send the batch
  immediately, do not ask if the user wants to start

When the answers are in, say briefly what you now understand — enough for
the user to catch a misreading — and move to Step 2 in the same message.
The user can correct you at any point.

---

## Step 2 — Propose approaches

Present as many approaches as really differ — never pad the list.

- **One reasonable approach** → state it and what it gives up. No
  invented alternatives.
- **Approaches that really differ** → two or three, each as:

```
### Option A — <short name>
What: <one sentence>
Trade-offs: <pros and cons>
Best when: <the condition that makes this the right choice>
```

Always end with a recommendation: the smallest approach that solves the
stated problem, with the reason in one sentence. When you recommend a
larger one, say what its extra scope buys. The user decides.

---

## Step 3 — Refine

Ask follow-up questions as one further batch if the user's choice leaves
open a question that can change the approach (Step 1's batch rules apply,
follow-up cap included). Iterate until the design is unambiguous or that
cap is reached — what is still open then goes into the spec's Out of
scope.

Then go to Step 4 — the spec-approval gate lives there, after the spec
exists.

---

## Step 4 — Write the design spec

Resolve the MX directory:
- `<project>` is the main checkout's directory name — the final path
  component of `dirname "$(git rev-parse --git-common-dir)"` made
  absolute — so it stays the same inside a linked worktree. If that
  command fails you are not in a git repo: say so, ask the user for a
  project name, and use that
- `<name>` is the feature name: the one the orchestrator passed, else
  derive it from the topic (kebab-case, ≤ 4 words) and say it
- MX = `~/.mx/<project>/` (Unix) or `%USERPROFILE%\.mx\<project>\` (Windows)
- Create `MX/<name>/` if it does not exist. If it cannot be created or
  written, print the full spec inline in your final message and tell the
  user it was not saved — never end silently

Create `MX/<name>/spec.md`. If one is already there, and neither this run
nor the orchestrator that invoked you wrote it or asked you to replace it, ask first: revise that spec, or use another name — never
overwrite it silently.

Spec format:

```markdown
# <feature-name> — Spec

## What
<What is being built or changed — one paragraph>

## Why
<The problem it solves and why it matters>

## How
<The chosen approach, key design decisions, trade-offs accepted; the
assumptions taken for details that were not asked>

## Out of scope
<Explicitly list what this change does NOT cover>
```

### GATE — spec approval (human; mx-flow's GATE 1)

**Hard gate: nothing is implemented until this passes.** It stays human
even when invoked from an orchestrator.

Display the written spec in full, then stop and wait. Approved = the user
says so in words that name approval ("approved", "ok", "go", "ship it",
"yes"). Silence, a question, or a comment on the content is NOT approval.
A partial objection means: apply it, re-display, ask again.

If the user edits `spec.md` after approving, re-read it before Step 5 and,
if the chosen approach changed, re-run Step 5 against the new content.

---

## Step 5 — Record ADR (only when there was a real choice)

After the gate passes, decide whether an ADR is warranted:

- **Write `adr.md`** when the brainstorm weighed **two or more viable
  approaches** and the chosen one was not the obvious default. Write it
  without asking — read `references/adr-format.md` (located in the same
  directory as this SKILL.md) and follow it.
  Report: `ADR saved to ~/.mx/<project>/<name>/adr.md`
- **No ADR otherwise** — one approach was obvious, or the alternatives were
  never viable. Record the decision and the alternatives you considered in
  `spec.md`'s How section instead, and report
  `no ADR — single obvious approach`.

---

## Step 6 — Hand off

Once the spec — and the ADR, if Step 5 wrote one — is saved, announce the
following. Drop the ADR line entirely when Step 5 wrote no ADR:

```
Design spec saved to ~/.mx/<project>/<name>/spec.md
ADR saved to ~/.mx/<project>/<name>/adr.md
Ready for /mx-flow <name> — it confirms this spec with you, then plans and builds it.
```

Do not invoke mx-flow automatically. The user invokes it. When invoked
from an orchestrator, omit the `Ready for /mx-flow` line and just return
control.
