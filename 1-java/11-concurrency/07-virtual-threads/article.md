# Virtual threads

Server applications spend most of their time **waiting**: for a database query, an HTTP call to another service, a file read. Classic Java threads are expensive (each takes about a megabyte of memory and is managed by the operating system), so a server can only have a few thousand of them. When they're all waiting, new requests have to queue, even though the CPU is idle.

**Virtual threads** (Java 21+) solve this. They're lightweight threads managed by the JVM, cheap enough to create **millions**.

## Using virtual threads

```java
Thread.startVirtualThread(() -> System.out.println("hello from a virtual thread"));

Thread t = Thread.ofVirtual().name("worker").start(() -> doWork());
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

With a pool of 200 platform threads, the same work would take about 50 seconds.

## How it works

When a virtual thread blocks (sleeping, waiting for I/O), the JVM parks it and frees the underlying operating-system thread to run another virtual thread. When the data arrives, the virtual thread resumes. Your code looks like normal, simple, blocking code, but it scales like complex asynchronous code.

```java
// Plain, readable, sequential code
User user = userClient.fetch(id);           // blocks: fine on a virtual thread
List<Order> orders = orderRepo.findBy(id);  // blocks: fine
return new Profile(user, orders);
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
- **Avoid `ThreadLocal` caches** of expensive objects. With millions of threads, you'd get millions of copies.

## Summary

- Virtual threads are lightweight JVM-managed threads; you can have millions.
- They let simple blocking code scale for I/O-heavy workloads like web servers.
- Use `Executors.newVirtualThreadPerTaskExecutor()` or Spring Boot's `spring.threads.virtual.enabled=true`.
- They don't speed up CPU-bound work, and shouldn't be pooled.
