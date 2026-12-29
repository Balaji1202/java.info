# Virtual threads

Server applications spend most of their time **waiting**: for a database query, an HTTP call to another service, a file read. Classic Java threads, called **platform threads**, are expensive: each one is an operating-system thread, and each reserves memory for its stack up front (by default typically about 1 MB on 64-bit systems, though the exact figure depends on the platform and settings), so a server can only have a few thousand of them. When they're all waiting, new requests have to queue, even though the CPU is idle.

**Virtual threads** (Java 21+) solve this. They're lightweight threads managed by the JVM, cheap enough to create **millions**.

## Using virtual threads

```java
Thread.startVirtualThread(() -> System.out.println("hello from a virtual thread"));

Thread t = Thread.ofVirtual().name("worker").start(() -> doWork());   // doWork() stands for your own code
t.join();
```

Most often, you'll use an executor that creates one virtual thread per task:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        int id = i;
        executor.submit(() -> {
            Thread.sleep(1000);         // pretend to wait for a network call
            return id;
        });
    }
}   // all 10,000 tasks finish in about one second
```

A few things make this work:

- `ExecutorService` is `AutoCloseable` since Java 19, so it can go in a try-with-resources. Its `close()` waits until every submitted task has finished. That's why the comment after the closing brace can say the tasks are done.
- The lambda calls `Thread.sleep`, which throws the checked `InterruptedException`, yet there's no `try`/`catch`. That compiles because the lambda **returns a value** (`return id;`), so Java treats it as a `Callable`, and `Callable.call()` is allowed to throw checked exceptions. A lambda that returns nothing is a `Runnable`, whose `run()` can't throw them; without the `return`, you'd need to catch `InterruptedException` yourself.

With a pool of 200 platform threads, the same work would take about 50 seconds (10,000 tasks ÷ 200 threads × 1 second).

## How it works

When a virtual thread blocks (sleeping, waiting for I/O), the JVM parks it and frees the underlying operating-system thread to run another virtual thread. When the data arrives, the virtual thread resumes. Your code looks like normal, simple, blocking code, but it scales like complex asynchronous code.

```java
// Plain, readable, sequential code
// (userClient and orderRepo stand for your own HTTP client and database code)
User user = userClient.fetch(id);           // blocks: fine on a virtual thread
List<Order> orders = orderRepo.findBy(id);  // blocks: fine
return new Profile(user, orders);
```

## Pinning

Sometimes a virtual thread can't let go of its operating-system thread (its **carrier**) while it waits. It is then **pinned**: the carrier stays blocked too, and if this happens to many virtual threads at once, you lose the scalability benefit.

In Java 25, a virtual thread is pinned mainly when it blocks while running native code, such as a call through JNI or the Foreign Function & Memory API, and in a few rare cases such as waiting for a class to finish initializing. Ordinary blocking inside `synchronized` code does **not** pin it.

```warn header="Older advice about synchronized"
On Java 21 to 23, blocking inside a `synchronized` block or method **did** pin the virtual thread. That's why older articles advise replacing `synchronized` with `ReentrantLock` in code that runs on virtual threads. Java 24 removed this limitation (JEP 491), so on Java 25 you can use `synchronized` normally.
```

## In Spring Boot

Spring Boot can run each incoming web request on a virtual thread with one setting:

```properties
spring.threads.virtual.enabled=true
```

## Things to know

- **Don't pool virtual threads.** They're cheap; create one per task.
- **They don't make CPU-heavy work faster.** They help when threads wait, not when they compute.
- **Limit access to scarce resources** explicitly. With unlimited threads, you could open 10,000 database connections. Connection pools and a `Semaphore` keep that in check.
- **Avoid `ThreadLocal` caches** of expensive objects. With millions of threads, you'd get millions of copies. To share a value with the code a task calls, look at scoped values in [Structured concurrency](info:structured-concurrency).

## Summary

- Virtual threads are lightweight JVM-managed threads; you can have millions.
- They let simple blocking code scale for I/O-heavy workloads like web servers.
- Use `Executors.newVirtualThreadPerTaskExecutor()` or Spring Boot's `spring.threads.virtual.enabled=true`.
- They don't speed up CPU-bound work, and shouldn't be pooled.
- In Java 25, `synchronized` no longer pins a virtual thread to its carrier; on Java 21–23 it did.
