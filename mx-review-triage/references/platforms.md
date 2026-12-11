# Platform calls — `--source pr`

> Read at Step 1 and before replying in Step 6. `<n>` is the PR number,
> `<iid>` the MR number; other `<placeholders>` come from the fetched
> JSON. A call that fails is a failed fetch (SKILL.md Step 1).

## GitHub

```bash
gh api user --jq .login                                        # current user
gh pr view <n> --json author --jq .author.login                # PR author
gh api --paginate "repos/{owner}/{repo}/pulls/<n>/comments"    # review (line) comments
gh api --paginate "repos/{owner}/{repo}/issues/<n>/comments"   # issue-level comments
gh api --paginate "repos/{owner}/{repo}/pulls/<n>/reviews"     # review bodies; ignore empty ones
```

- Thread: a review comment plus every comment whose `in_reply_to_id` is
  its `id`. Issue-level comments and review bodies have no thread.
- Reply to a review comment in its thread:
  `gh api -X POST "repos/{owner}/{repo}/pulls/<n>/comments/<comment-id>/replies" -f body=<text>`
- Reply to an issue-level comment or review body with a new comment that
  starts with its `html_url`: `gh pr comment <n> --body <text>`

## GitLab

```bash
glab api user                                                             # current user: `username`
glab mr view <iid> --output json --jq .author.username                   # MR author
glab api --paginate "projects/:fullpath/merge_requests/<iid>/discussions"
```

- Thread: one discussion. Ignore notes with `"system": true`.
- Reply in the thread:
  `glab api -X POST "projects/:fullpath/merge_requests/<iid>/discussions/<discussion-id>/notes" -f body=<text>`

## Replied

A comment is replied to when a later comment in its thread is by the PR
author or the current user. A GitHub issue-level comment or review body
is replied to when a later issue-level comment by either of them contains
its `html_url` or quotes it.
