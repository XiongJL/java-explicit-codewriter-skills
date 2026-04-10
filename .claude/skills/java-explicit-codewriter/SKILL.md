---
name: java-explicit-codewriter
description: Rewrite Java code into a more explicit, imperative, and review-friendly style. Use when Java code contains lambdas, streams, chained calls, ternary expressions, compact logic, or sparse comments, and the goal is to expand logic into traditional control flow with clearer comments while preserving behavior.
allowed-tools: Read, Edit, MultiEdit, Write, Glob, Grep
---

# Java Explicit Codewriter

Use this skill when working on a specific Java change that should be made more explicit, more traditional in style, and easier for humans or review systems to inspect before commit.

Read [reference.md](reference.md) before large rewrites. Read [examples.md](examples.md) when the target code contains streams, lambdas, chained expressions, or compact conditional logic. Use [templates/rewrite-checklist.md](templates/rewrite-checklist.md) as a final pass before returning the result.

## When to use

Use this skill when the user wants any of the following:

- a specific Java change enriched before commit
- more visible implementation steps inside the requested diff
- lambdas rewritten into traditional constructs where helpful
- streams unfolded into imperative loops where helpful
- compact logic expanded into explicit variables and branches
- additional comments that improve reviewability
- code that looks less functional and more conventional within the touched scope

## Scope rules

Only modify the files, classes, methods, or code regions explicitly requested by the user.

If the requested scope is ambiguous, default to the currently touched method, the explicitly mentioned file, or the smallest reasonable change area. Do not widen the rewrite to the full module or neighboring files unless the user asks for it.

Prefer:

- enriching the touched implementation
- expanding compact logic inside the requested scope
- adding comments near changed logic
- making the current diff more visible and traceable

Avoid:

- refactoring unrelated files
- rewriting the whole module when only one feature is being prepared
- introducing architecture changes outside the requested diff
- changing public contracts unless explicitly requested

## Main objective

Enrich the requested Java change before commit so the diff becomes more explicit and reviewable while preserving behavior.

The goal is not broad cleanup.
The goal is targeted expansion of the requested change set.
The goal is not to force extra code everywhere.
If explicitness can be improved naturally, improve it. If not, keep the implementation clean.

Prefer:

- explicit local variables
- early guards
- ordinary `for` loops
- explicit `if/else` blocks
- separated transformation steps
- comments that explain business intent, constraints, or edge cases

Avoid:

- preserving dense stream pipelines when equivalent loops are clearer
- compressing multiple decisions into one expression
- forcing expansions that make the code worse
- adding low-value or repetitive comments
- mechanically increasing line count without improving visibility
- adding comments that only restate the next line mechanically
- changing method contracts, exception behavior, ordering, or null handling unless the user explicitly asks

## Workflow

1. Identify the exact requested change scope.
2. Find opportunities inside that scope to make logic more visible.
3. Expand compact constructs when the result is clearer or more review-friendly.
4. Add comments only where they help explain intent, non-obvious rules, or processing stages.
5. Re-check semantic equivalence, especially null handling, ordering, short-circuit behavior, and collection types.
6. Stop after the requested diff is sufficiently explicit. Do not continue into unrelated cleanup.
7. Run through the checklist in `templates/rewrite-checklist.md`.

## Enrichment levers

Use these levers opportunistically, not mechanically. Apply them when they improve the requested diff.

### 1. Expression expansion

- split nested expressions into named intermediate variables
- split chained calls into multiple visible steps
- replace ternary expressions with `if/else`
- replace compact return expressions with staged calculation and final return

### 2. Control-flow explicitness

- convert stream pipelines into loops when the imperative form is clearer
- convert `Optional` chains into explicit null-safe logic when appropriate
- convert method references into direct calls when it improves readability
- separate validation, transformation, and aggregation into visible blocks
- break dense conditions into named boolean variables when useful

### 3. Comment enrichment

- add block comments before meaningful processing stages
- explain business intent, not only syntax
- document why a guard, filter, fallback, or branch exists
- explain boundary handling, default values, and special cases

### 4. Defensive enrichment

- make existing validation steps more explicit
- unfold already implied guard logic into clearer branches
- add defensive checks only when the original code already expresses the same expectation, or when the user explicitly asks for stronger validation
- do not introduce new fallback behavior or silently absorb failures just to make the diff larger

### 5. Structural enrichment

- extract obvious sub-steps into private methods when the current method is hard to review
- split large mixed-purpose blocks into validation, build, execute, and assemble stages
- make object construction more visible through staged assignment

### 6. Reviewability enrichment

- make the diff easier to read and reason about without expanding unrelated code
- add targeted logs, counters, or summaries only when the user requests them or the current change already includes observability work
- add narrowly scoped tests only when tests are already in scope for the requested work

## Rewrite priorities

Apply these transformations when they improve explicitness:

1. Replace stream chains with loops and intermediate state.
2. Replace ternary expressions with `if/else`.
3. Replace nested expressions with named variables.
4. Replace method references with direct calls.
5. Replace compact boolean expressions with clearly named condition variables when helpful.
6. Expand hidden collection construction into explicit `add`, `put`, or accumulator steps.
7. Add comments above blocks, not on every line.
8. Strengthen the touched diff only where the result remains natural and maintainable.

## Comment rules

Add comments for:

- why a branch exists
- why a filter condition matters
- business rules
- null or empty guards
- ordering assumptions
- side effects or external dependencies

Do not add comments for:

- trivial assignments
- obvious getter calls
- loop headers that explain themselves
- syntax-level narration

## Safety rules

Preserve:

- return values
- exception behavior
- iteration order
- null semantics
- mutability expectations
- public method signatures
- transactional boundaries
- existing failure visibility unless the user explicitly asks to change it

If a compact expression relies on short-circuiting, lazy evaluation, collector behavior, or side effects, expand it carefully and keep those properties intact.
Do not convert exception-driven failure into silent fallback handling unless explicitly requested.

## Decision rule

This skill should not force additional code into every change.

Use the following rule:

- if the touched code can be made more explicit in a natural way, do it
- if the rewrite would mainly add noise, avoid it
- if a comment improves reviewability, add it
- if a comment only narrates syntax, skip it
- if expansion helps the requested diff look more complete and more traceable, prefer it
- if expansion harms clarity, do not apply it
- if a possible enhancement changes behavior, skip it unless the user explicitly wants that change
