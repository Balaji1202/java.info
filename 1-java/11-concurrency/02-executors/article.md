# Executors and thread pools

Creating a new thread for every small task is wasteful, and managing many threads by hand is error-prone. An **executor** runs tasks for you, usually on a reusable **pool** of threads.

## Submitting tasks

```java
import java.util.concurrent.*;

try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    for (int i = 1; i <= 10; i++) {
        int id = i;
        pool.submit(() -> System.out.println("task " + id + " on " + Thread.currentThread().getName()));
    }
}   // closing the executor waits for all submitted tasks to finish
```

- `newFixedThreadPool(4)` creates an executor with four worker threads. Ten tasks are queued and the four threads work through them.
- `ExecutorService` is `AutoCloseable` (Java 19+), so try-with-resources shuts it down and waits for all submitted tasks, including queued ones, to finish. In older code you'll see `shutdown()` and `awaitTermination(...)` instead.

## Getting results: Callable and Future

A `Runnable` returns nothing. A `Callable` returns a value. Submitting one gives you a `Future`, a placeholder for a result that will arrive later:

```java
try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
    Future<Integer> f1 = pool.submit(() -> slowSquare(4));
    Future<Integer> f2 = pool.submit(() -> slowSquare(5));

    // both run at the same time; get() waits for each result
    int total = f1.get() + f2.get();
    System.out.println(total);   // 41
}

static int slowSquare(int n) throws InterruptedException {
    Thread.sleep(1000);
    return n * n;
}
```

The whole thing takes about one second, not two, because the tasks run in parallel.

`get()` blocks until the result is ready. If the task threw an exception, `get()` throws an `ExecutionException` wrapping it. `get(2, TimeUnit.SECONDS)` gives up after a timeout.

## Running many tasks

```java
List<Callable<String>> tasks = List.of(
        () -> fetch("users"),
        () -> fetch("orders"),
        () -> fetch("products"));

List<Future<String>> results = pool.invokeAll(tasks);   // waits for all
```

## Kinds of executors

| Factory method | Behavior |
|---|---|
| `newFixedThreadPool(n)` | exactly `n` threads |
| `newCachedThreadPool()` | creates threads as needed, reuses idle ones |
| `newSingleThreadExecutor()` | one thread: tasks run one at a time, in order |
| `newScheduledThreadPool(n)` | runs tasks after a delay or periodically |
| `newVirtualThreadPerTaskExecutor()` | a new virtual thread per task (Java 21+); see [Virtual threads](info:virtual-threads) |

Scheduling example:

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
scheduler.scheduleAtFixedRate(() -> System.out.println("tick"), 0, 5, TimeUnit.SECONDS);
```

## How many threads?

For CPU-heavy work, about as many threads as CPU cores (`Runtime.getRuntime().availableProcessors()`). For work that mostly waits on networks or databases, many more help; that's where virtual threads shine.

## Summary

- An `ExecutorService` runs tasks on a managed pool of threads.
- `submit` a `Runnable` or `Callable`; a `Future` holds the eventual result.
- `future.get()` waits for the result and rethrows failures as `ExecutionException`.
- Close executors (try-with-resources) so they shut down properly.
