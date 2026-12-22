---
name: ship-change
description: Take a code change from branch to green pull request. Use only when I ask to ship it.
---

Invoking this authorizes commits, pushing the feature branch and opening a PR. Never merge.

## Branch name

`<type>/<jira-id>-short-description`, for example `feat/idl-1234-short-description`.

* `<type>` is a conventional commit type (feat, fix, refactor, test, chore, docs, ci).
* `<jira-id>` is the lowercase Jira key. If you don't know it, ask. Don't invent one.

## Steps

1. Branch from the latest default branch of origin, using the branch name above. In a worktree, check its base first and create the branch there.
2. For behavior changes, write a failing test first.
3. Run the relevant tests until they pass.
4. Have one fresh read-only subagent review the diff against the default branch. Fix bugs that would break behavior, lose data or weaken security.
5. Commit, push and open a PR using the repo's template, if it has one.
6. Wait for CI and fix failures your change caused. Stop and tell me if the same check fails twice.
