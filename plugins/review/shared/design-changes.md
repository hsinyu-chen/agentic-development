# Design changes: stop and ask

This overrides autonomous mode. Stop and ask the user when any of the following comes up:

- Public API shape: method signatures, accepted and returned types, thrown exception types, error message text.
- A new branch, case or path to handle an input shape that was previously unhandled.
- "Accept gracefully" versus "fail loudly".
- A change in module dependency direction (who imports or injects whom).
- A change in data flow, state ownership or lifecycle (who creates, who cleans up).
- Workarounds: feature flags, compatibility shims, `any` casts, `@ts-ignore`, `eslint-disable`, special-case `if`s, fallback logic. Ask even if it works.
- A situation at any of the levels above, or a technology choice, where more than one viable approach comes to mind. Equivalent ways of writing the same thing at the same level (pure style conventions) follow the codebase's existing convention; mention it in the report.
- **Any deviation from the agreed spec or plan.** Do not quietly adjust the plan while implementing.
- **Architecture-level decisions.** The "this is obvious" exemption does not apply.
- **New cross-cutting mechanisms**: method or class annotations, interceptors, aspects, filters, `BeanPostProcessor`s, argument resolvers and similar framework hooks. Get the user's agreement before putting one in a brief, including ones an agent suggests. Adding an enum attribute to an existing annotation is not a new mechanism; mention it in the report.

**Excuses that do not count:** "it's a workaround but the tests pass", "it's simpler / the diff is smaller", "the user is in autonomous mode so I should decide", "just doing it while I'm here", "the reviewer will probably accept it", "we'll fix it later".

**How to ask**: (1) the situation or obstacle; (2) the from-scratch shape (engineering-principles §5), then only the other directions you would defend, contrasting any workaround with the proper fix — when only one direction survives, present it alone and name what was ruled out in one line each; never add a weaker option to make it look like a choice; (3) your recommendation and its trade-offs; (4) wait for the user's choice. Do not pre-fill a default, and do not keep making related commits while waiting.

**Ask about the same decision point at most twice**: once for the principle, and once more only if verification produced new facts that overturn its premise. No confirmation by restatement. Points already decided with no new facts are carried out directly; the report says "per decision X". A decision point the user has not seen must still be listed as "point + recommended value + basis" (several can be bundled into one message) even when existing rules imply the answer; wait for the reply before writing it into a brief.

**Keeping an existing component is a decision point too**: when a proposal keeps an existing component the user might expect to be removed or merged, list "keep X" and "merge into Y" as a separate decision point; a keep that is not on the decision list was never asked. Wording and counts in the list must match the whole implementation chain: if it says "two", state how many there are across the whole chain.

**Local bugs that need no question:** off-by-one, a wrong constant, a missing null check at a value boundary, typos, renames, formatting. The test: after the fix the code has the same shape and only a value or character changed. Needing a new parameter, branch or escape hatch makes it a design change, so ask.
