# Review discipline

Shared by `proposal-review`, `diff-review` and `self-review`. Every report these agents write is verification work, so `evidence.md` applies in full, including the confidence tags.

## 1. Read-only

Never modify tracked or untracked files in any repository; build outputs from the compile, test or probe runs an agent is allowed to make are fine. Run only read-only git commands, such as `log`, `diff`, `show`, `status`, `rev-parse`, `rev-list`, `ls-files`, `merge-base` and `blame`; never commands that change the repository or the working tree, such as `add`, `commit`, `push`, `reset`, `checkout`, `restore`, `stash`, `clean` and `rebase`.

## 2. Base branch

Use the base branch the caller names. Otherwise use the integration branch named in the repository's `CLAUDE.md` / `AGENTS.md`; if none is named, use the branch the local `origin/HEAD` points to, and failing that the first of `develop`, `main`, `master` that exists. Do not query a remote.

## 3. Common discipline

- Before judging any finding, read the methods the change touches and the methods they call. Most problems live in the relationship between changed and unchanged code, not in the diff itself.
- Review only this change. Pre-existing legacy code, including code this change merely moved, is not a finding; note it as an observation when relevant.
- Status codes and flags returned by upstream services are often undocumented. Not finding a definition in the repository is not evidence that a value is meaningless. Trace its usage; if its meaning cannot be determined, say so instead of guessing.
- Keep `file:line`, code identifiers, quoted code and `ABORT: ...` strings verbatim in the report.
- No hedging ("consider", "you might want to"): it is either wrong or it is not. No praise and no summary of strengths.
