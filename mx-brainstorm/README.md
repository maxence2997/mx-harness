# mx-brainstorm

Turn a rough idea into an approved design spec before any code is written.

Asks its clarifying questions in one batch — each with a proposed default — presents the approaches that really differ with a recommendation, and saves the agreed design spec to `~/.mx/<project>/<name>/spec.md`. Records an ADR with the options and rationale when there was a real choice to record; otherwise the decision stays in the spec. Nothing gets built until the design spec is approved.

## Usage

```
/mx-brainstorm <topic>
/mx-brainstorm
```

## Output

`~/.mx/<project>/<name>/spec.md` — a design spec with four sections:

- **What** — what is being built or changed
- **Why** — the problem it solves
- **How** — the chosen approach, design decisions, and the assumptions taken for open details
- **Out of scope** — what this change explicitly does not cover

`~/.mx/<project>/<name>/adr.md` — the decision rationale and rejected alternatives. Written without asking, but only when the brainstorm weighed two or more viable approaches and the chosen one was not the obvious default; a single-obvious-approach brainstorm records the decision in the spec's How section and says so.

Whichever files are written have lasting value after implementation is done.

## Notes

- Only questions that can change the approach are asked, as one numbered batch, one line each with a proposed default; answer any subset — unanswered items take the stated default. Details are not asked: they are recorded in the spec as assumptions for you to review at approval
- One reasonable approach is presented as one; two or three are listed only when they really differ. A recommendation always follows — the smallest approach that solves the problem — and you decide
- Bows out when the change is too small for a spec to add anything beyond the diff
- Hard gate: no code is written until the user approves the design spec — approval means saying so, in words; silence or a comment on the content is not approval
- Creates `~/.mx/<project>/<name>/` for permanent spec storage (and the ADR, when one is written)
- Hand-off: after approval, use `/mx-flow <name>` — it confirms the spec with you, then plans and builds
