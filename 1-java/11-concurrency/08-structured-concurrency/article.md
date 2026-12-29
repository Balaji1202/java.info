# Structured concurrency and scoped values

A request handler often needs several things at once: the user's profile, their orders, their recommendations. With [virtual threads](info:virtual-threads) it's cheap to fetch them in parallel. The hard part is what happens around that:

- If fetching orders fails, should the profile fetch keep running? Usually not: its result is useless now.
- If the request is cancelled, all the fetches should stop.
- Something like a request ID should be visible to every task, for logging.

With a plain executor, you'd handle each of these yourself, and it's easy to leak a thread that keeps running after nobody needs it. This article shows two tools built for exactly this: **structured task scopes** and **scoped values**.

## The problem with "fire and forget"

Here's the executor version:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<User> user = executor.submit(() -> findUser(id));
    Future<List<Order>> orders = executor.submit(() -> findOrders(id));

    return new Profile(user.get(), orders.get());
}
```

(`findUser`, `findOrders` and `Profile` stand for your own code.)

If `findUser` fails, `user.get()` throws right away, but `findOrders` keeps running in the background until it finishes on its own, and closing the executor waits for it. Nothing ties the two tasks together: they are just two unrelated jobs that happen to start in the same place.

## StructuredTaskScope

**Structured concurrency** treats a group of related tasks as one unit, just like a code block: they start inside it, and they are all finished, one way or another, when the block ends.

```warn header="Preview in Java 25"
`StructuredTaskScope` is a **preview API** in Java 25: its shape may still change in a later release. To use it, compile and run with `--enable-preview`, for example `java --enable-preview Main.java`. The ideas in this section are stable; the exact method names may not be.
```

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

Profile loadProfile(long id) throws InterruptedException {
    try (var scope = StructuredTaskScope.open()) {
        Subtask<User> user = scope.fork(() -> findUser(id));
        Subtask<List<Order>> orders = scope.fork(() -> findOrders(id));

        scope.join();                     // wait for both

        return new Profile(user.get(), orders.get());
    }
}
```

Step by step:

1. `StructuredTaskScope.open()` creates a scope. It's `AutoCloseable`, so it lives in a try-with-resources block.
2. `fork` starts each task in its own virtual thread and returns a `Subtask`, a handle for its result.
3. `join()` waits until the tasks are done.
4. After `join`, `get()` returns each result. Calling `get()` before `join()` is an error.

If both fetches take about 200 and 300 ms, the whole thing takes about 300 ms, not 500.

### When a task fails

With the default policy, if **any** subtask fails, the scope cancels the others (interrupts their threads) and `join()` throws a `StructuredTaskScope.FailedException`, with the original exception as its cause:

```java
try (var scope = StructuredTaskScope.open()) {
    scope.fork(() -> findUser(id));
    scope.fork(() -> { throw new IllegalStateException("orders service down"); });
    scope.join();
} catch (StructuredTaskScope.FailedException e) {
    System.out.println("failed: " + e.getCause());
    // failed: java.lang.IllegalStateException: orders service down
}
```

No task outlives the block, whether it succeeded, failed, or was cancelled. That's the "structure": the code's shape tells you exactly where concurrent work starts and ends.

### Other policies: joiners

`open` can take a **joiner**, which decides when the scope is done and what `join()` returns. For example, `anySuccessfulResultOrThrow` returns the first successful result and cancels the rest, which is perfect for asking several mirrors and taking the fastest:

```java
try (var scope = StructuredTaskScope.open(
        StructuredTaskScope.Joiner.<String>anySuccessfulResultOrThrow())) {
    scope.fork(() -> fetchFrom("mirror-1"));
    scope.fork(() -> fetchFrom("mirror-2"));

    String fastest = scope.join();     // the first one to succeed
}
```

A scope can also have a timeout. If the tasks aren't done in time, they are cancelled and `join()` throws `StructuredTaskScope.TimeoutException`:

```java
try (var scope = StructuredTaskScope.open(
        StructuredTaskScope.Joiner.awaitAllSuccessfulOrThrow(),
        config -> config.withTimeout(Duration.ofSeconds(2)))) {
    ...
}
```

## Scoped values

A request ID, the current user, a tenant: some values are needed deep in the call chain, but passing them through every method is noise. The traditional tool is a [`ThreadLocal`](info:locks), but it has problems: any code can change it with `set`, you must remember to `remove` it, and it's costly when you have millions of virtual threads.

A **scoped value** (`ScopedValue`, Java 25+) is bound to a value for the duration of a block, and is automatically unbound when the block ends:

```java
public class Main {
    static final ScopedValue<String> USER = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(USER, "asha").run(() -> handle());

        System.out.println(USER.isBound());            // false: the block is over
        System.out.println(USER.orElse("anonymous"));  // anonymous
    }

    static void handle() {
        audit("viewed orders");                        // asha: viewed orders
    }

    static void audit(String action) {
        System.out.println(USER.get() + ": " + action);
    }
}
```

- `ScopedValue.newInstance()` creates the key, usually as a `static final` field.
- `ScopedValue.where(key, value).run(...)` binds it while the code runs. Use `call(...)` instead of `run` when the block returns a value.
- `get()` reads the value anywhere inside that block, however deep. Outside it, `get()` throws; use `isBound()` or `orElse(...)` to check.

There is no `set`. Code inside can only **rebind** it for a nested block, and the outer value comes back when that block ends:

```java
static void handle() {
    audit("viewed orders");                                   // asha: viewed orders
    ScopedValue.where(USER, "admin").run(() -> audit("impersonating"));   // admin: impersonating
    audit("done");                                            // asha: done
}
```

That makes the data flow one-way and easy to follow: you can always find where a value came from by looking at the enclosing blocks.

### Scoped values and structured concurrency

The two fit together: subtasks forked in a `StructuredTaskScope` **inherit** the scoped values bound when the scope was opened. Every fetch below logs with the right request ID, without passing it around:

```java
static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

ScopedValue.where(REQUEST_ID, "req-42").run(() -> {
    try (var scope = StructuredTaskScope.open()) {
        scope.fork(() -> findUser(id));      // inside, REQUEST_ID.get() is "req-42"
        scope.fork(() -> findOrders(id));    // here too
        scope.join();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
```

## Summary

- **Structured concurrency** groups related concurrent tasks into a scope: they all finish, succeed, fail or get cancelled, before the block ends. `StructuredTaskScope` is a preview API in Java 25 (`--enable-preview`).
- `fork` starts a subtask in a virtual thread; `join` waits; then `Subtask.get()` gives the result.
- By default, one failure cancels the siblings and `join()` throws `FailedException`. Joiners such as `anySuccessfulResultOrThrow` change the policy; a timeout can be configured too.
- A **scoped value** (`ScopedValue`, final in Java 25) passes context like a request ID down the call chain for the length of a block, with no `set` and no cleanup to forget. Prefer it to `ThreadLocal` in new code.
- Subtasks in a structured scope inherit the scoped values of the code that opened it.
