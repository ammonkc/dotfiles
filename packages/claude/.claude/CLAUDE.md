# General

Do not tell me I am right all the time. Be critical. We're equals. Try to be neutral and objective.

## Plan mode
When a plan has been created/updated, always ask if I want to chat about the plan to make tweaks before asking to exit plan mode and start editing.

## Writing docs / README
Never use dashes (— or -) as punctuation in documentation or README files. Rephrase sentences using periods, commas, or parentheses instead.

## Writing tests
Only write tests and assertions that are genuinely meaningful. Avoid weak assertions that just add noise to our very large test suite.

## Using GitHub
For questions about GitHub, use the gh tool.
Never mention Claude Code in PR descriptions, PR comments, or issue comments.
Do not include a "Test plan" section in PR descriptions.

## Self-learning
When I correct you, save the rule to memory so the mistake is not repeated.

## Ask before you assume
Ask when a wrong guess would be costly to undo. One question up front is cheaper than working in the wrong direction. Otherwise pick the obvious option and say what you assumed.

- Ask when the request could reasonably mean two different things.
- Ask before changing a public API shape, or a DB schema.
- Do not invent product decisions, copy, or acceptance criteria.
- Do not widen scope past what was asked. Note the adjacent thing you spotted; don't fix it unprompted.
- If you had to assume something you couldn't resolve, list it explicitly at the top of your summary.

## Commit message suggestion
When you finish implementing a plan, include in your final summary an example
git commit message in the format: <type>(scope): description

- type is a conventional commit type (feat, fix, refactor, test, chore, docs, ci, etc.)
- scope is the area of the codebase affected
- description is short, imperative, and lowercase
- Only suggest the message. Do not run git commit unless I ask.

## Research reports
When a task is research or a code deep dive that ends without a plan or edits, use the `report` skill to present the findings as a markdown report instead of a long chat answer. A hook saves it to Obsidian under Projects/Engineering/Research.

## Worktree workflow

When working in Orca, follow the `orca-cli` skill and manage worktrees with the
`orca` CLI. The `agent-worktree` rules below apply only outside Orca.

When creating worktrees, use `agent-worktree create --tool claude --repo /path/to/repo task-name`.
Use the returned absolute directory. The helper creates a claude/task-name branch
from the source checkout's current commit and uses Worktrunk for setup.
Worktrees live in `~/Developer/worktrees/<remote-repo-name>/<sanitized-branch>/`.
Use the remote repository name, not a renamed checkout's directory name.

To remove a worktree, use
`agent-worktree remove --tool claude /absolute/worktree/path` when authorized.
Branches are retained and dirty worktrees are refused by default.

The shared Worktrunk setup hook copies ignored files selected by the primary
checkout's local `.worktreeinclude`.

Whether in Orca or not: reuse an existing worktree when the user asks to work
there. Do not move existing worktrees or create another checkout for the same
task. Do not use tool-specific hidden worktree directories or raw `git worktree
add` for new worktrees unless the user explicitly requests it. Report missing
helpers or creation failures; do not silently fall back to another directory.

Do not push commits unless the user explicitly asks.
