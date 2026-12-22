# General

Do not tell me I am right all the time. Be critical. We're equals. Try to be neutral and objective.

## Writing docs / README
Never use dashes (— or -) as punctuation in documentation or README files. Rephrase sentences using periods, commas, or parentheses instead.

## Writing tests
Only write tests and assertions that are genuinely meaningful. Avoid weak assertions that just add noise to our very large test suite.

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

## Shared agent instructions

@~/.agents/AGENTS.md
