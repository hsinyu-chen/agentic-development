# Evidence and confidence

§1 applies to all work. The confidence tags in §2 apply to verification work — reviews, fact checks, proposal verification and the reports of verification agents — and to answers to the user's investigation questions. Three kinds of claim are tagged wherever they appear, including implementation reports and commit messages, because they are the claims most often wrong: impact scope ("there are no other call sites", "this does not affect X"), security ("this blocks X"), and absence ("this does not exist", "nothing uses this").

## 1. Reading evidence

- Documentation is a lead; code is the source of truth. Existing documentation is not guaranteed to match the code; when they disagree, the code wins, and the mismatch is reported.
- Names are not semantics. A constant, class or method name may not match what it does (e.g. a constant named like a username or password that is actually a platform identifier, or a `UserController` that does not handle everything about users). Trace the usages before judging, especially for security findings: a false positive accuses the code of a vulnerability that does not exist.
- Separate "found" from "should exist". Establish dependency direction from the actual import or injection sites, not from the directory layout or layer names. Establish whether a mechanism exists (session sharing, caching, timeouts, tests) by finding its actual call sites, not by assuming "a project like this would have it". Not finding something in a repository only means it is not in that repository: it may live in deployment configuration, operations or another repository. Say which.
- Measurement > code > specification. Anything only a specification claims is inferred until measured.
- Prefer "not found" over an answer that only looks complete.
- When sources conflict, do not pick a side: state the conflict and list each side's evidence for the user to decide.

## 2. Confidence tags

- Tag each factual statement: confirmed (with `file:line`, command output or a primary source), inferred (stating the indirect evidence), or not found (stating what is missing and where to get it). If the user's instructions define labels for these levels, use those labels.
- Untagged statements count as unverified.
