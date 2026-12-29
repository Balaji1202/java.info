# Optional

A method that looks something up might not find it. Returning `null` in that case is risky: callers may forget to check, and then crash with a `NullPointerException` somewhere far away. `Optional<T>` makes "maybe no value" explicit in the method's return type.

## Creating Optionals

```java
Optional<String> some = Optional.of("Asha");          // has a value (must not be null)
Optional<String> none = Optional.empty();             // no value
Optional<String> maybe = Optional.ofNullable(name);   // empty if name is null
```

A typical method:

```java
public Optional<User> findByEmail(String email) {
    for (User u : users) {
        if (u.email().equals(email)) {
            return Optional.of(u);
        }
    }
    return Optional.empty();
}
```

The return type tells every caller: "you might not get a user." Spring Data's `findById` returns `Optional` for exactly this reason.

## Getting the value out

```java
Optional<User> result = repo.findByEmail("asha@x.in");

// Provide a default
User u1 = result.orElse(User.guest());

// Compute a default only if needed
User u2 = result.orElseGet(() -> createGuest());

// Throw if missing (very common in services)
User u3 = result.orElseThrow(() -> new UserNotFoundException("asha@x.in"));

// Do something only if present
result.ifPresent(user -> sendWelcome(user));

result.ifPresentOrElse(
        user -> System.out.println("Found " + user.name()),
        () -> System.out.println("No such user"));
```

## Transforming

You can work with the value without unwrapping it:

```java
String city = repo.findByEmail(email)
        .map(User::address)        // Optional<Address>
        .map(Address::city)        // Optional<String>
        .orElse("Unknown");

Optional<User> adult = repo.findByEmail(email)
        .filter(u -> u.age() >= 18);
```

If any step finds nothing, the result is empty and the following steps are skipped. Use `flatMap` when the function you're applying itself returns an `Optional`.

## Things to avoid

```java
// Don't: get() without checking, which throws NoSuchElementException if empty
User u = result.get();
// If a missing value really is a bug, say so: orElseThrow() (Java 10+) does the same, with a clearer name
User sure = result.orElseThrow();

// Don't: isPresent() + get() — it's just a null check with extra steps
if (result.isPresent()) {
    send(result.get());
}
// Do:
result.ifPresent(this::send);
```

Guidelines for where to use `Optional`:

- **Do** use it as a **return type** for methods that may not find a result.
- **Don't** use it for fields, method parameters or collection elements. For collections, return an empty collection instead of an `Optional<List<...>>` or `null`.
- **Never** return `null` from a method whose return type is `Optional`.

## Summary

- `Optional<T>` is a container that holds a value or is empty.
- Use it as the return type of lookups that may find nothing.
- Extract with `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`; transform with `map` and `filter`.
- Avoid bare `get()`, and don't use `Optional` for fields or parameters.
