`submit` has two versions: one takes a `Callable`, the other a `Runnable`. Java picks one based on the lambda:

- The first lambda **returns a value**, so it's a `Callable<Integer>`. `Callable.call()` is declared `throws Exception`, so code inside it may throw checked exceptions like `InterruptedException`.
- The second lambda returns nothing, so it can only be a `Runnable`. `Runnable.run()` doesn't declare any checked exceptions, so `Thread.sleep` must be handled inside the lambda.

Two ways to fix the second one. Catch the exception:

```java
executor.submit(() -> {
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();   // keep the "interrupted" flag set
    }
});
```

Or turn it into a `Callable` by returning something:

```java
executor.submit(() -> {
    Thread.sleep(1000);
    return null;
});
```

The second form is shorter, and the exception isn't lost: if the task is interrupted, the `Future`'s `get()` throws an `ExecutionException` that wraps it.
