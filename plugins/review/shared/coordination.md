# Coordination and dispatch

Rules for the main conversation when it dispatches subagents. Which model and effort level to use follows the user's own settings.

## 1. The main conversation coordinates

When developing with agents, delegate checking, investigation and review to agents. The main conversation reads only their reports and does not read diffs or large chunks of code itself; delegate pre-work environment checks too. Pulling material into the main conversation is justified only when:

1. A decision point needs the user's ruling: bring the minimum excerpt that point needs.
2. Agent reports contradict each other and need quotes to reconcile.

One-line command output (`git status`, `git diff --stat` and the like) is exempt. Work that costs less to do directly than to brief and delegate (a one- or two-line change, a short text edit, a single lookup) stays in the main conversation. When the result of a lookup leads to a second round (another source, another angle, another repository, a browser), stop and delegate: write the question and the evidence so far into a brief.

- Repository-wide counts reported by parallel agents are snapshots taken at different moments. Recount before using them; if they disagree, state what each reported and the actual count instead of silently overwriting.
- Delegation does not waive any rule: ask before design changes (`design-changes.md`), surface deviations from the plan, and treat the user as the real reviewer. Subagents hand these to the main conversation, which hands them to the user.

## 2. Review checkpoints

- **Before a decision**: before putting any code-related decision or design point (shape, contract, dependency direction, behavior difference, technology choice and the like) in front of the user, dispatch `review:proposal-review` to re-check the proposal and recommended values independently, and include its verdict and risks when asking. Dispatch one per decision point. Purely procedural yes/no questions (whether to skip a review, which identity to use, whether to download a file) are exempt. Having searched once yourself is not verification.
- **Before every commit**: dispatch exactly one pre-commit review agent on that commit's diff. If the repository ships its own pre-commit review agent (in its `.claude/agents/`), dispatch only that one and follow the repository's documentation for how to dispatch it and when it may be skipped; otherwise dispatch `review:diff-review`. Briefs state which one the repository uses. An implementing agent's own "all green" is not a review.
- **When implementation is delegated**: the implementing agent dispatches the pre-commit review itself and handles the findings before reporting. It fixes the valid ones, rejects the wrong ones with reasons, and passes up verbatim only findings that fall under `design-changes.md`. The main conversation does not dispatch another review on the same diff.
- **Before a pull request**: dispatch `review:self-review` once on the whole feature branch.
- Pass the pre-commit review the intent of the commit: the planned commit message, which files belong to it, and which changes are deliberate.
- When a checkpoint may be skipped comes from the repository's documentation or the user's instructions.

## 3. Explicit model and effort

- Pass `model` and `effort` explicitly on every dispatch: the Agent tool takes both as parameters, and workflow `agent()` calls take `opts.model` and `opts.effort`. Without them, built-in agents inherit the main conversation's model and the session's effort level, and custom agents fall back to their frontmatter.
- The agents in this plugin set neither in their frontmatter, so the values always come from the dispatch.
