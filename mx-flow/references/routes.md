# Entering without a brainstorm (mx-flow)

> Read in Phase 1 when a spec already exists or SKILL.md's Route table
> picked Lite. Every Non-negotiable and GATE 1 apply as written in
> SKILL.md; only what this file names differs.

## Existing spec

`GLOBAL_MX/spec.md` is already there — do not brainstorm again:

- `LOCAL_MX/plan.md` also exists → the feature is past planning: show `/mx-flow status <name>`'s next action and stop.
- The user did not pass that exact name, or status classifies the feature Done (archived) → say which feature matched and ask: continue it, or start a new one under another name. Never overwrite another feature's spec.
- Otherwise display the spec in full and run GATE 1 on it. A file on disk is not an approval.
- A requested change → edit `spec.md`, re-display, ask again. A change of approach → run /mx-brainstorm (Phase 1 as written in SKILL.md).
- Approved → Phase 2. No `adr.md` and the spec weighs two or more approaches → apply mx-brainstorm Step 5 first.

## Lite route — Phase 1: short spec, no brainstorm

(A spec that already exists: the section above applies instead.)

Do not run /mx-brainstorm. Write `GLOBAL_MX/spec.md` yourself in
mx-brainstorm's four sections — What / Why / How / Out of scope — a few
lines each, with every assumption you took stated in How. Then run GATE 1
on it exactly as SKILL.md describes. No ADR: a lite feature has no real
choice to record.

When Phase 2 writes plan.md, add a line `Route: lite` under its
`> Design spec:` line, so a resumed session knows the route.

## Lite route — Phase 5b: one review round

Run /mx-team-review and ask for its single-pass path, whatever the diff
size, then /mx-review-triage with `--source review`. GATE 3 applies. After
the fixes, run the full suite and go to Phase 6 — no second review round.

## Lite route — leaving it

Say so in one line, delete the plan's `Route: lite` line and continue as
Full from the current phase when any of these turns up (the user chose
Lite themselves → say which one turned up and ask instead):

- writing the spec shows a real choice between approaches → run
  /mx-brainstorm for it (Phase 1 as written in SKILL.md);
- the plan needs more than about 3 tasks, or a task touches a public API,
  data migration, concurrency or auth/security;
- triage fixed a P0 finding, or a P1 finding the report marked 🔴 error →
  run the full Phase 5b loop on the
  result; the lite round counts as its first iteration.
