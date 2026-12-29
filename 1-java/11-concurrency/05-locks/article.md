# Locks and thread coordination

`synchronized` (see [Shared state and synchronization](info:synchronization)) covers the basic case: one thread at a time. The `java.util.concurrent` package has more flexible tools for situations where that isn't enough, and for making threads wait for each other.

## ReentrantLock

A `ReentrantLock` does what `synchronized` does, with extra options:

```java
import java.util.concurrent.locks.ReentrantLock;

public class Inventory {
    private final ReentrantLock lock = new ReentrantLock();
    private int stock = 10;

    public boolean reserve(int qty) {
        lock.lock();
        try {
            if (stock < qty) {
                return false;
            }
            stock -= qty;
            return true;
        } finally {
            lock.unlock();     // always unlock in finally
        }
    }
}
```

The `try`/`finally` is essential: if the code inside throws and the lock is never released, every other thread waits forever.

What it adds over `synchronized`:

- **`tryLock()`**: try to acquire the lock, and give up instead of waiting if it's taken.
- **`tryLock(2, TimeUnit.SECONDS)`**: wait at most this long. A good way to avoid hanging forever in a deadlock.
- **Interruptible waiting** with `lockInterruptibly()`.
- **Fairness**: `new ReentrantLock(true)` hands the lock out in arrival order.

"Reentrant" means the thread holding the lock can acquire it again (for example, when one locked method calls another) without blocking itself. `synchronized` is reentrant too.

## ReadWriteLock

When data is read often and changed rarely, many readers could safely run at once. A `ReadWriteLock` allows any number of readers **or** one writer:

```java
private final ReadWriteLock rw = new ReentrantReadWriteLock();
private Map<String, String> settings = new HashMap<>();

public String get(String key) {
    rw.readLock().lock();
    try {
        return settings.get(key);
    } finally {
        rw.readLock().unlock();
    }
}

public void reload(Map<String, String> fresh) {
    rw.writeLock().lock();
    try {
        settings = new HashMap<>(fresh);
    } finally {
        rw.writeLock().unlock();
    }
}
```

Often an even simpler design works: keep an immutable map in a `volatile` field and replace it as a whole on reload.

## Waiting for other threads

### CountDownLatch: wait until N things have happened

```java
CountDownLatch ready = new CountDownLatch(3);

for (String service : List.of("db", "cache", "search")) {
    Thread.startVirtualThread(() -> {
        connect(service);            // connect() stands for your own setup code
        ready.countDown();           // one more is done
    });
}

ready.await();                       // blocks until the count reaches zero
System.out.println("All services connected");
```

### Semaphore: limit how many at once

A semaphore holds a number of permits. Threads take one before doing the work and give it back after. Use it to stop thousands of tasks from hitting a fragile resource at the same time:

```java
Semaphore permits = new Semaphore(10);   // at most 10 concurrent calls

void callPartnerApi(Request r) throws InterruptedException {
    permits.acquire();
    try {
        partnerClient.send(r);
    } finally {
        permits.release();
    }
}
```

This pairs well with [virtual threads](info:virtual-threads), where you can have a huge number of tasks but the systems you call can't handle them all at once.

## ThreadLocal

A `ThreadLocal` holds a separate value for each thread. Frameworks use it to remember "the current request", "the current transaction" or "the current user" without passing it to every method. Spring Security's `SecurityContextHolder` works this way by default.

```java
private static final ThreadLocal<String> requestId = new ThreadLocal<>();

requestId.set("req-42");
...
log.info("handling {}", requestId.get());
requestId.remove();   // clean up: threads in pools are reused!
```

Forgetting `remove()` in a thread pool leaks the value into the next task that runs on that thread. Java 25 finalizes **scoped values** (`ScopedValue`), a safer alternative whose value is bound for a block of code and disappears automatically when it ends. See [Structured concurrency](info:structured-concurrency).

## Which tool?

| Need | Use |
|---|---|
| a counter or simple flag | `AtomicInteger`, `volatile` |
| a thread-safe map | `ConcurrentHashMap` |
| a short critical section | `synchronized` |
| timeouts or `tryLock` | `ReentrantLock` |
| many readers, few writers | `ReadWriteLock` or immutable snapshots |
| wait for N events | `CountDownLatch` |
| limit concurrency | `Semaphore` |
| pass work between threads | `BlockingQueue` |

Higher-level tools are less error-prone. Reach for locks only when the simpler options don't fit.

## Summary

- `ReentrantLock` adds `tryLock`, timeouts and fairness to what `synchronized` does; always unlock in `finally`.
- `ReadWriteLock` lets many readers share access while writers get exclusive access.
- `CountDownLatch` waits for events; `Semaphore` limits concurrency.
- `ThreadLocal` stores per-thread values; always `remove()` them in pooled threads.
