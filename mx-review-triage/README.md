# mx-review-triage

Triage review findings and decide what to fix, track, or skip.

Works with two sources:
- **Local review** — output from `/mx-team-review` (use after a local code review)
- **PR comments** — unresponded comments on a GitHub or GitLab PR/MR

The triage logic is identical for both sources: assess validity, severity, and cost, then classify into fix / track / skip buckets and show the triage report.

## Usage

```
/mx-review-triage                       # auto-detect source
/mx-review-triage --source review       # local mx-team-review report
/mx-review-triage --source pr 42        # GitHub/GitLab PR by number
/mx-review-triage --source pr <url>     # PR by URL
```

## Action buckets

| Bucket | When |
|--------|------|
| **Fix now** | P0 always; high risk + low/medium cost |
| **Track** | Deferred only when necessary (a concrete consequence with a realistic trigger), worth maintaining (no speculative abstraction), and not a cheap in-scope fix; added to `TODOS.md` with its consequence, and committed |
| **Skip** | Low risk, false positive, unlikely edge case, over-engineered fix, or a nitpick that is not trivial to fix — when unsure between Track and Skip, Skip |

## Severity levels

Finding severity P0–P3 is defined in `references/SEVERITY.md` (operational-risk warnings — logging, metrics, timeouts, resource leaks — are P1; `logic` and `security` errors are P0), along with the mapping from mx-team-review's 🔴 / 🟡 / 🔵 report severities — customize both to match your team's priorities.

Reply templates and a worked triage table live in `references/EXAMPLES.md`, read before any PR reply is written.

## Notes

- `--source pr`: never makes code changes, pushes, or posts PR replies without user approval — one approval of the triage table covers all three, and fixes and the `TODOS.md` commit are pushed before the replies that cite them. Only an orchestrator that declares auto-proceed for its triage gate waives the approval
- Fixes are committed only after the project's test suite passes; a fix that fails it is reported, not committed, pushed or announced (under mx-flow, mx-flow runs the suite after triage instead)
- `--source review`: shows the triage table, then executes the "Fix now" bucket immediately; pauses only for fixes that reach outside the reviewed diff or exceed the assigned cost class
- `--source pr` mode: zero unaddressed comments is a hard gate before merge — checked by fetching the comments again; the platform calls and what counts as replied are in `references/platforms.md`
- Auto-detect only runs when invoked directly: it uses the one source it finds and says which, and asks when it finds both or neither — mx-flow always uses `--source review`
- Supports both GitHub (`gh`) and GitLab (`glab`) — authenticate before use
