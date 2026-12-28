### Opening a PR

Use only for an authorized pull request. Keep read-only, investigative and local-only tasks local.

**Worktree.** Choose the intended base branch. Give concurrent writers separate worktrees or output locations. Preserve unrelated changes and branch history. Never reset a shared or dirty checkout to make it match a remote.

**Commits.** Make small, ordered commits of the intended changes. Respect the repository workflow and any limits on amending or rebasing.

**PRs.** `/deslop` the diff before commit; apply the **unslop** skill to the PR description and commit bodies. Small PRs, 5 narrow over 1 fat; stack follow-ups, branch off main only for genuinely independent work. For stacked PRs, use whatever stacking tool your team uses; the principle is small, ordered slices with the stack visible to reviewers. `gh pr view <number>` before referencing PR status. Rebase on `main` before substantial stack work. No `## Summary` / `## Test plan` boilerplate on small PRs; commit bodies don't restate the subject. After opening, run Cursor's built-in **babysit** skill; push back when feedback drifts from intent.

A subagent that opens a PR runs `interrogate` and `/deslop`, returns the URL, and does NOT babysit. Return to the parent.
