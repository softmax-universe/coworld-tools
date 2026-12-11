---
name: stacked-prs
description: Plan a series of stacked GitHub pull requests, or create the stack when explicitly asked.
---

# Stacked pull requests

Review the diff and propose the layers from bottom to top. Give each PR a title,
a short description and its intended base. Stop at the plan unless the user
explicitly requests submission.

1. Create the first branch from the default branch and each later branch from
   its parent in the same repository. Verify ancestry with
   `git merge-base --is-ancestor <parent> <child>` and review each isolated
   `git diff <parent>...<child>`.
2. Push the branches and open missing PRs with `gh pr create --draft --base <parent> --head <child>`.
   Check each live base, head SHA and draft state with `gh pr view`.
3. Check each PR's existing membership with
   `gh api "repos/{owner}/{repo}/stacks?pull_request=<number>"`.
   Use the [GitHub stacks API](https://docs.github.com/en/rest/pulls/stacks)
   to link unregistered PRs from bottom to top or extend the existing stack.
   Read back the stack and verify its shared number, order, default branch,
   head SHAs and draft states. Report any missing membership.
4. After a lower PR lands, confirm its merge commit is on the remote default
   branch. Rebase only the remaining changes, retarget the next PR with
   `gh pr edit --base` if needed, then recheck bases, diffs and membership.

Return the PR links in order. Marking PRs ready, approving and merging each
require separate authorization.
