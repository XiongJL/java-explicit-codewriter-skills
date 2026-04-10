# Rewrite Reference

This reference defines the preferred rewrite patterns for `java-explicit-codewriter`.

## Core style direction

Prefer code that is:

- imperative over functional
- explicit over compact
- step-based over chained
- review-friendly over clever
- commented at logical boundaries rather than line by line

This preference is conditional, not absolute.

Do not expand code only to make it longer.
Expand code when the result is more visible, easier to review, or better aligned with the requested change.

## Change-scope principle

This skill is intended for targeted pre-commit enrichment.

If the user does not define the exact scope clearly, default to the smallest reasonable touched area rather than guessing a broad rewrite target.

Prefer:

- modifying only the requested diff
- enriching only touched methods or nearby supporting code
- making a specific feature change feel more complete and inspectable

Avoid:

- wide cleanup outside the requested scope
- whole-file stylistic rewrites when only one area changed
- broad modernization or de-modernization passes unless explicitly requested

## Transformation patterns

### Streams to loops

Prefer unfolding stream pipelines into:

1. result container creation
2. `for` loop iteration
3. `if` filtering
4. intermediate transformation variables
5. explicit insertion into the result container

Preserve:

- source ordering
- filtering behavior
- duplicate handling
- null behavior
- terminal operation semantics

### Lambdas and method references

Convert:

- simple `forEach` flows into ordinary loops
- method references into direct calls when it improves readability
- more complex lambdas into explicit anonymous classes only when needed by the surrounding API

Do not force anonymous classes when a normal loop is simpler.

### Ternary and compact expressions

Convert:

- ternary expressions into `if/else`
- nested calls into named intermediate variables
- one-line conditionals into structured blocks

When splitting expressions, use variable names that reveal purpose, not only type.

### Optional and null-handling

Convert `Optional` chains into explicit logic when the user wants traditional style or more visible control flow.

Be careful to preserve:

- default values
- null-return behavior
- branch ordering
- lazy fallback semantics

### Boolean logic

Break apart dense conditions when the original code compresses multiple decisions into one line.

Good pattern:

```java
boolean hasValidStatus = order.getStatus() == Status.ACTIVE;
boolean withinAllowedWindow = now.isBefore(order.getExpireTime());

if (hasValidStatus && withinAllowedWindow) {
    ...
}
```

### Collection building

Prefer explicit construction for:

- `List`
- `Set`
- `Map`
- grouped results
- partitioned results

Show initialization, loop, condition, and insertion steps separately.

### Defensive and reviewability enrichment

When the touched code naturally supports it, consider:

- explicit guard clauses that preserve the original failure model
- clearer validation branches
- stage-level comments
- targeted logs only when observability is already part of the requested change
- simple focused tests only when tests are already in scope

These are optional enrichments.
Apply them only when they improve the requested change without creating distracting noise.
Do not add new defensive behavior, fallback behavior, or error-swallowing paths merely to enlarge the diff.

## Comment guidance

Useful comments typically explain:

- the reason for filtering or guarding
- the business meaning of a condition
- why a temporary variable exists
- why a specific order or fallback is required
- why null or empty data is handled in a certain way

Weak comments usually only mirror syntax:

- "Loop through users"
- "Set the name"
- "Return result"

## Things to preserve carefully

Pay extra attention when rewriting:

- side effects inside stream operations
- collectors with non-trivial merge behavior
- short-circuit operations like `findFirst`, `anyMatch`, `allMatch`, `noneMatch`
- parallel streams
- exception propagation inside lambdas
- mutable state captured by lambdas
- map insertion order
- distinctness and deduplication behavior
- whether the original code intentionally fails fast

## Preferred output qualities

The final code should feel:

- more traditional
- more traceable
- easier to annotate
- easier to inspect in review
- behaviorally equivalent
- naturally expanded rather than mechanically inflated
