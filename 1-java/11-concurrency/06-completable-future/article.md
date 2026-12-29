# CompletableFuture

A `Future` from an executor has one big limitation: the only way to use its result is to call `get()` and wait. `CompletableFuture` lets you describe what should happen **when** a result arrives, and combine several asynchronous results, without blocking.

## Starting asynchronous work

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture<String> userFuture =
        CompletableFuture.supplyAsync(() -> fetchUser(42));   // runs in the background
```

Here `fetchUser` stands for any slow call of your own, such as a database or HTTP request.

`supplyAsync` runs the task on a shared background pool (the common `ForkJoinPool`) and immediately returns a `CompletableFuture`. You can pass your own executor as a second argument.

## Chaining steps

```java
CompletableFuture<String> greeting = CompletableFuture
        .supplyAsync(() -> fetchUser(42))             // User
        .thenApply(user -> user.name())               // transform: String
        .thenApply(name -> "Hello, " + name);         // transform again

greeting.thenAccept(System.out::println);             // when done, print it
```

`thenAccept` doesn't wait. The common pool's threads are daemon threads, so if `main` ends first, the program can exit before anything is printed. In a small test program, call `greeting.join()` at the end to wait, as shown below.

| Method | Use when the next step… |
|---|---|
| `thenApply(fn)` | transforms the result (like `map`) |
| `thenAccept(consumer)` | uses the result and returns nothing |
| `thenCompose(fn)` | starts another async operation (like `flatMap`) |
| `thenCombine(other, fn)` | needs the results of two futures |

```java
// Two independent calls in parallel, then combine
CompletableFuture<User> user = CompletableFuture.supplyAsync(() -> fetchUser(42));
CompletableFuture<List<Order>> orders = CompletableFuture.supplyAsync(() -> fetchOrders(42));

CompletableFuture<String> summary = user.thenCombine(orders,
        (u, o) -> u.name() + " has " + o.size() + " orders");
```

## Waiting for many

```java
List<CompletableFuture<Price>> quotes = suppliers.stream()
        .map(s -> CompletableFuture.supplyAsync(() -> s.quote(item)))
        .toList();

CompletableFuture.allOf(quotes.toArray(new CompletableFuture[0])).join();   // wait for all

List<Price> prices = quotes.stream().map(CompletableFuture::join).toList();
```

`anyOf` completes as soon as any one finishes.

## Handling errors

If a step throws, the following steps are skipped and the future completes exceptionally. Recover with:

```java
CompletableFuture<String> safe = CompletableFuture
        .supplyAsync(() -> fetchUser(42).name())
        .exceptionally(ex -> "unknown user");          // fallback value

CompletableFuture<String> handled = future.handle((result, ex) ->
        ex == null ? result : "failed: " + ex.getMessage());
```

## Getting the result

At some point, usually at the edge of your program, you need the value:

```java
String s = greeting.join();   // waits; wraps failures in CompletionException
String t = greeting.get();    // waits; throws checked exceptions
```

## Should you use it?

`CompletableFuture` is powerful but makes code harder to read and debug. Since Java 21, **virtual threads** let you write simple, blocking code that scales just as well in most server applications. Many teams now prefer that. `CompletableFuture` is still the right tool for combining several independent operations in parallel, and you'll meet it in many libraries.

## Summary

- `supplyAsync` starts background work and returns a `CompletableFuture`.
- Chain with `thenApply`, `thenAccept`, `thenCompose`; combine with `thenCombine` and `allOf`.
- Handle failures with `exceptionally` or `handle`.
- `join()` waits for the final value.
