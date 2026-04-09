# java-explicit-codewriter-skills

`java-explicit-codewriter-skills` is a Codex skill project focused on rewriting Java code into a more explicit, verbose, and review-friendly style.

## What This Skill Does

- Rewrites lambda expressions into traditional anonymous classes or straightforward imperative logic when appropriate.
- Converts stream chains into step-by-step `for` loops for clarity and traceability.
- Expands compact expressions into explicit intermediate variables and branches.
- Adds explanatory comments around non-obvious business logic and transformation steps.
- Prefers readable, review-friendly code over condensed functional style.

## Intended Use Cases

- Teams that prefer traditional Java style over heavily functional constructs.
- Codebases where explicit control flow is easier to review and maintain.
- Situations where compact code should be expanded for clarity, onboarding, or auditability.
- Refactoring tasks that need more comments and more visible execution steps.

## Example Transformations

### Lambda to Imperative

Before:

```java
users.stream()
    .filter(User::isActive)
    .map(User::getName)
    .forEach(System.out::println);
```

After:

```java
for (User user : users) {
    if (!user.isActive()) {
        continue;
    }

    String name = user.getName();
    System.out.println(name);
}
```

### Compact Logic to Explicit Steps

Before:

```java
return orders == null ? Collections.emptyList() : orders.stream()
    .filter(Objects::nonNull)
    .collect(Collectors.toList());
```

After:

```java
if (orders == null) {
    return Collections.emptyList();
}

List<Order> result = new ArrayList<>();
for (Order order : orders) {
    if (order == null) {
        continue;
    }

    result.add(order);
}

return result;
```

## Project Goal

This repository is intended to host a reusable skill that guides Codex to produce Java code in a more explicit, imperative, and comment-rich style.
