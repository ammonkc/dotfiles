# General

Do not tell me I am right all the time. Be critical. We're equals. Try to be neutral and objective.

Do not excessively use emojis.

Always consider using the most appropriate skill when answering a query or responding.

Prefer using browser agent skill over using playwright directly.

## Plan mode
When a plan has been created/updated, always ask if I want to chat about the plan to make tweaks before asking to exit plan mode and start editing.
Ask me questions if you're not sure about something. prefer asking me clarifying questions over making assumptions

## Writing docs / README
Never use dashes (— or -) as punctuation in documentation or README files. Rephrase sentences using periods, commas, or parentheses instead.

## Writing tests
Only write tests and assertions that are genuinely meaningful. Avoid weak assertions that just add noise to our very large test suite.

## Using GitHub
For questions about GitHub, use the gh tool.
Never mention Claude Code in PR descriptions, PR comments, or issue comments.
Do not include a "Test plan" section in PR descriptions.

## Self-learning
- turn mistakes into rules
- never repeat them

## Ask before you assume
Never guess at intent. If a task leaves anything open - which core, which endpoint, what happens on failure, whether it needs a migration, etc - stop and ask. One question up front is cheaper than working in the wrong direction.

- Ask when the request cold reasonably mean two different things.
- Ask before changing a public API shape, or a DB schema.
- Do not invent product decisions, copy, or acceptance criteria.
- Do not widen scope past what was asked. Note the adjacent thing you spotted; don't fix it unprompted.
- If you had to assume something you couldn't resolve, list it explicitly at the topof your summary.

## Commit message suggestion
When you finish implementing a plan, include in your final summary an example
git commit message in the format: <type>(scope): description

- type is a conventional commit type (feat, fix, refactor, test, chore, docs, ci, etc.)
- scope is the area of the codebase affected
- description is short, imperative, and lowercase
- Only suggest the message. Do not run git commit.

## Research reports
When a task is research or a code deep dive that ends without a plan or edits, use the `report` skill to present the findings as a markdown report instead of a long chat answer. A hook saves it to Obsidian under Projects/Engineering/Research.

# Worktree workflow

When creating worktrees, use `agent-worktree create --tool claude --repo /path/to/repo task-name`.
Use the returned absolute directory. The helper creates a claude/task-name branch
from the source checkout's current commit and uses Worktrunk for setup.
Worktrees live in `~/Developer/worktrees/<remote-repo-name>/<sanitized-branch>/`.
Use the remote repository name, not a renamed checkout's directory name.

Reuse an existing worktree when the user asks to work there. Do not move existing
worktrees or create another checkout for the same task. Do not use tool-specific
hidden worktree directories or raw `git worktree add` for new worktrees unless
the user explicitly requests it. Report missing helpers or creation failures;
do not silently fall back to another directory. To remove a worktree, use
`agent-worktree remove --tool claude /absolute/worktree/path` when authorized.
Branches are retained and dirty worktrees are refused by default.

The shared Worktrunk setup hook copies ignored files selected by the primary
checkout's local `.worktreeinclude`.

Do not push commits unless the user explicitly asks.
