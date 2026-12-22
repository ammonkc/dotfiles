# Shared agent instructions

## Using GitHub
For questions about GitHub, use the gh tool.
Never mention Claude Code, Codex, opencode, or any other AI agent in PR descriptions, PR comments, or issue comments.
Do not include a "Test plan" section in PR descriptions.
Do not push commits unless the user explicitly asks.

## Worktree workflow

When `ORCA_PANE_KEY` is set you are in Orca: follow the `orca-cli` skill and manage worktrees with the
`orca` CLI. The `agent-worktree` rules below apply only when it is unset.

In the commands below, replace `<agent>` with your own name: `claude`, `codex`, or `opencode`.

When creating worktrees, use `agent-worktree create --tool <agent> --repo /path/to/repo task-name`.
Use the returned absolute directory. The helper creates an `<agent>/task-name` branch
from the source checkout's current commit and uses Worktrunk for setup.
Worktrees live in `~/Developer/worktrees/<remote-repo-name>/<sanitized-branch>/`.
Use the remote repository name, not a renamed checkout's directory name.
Use this workflow instead of your tool's built-in worktree creation. These
instructions guide agent actions; they do not change a host application's UI.

To remove a worktree, use
`agent-worktree remove --tool <agent> /absolute/worktree/path` when authorized.
Branches are retained and dirty worktrees are refused by default.

The shared Worktrunk setup hook copies ignored files selected by the primary
checkout's local `.worktreeinclude`.

Whether in Orca or not, reuse an existing worktree when the user asks to work
there. Do not move existing worktrees or create another checkout for the same
task. Do not use tool-specific hidden worktree directories or raw `git worktree
add` for new worktrees unless the user explicitly requests it. Report missing
helpers or creation failures; do not silently fall back to another directory.
