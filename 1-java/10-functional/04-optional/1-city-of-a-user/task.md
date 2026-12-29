importance: 5

---

# City of a user

Here are some users. Not every user has an address:

```java
record Address(String city) { }
record User(String id, String name, Address address) { }   // address may be null

static final Map<String, User> USERS = Map.of(
        "u1", new User("u1", "Asha", new Address("Chennai")),
        "u2", new User("u2", "Ravi", null));
```

1. Write `static Optional<User> findUser(String id)`.
2. Write `static String cityOf(String userId)` that returns the user's city, or `"Unknown"` if there's no such user or the user has no address. Don't use `if`, `get()` or `isPresent()`.

`cityOf("u1")` is `"Chennai"`; `cityOf("u2")` and `cityOf("u9")` are `"Unknown"`.
