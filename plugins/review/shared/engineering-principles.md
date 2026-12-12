# Engineering principles

Shared by coding and reviewing. When a repository has its own rule files (e.g. a development-rules index or a shared-component rule), the repository's rules take precedence.

## 1. DRY thresholds

Before copying a literal, pasting a method body or adding a parallel branch, check whether an existing constant, helper or sibling class already covers it.

- Constants and literals: never repeat one. Search before typing it; if a constant exists, use it.
- Logic helpers: extract on the third occurrence (inline the first, tolerate the second), or on the second when a block of three or more lines is copied verbatim. Waiting for the third occurrence avoids locking in a shape seen from too few cases; a verbatim copy has already settled the shape.
- UX surfaces that must stay consistent (two components showing the same data): extract a shared pure function on the second occurrence and have both components call it.

## 2. SOLID triggers

- A class already has about five unrelated public methods: put the new responsibility in a sibling service.
- A `switch (kind)` / `if (isX) … else …` ladder appears a second time: switch to polymorphism or a strategy registry.
- A base class gains a method that only one subclass implements: move it to that subclass.
- A component calls a global function directly: inject it.

## 3. One source of truth for lists

Registries, exemption lists, mapping tables and test-fixture lists have exactly one source of truth; everything else imports, reads or derives from it. When build configuration and a guard need the same list, make the build configuration read the registry.

## 4. Shared components get no special treatment (three yardsticks)

**Shared component**: anything referenced from two or more call sites (import, injection, template reference, global entry point), or extracted in this change in order to be shared: helper functions, global entry points, fragments, shared records or view models, base classes, test helpers and fixtures.

**Callers include users outside the repository** when the code is published for other projects to use: a library's public API, or a framework's extension points such as a hook that applications override or a token they inject their own implementation into. Inside the library's own repository nothing may call such a hook, because it exists for downstream projects. So do not conclude "no caller" from this repository alone: check whether the documentation or contract promises the interface and whether known downstream projects use it. If that cannot be determined, tag it not found instead of treating it as speculative.

Shared components pass the same three yardsticks as business code: doing one thing (SOLID) and existing once (DRY) are the standards; whether the code got smaller is a reference. Measure each one:

0. **Gate 0**
   - A new parameter, key or branch carries a value the shared component already determines (every caller passes the same value, or the component knows it itself): hard-code it instead of exposing it. [major]
   - A capability nobody consumes: delete it. [major]
   - Before adding a selector or flag, check in order "delegation → types → composition of smaller helpers → polymorphism or registry → enum selector → boolean"; rule out an earlier option only when it does not improve the responsibility. Missing justification must be added. [minor]
1. **Responsibilities and parameter shape**: how many things does it do? Options objects and boolean parameters are not banned; judge whether their use is reasonable.
   - Reasonable: keys are content or callback contracts, or selectors within one responsibility, and each key has several production callers.
   - Two responsibilities: a key added for a single caller, a flag that lets a path skip something to work around a bug or a responsibility, "pass null to take another path". [major]
   - Optional parameters may only be natural parameters of the same responsibility (e.g. a click target larger than the focusable element).
   - Policy keys governed by repository rules follow those rules instead of this item.
2. **Absorbing call-site data** (§7): taking each call site's own labels, ids, copy or attribute values as parameters. [major]
3. **Speculative surface** (§7): parameters, branches or accessors with no caller. List them even when a todo or spec mentions them, so the user can question them. [major]
4. **Size** (a reference, not a veto): the shared component's body (excluding doc comments) + all call sites after the change + types, wrappers and registrations added to fit it, compared with before the extraction. Count the "before" with `git show <base>:<path>` instead of estimating. Count production and test code separately.
   - Not getting smaller is not a violation. What matters is whether the change explains why it is split this way and who creates and cleans up what; a missing explanation is [minor].
   - "Under two thirds of the original and at least 8 lines fewer" is likewise only a reference.
   - Always list shared components with zero or one caller.
5. **Exists once**: it duplicates an existing shared component (the same rule implemented twice, e.g. once in Java and once in JS). List it.
6. **Dependency direction**: the shared layer depends back on its users (e.g. a lib depending on the app, a fragment on a page, an entry point on a page). [blocker]

**Measurement table**: one row per shared component with the columns body, call sites, replaced, net change, caller count and parameter count; list "pass" even when nothing is wrong. Measure once before extracting and attach the table to the proposal or commit.

Bracketed tags are severities for review findings. `proposal-review` judges any violation as "holds, but the shape is wrong".

## 5. Shape before minimal diff

Before fixing a bug, acting on a review finding or making any design proposal, write down the answer to: "If this were built from scratch today, with everything now known, what shape would it have?" A design proposal is anything that puts a choice in front of the user: a new feature or tool, the form a component takes (inside the host process or a separate program, which runtime or framework), an architecture or technology choice. The existing code is a constraint weighed against the from-scratch shape, not the point the options are measured from.

If the current shape is not the from-scratch one, the proposal must be a reshape, not a patch around the problem.

These three moves mean the rule is being skipped:

- Adding an option, flag or parameter to make the buggy path optional: the function has two responsibilities; split it.
- Blocking an edge case with an `if` at the call site: the callee's contract is wrong.
- Adding a second helper that differs from an existing one by one parameter: the existing helper has the wrong shape.

A minimal diff is right only for off-by-one errors, wrong constants and missing null checks at value boundaries. The test: after the fix the shape is unchanged and only a value or character changed.

For a bug or review finding, the scope of a reshape is the smallest unit whose shape is wrong: reshape that function, class or module, not the whole layer around it. A design proposal puts its from-scratch shape forward at whatever level it lands, even when that replaces a whole layer.

A reshape proposal may be rejected — that is the user's call — but it must be produced and put forward, stating whether it would trigger reviews by other teams or require additional procedures or monitoring documentation.

## 6. Build on what exists

- Do not reimplement what the framework or an existing library already provides. A deliberate customization is not reinventing the wheel: one made on purpose for an upstream quirk (e.g. globally disabling a fail-fast setting) does not count. The test is whether the framework has a built-in with identical behavior, established by measurement, not by "it looks like boilerplate".
- When behavior must differ from what a layer provides, customize through its public extension points and replace the smallest piece that needs to change. Do not bypass the layer (calling the layer beneath it directly, or reaching into its internals).

## 7. Call-site data and speculative surface

- Data that belongs to one call site (its labels, ids, copy, attribute values) stays at that call site; do not route it through a shared component as parameters.
- Do not add parameters, flags, branches or accessors that no caller uses (for published code, callers include outside users as defined in §4).
