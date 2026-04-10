# Rewrite Checklist

- Confirm the code is Java and the rewrite target is explicitness, readability, or reviewability.
- Confirm the rewritten version preserves method signatures and return types.
- Confirm null handling matches the original behavior.
- Confirm iteration order still matches the original implementation.
- Confirm collector or aggregation semantics were preserved.
- Confirm short-circuit behavior was not accidentally removed.
- Confirm comments explain intent or rules, not only syntax.
- Confirm the result uses clearer variables, branches, and loops where helpful.
- Confirm the rewrite did not introduce unnecessary logic changes.
- Confirm the final output is more explicit than the original.
