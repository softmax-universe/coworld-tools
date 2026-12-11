---
name: check-ci
description: Check GitHub CI for a pull request or branch and summarize failures with links to logs.
---

# Check CI

- Use `gh pr view --json number,url,headRefOid` for the current branch or pass
  the requested PR or branch. Check that head with `gh pr checks <number>`.
- If the branch has no PR, use `gh run list --branch <branch> --commit <sha>`
  for its latest pushed commit. Report missing or pending checks separately.
- Link failing jobs and summarize the relevant errors. For GitHub Actions,
  use `gh run view <run-id> --log-failed`. Recheck the head before reporting.
- Propose fixes or start triage only when asked.
