# Examples

## Stream pipeline to explicit loop

Before:

```java
List<String> names = users.stream()
    .filter(User::isActive)
    .map(User::getName)
    .collect(Collectors.toList());
```

After:

```java
List<String> names = new ArrayList<>();

for (User user : users) {
    if (!user.isActive()) {
        continue;
    }

    String userName = user.getName();
    names.add(userName);
}
```

## Ternary to structured branch

Before:

```java
String displayName = user == null ? "unknown" : user.getDisplayName();
```

After:

```java
String displayName;
if (user == null) {
    displayName = "unknown";
} else {
    displayName = user.getDisplayName();
}
```

## Optional chain to explicit null-safe logic

Before:

```java
String city = Optional.ofNullable(customer)
    .map(Customer::getAddress)
    .map(Address::getCity)
    .orElse("N/A");
```

After:

```java
String city = "N/A";

if (customer != null) {
    Address address = customer.getAddress();
    if (address != null) {
        city = address.getCity();
    }
}
```

## Add meaningful comments

Before:

```java
for (Order order : orders) {
    if (order == null || order.isClosed()) {
        continue;
    }
    result.add(order);
}
```

After:

```java
for (Order order : orders) {
    // Closed orders are intentionally excluded from downstream settlement.
    if (order == null || order.isClosed()) {
        continue;
    }

    result.add(order);
}
```
