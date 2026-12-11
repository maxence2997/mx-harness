# Severity Definitions

Customize these definitions to match your team's priorities.

P-levels here are a finding's severity, independent of the rule-area level its rule has in mx-team-review's `principles.md`.

| Level | Name | Criteria | Action |
|-------|------|----------|--------|
| **P0** | Must fix | Bug, security vulnerability, data loss risk, silent error | Always "Fix now" — cannot be skipped or deferred |
| **P1** | Should fix | Correctness issue, design flaw, missing error handling, race condition, operational risk (missing or insufficient logging or metrics, missing timeout, resource leak) | Default "Fix now" if cost is low; "Track" if it needs design and passes the Track test (SKILL.md Step 4), otherwise "Skip" |
| **P2** | Nice to have | Style improvement, better naming, minor enhancement, readability | Default "Skip"; "Track" only if it passes the Track test (SKILL.md Step 4) |
| **P3** | Optional | Personal preference, nitpick, cosmetic, formatting | Default "Skip" unless trivial to fix |

## Mapping from mx-team-review report severities

🔴 error → P0 if the finding is a bug, security issue, data loss, or a silently
swallowed error, otherwise P1. 🟡 warning → P1 if it concerns correctness, missing
error handling or operational risk (the P1 row's list), otherwise P2 — style, naming
and comment warnings are P2. 🔵 suggestion → P2 if it changes behaviour or structure,
otherwise P3. Triage refines within the band, never outside it.

| Report category | 🔴 error | 🟡 warning |
|---|---|---|
| `logic`, `security` | P0 | P1 |
| `docs` | P1 | P2 |
| `testing` — a test that depends on the real clock or machine state | P1; P0 when it hides a race | P2 |
