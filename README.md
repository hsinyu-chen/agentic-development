# agentic-development

A Claude Code plugin marketplace for agentic development workflows.

## Plugins

### `review`

Three read-only review subagents and the shared rules they apply:

- `review:proposal-review` — adversarially verifies a proposal before it goes to a human for a decision: re-checks every premise, traces consumers, pinned tests and blast radius, and lists missed options across ownership layers.
- `review:diff-review` — pre-commit review of a diff: conformance with the stated intent and spec, independent correctness review, shared-component checks and a time-boxed compile.
- `review:self-review` — pre-PR review of a whole feature branch, inferring intent from commit messages and the cumulative diff.

Shared rules in `plugins/review/shared/`:

| File | Contents | Read by the agents | Meant for the main conversation |
|---|---|---|---|
| `review-discipline.md` | read-only, base branch, common review discipline | yes | no |
| `evidence.md` | reading evidence, confidence tags | yes | yes |
| `engineering-principles.md` | DRY, SOLID, single source of truth for lists, shared components, shape before minimal diff, building on what exists, call-site data and speculative surface | yes | yes |
| `design-changes.md` | when to stop and ask the user | `proposal-review` | yes |
| `coordination.md` | the main conversation as coordinator, review checkpoints, explicit model and effort | no | yes |

## Recommended setup

1. Install the marketplace and the plugin:

   ```
   claude plugin marketplace add hsinyu-chen/agentic-development
   claude plugin install review@agentic-development
   ```

   Auto-update for third-party marketplaces is off by default; turn it on in `/plugin` → Marketplaces, or run `claude plugin update review@agentic-development` to update.

2. The agents read their rules themselves, but a plugin cannot load instructions into the main conversation. Import the main-conversation rules from your `~/.claude/CLAUDE.md`. Point the imports at either:

   - the copy of this marketplace that Claude Code keeps after `marketplace add` (it follows marketplace updates, but it is Claude Code's internal storage location rather than a documented interface, so it may move):

     ```
     @~/.claude/plugins/marketplaces/agentic-development/plugins/review/shared/evidence.md
     @~/.claude/plugins/marketplaces/agentic-development/plugins/review/shared/engineering-principles.md
     @~/.claude/plugins/marketplaces/agentic-development/plugins/review/shared/design-changes.md
     @~/.claude/plugins/marketplaces/agentic-development/plugins/review/shared/coordination.md
     ```

   - or your own clone of this repository, with the same paths under it.

3. Keep personal settings in your own `CLAUDE.md`; the plugin deliberately has none. For example:

   ```
   - Write all output, including subagent reports, in English.
   - Confidence tag labels: [confirmed] / [inferred] / [not found].
   - Dispatch subagents with model "opus" and effort "high" unless told otherwise.
   ```

   The agents set no `model` or `effort` in their frontmatter, so pass both when dispatching them (`coordination.md` §3).
