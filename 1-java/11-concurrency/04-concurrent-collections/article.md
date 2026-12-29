# Atomic variables and concurrent collections

The `java.util.concurrent` package provides classes that are safe to use from many threads without writing any `synchronized` code yourself.

## Atomic variables

`AtomicInteger`, `AtomicLong` and friends perform read–modify–write operations as a single, indivisible step:

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger();

count.incrementAndGet();      // ++count, atomically
count.addAndGet(5);
count.get();
count.compareAndSet(6, 10);   // set to 10 only if it's currently 6
count.updateAndGet(x -> x * 2);
```

The broken counter from the [Threads](info:threads) article becomes correct simply by using `AtomicInteger`. For a counter updated very often by many threads, `LongAdder` is even faster.

## ConcurrentHashMap

A regular `HashMap` can be corrupted if threads modify it concurrently. `ConcurrentHashMap` is designed for it:

```java
import java.util.concurrent.ConcurrentHashMap;

Map<String, Integer> hits = new ConcurrentHashMap<>();

// safe from many threads at once:
hits.merge(pageUrl, 1, Integer::sum);
hits.computeIfAbsent(userId, id -> loadProfile(id));
```

Use its atomic methods (`merge`, `compute`, `computeIfAbsent`, `putIfAbsent`). A check followed by a separate put is still a race, even on a concurrent map:

```java
// Broken: another thread can put between the check and the put
if (!map.containsKey(k)) {
    map.put(k, v);
}

// Correct
map.putIfAbsent(k, v);
```

## Other concurrent collections

| Class | Use |
|---|---|
| `CopyOnWriteArrayList` | lists that are read very often and changed rarely, like lists of listeners |
| `ConcurrentLinkedQueue` | a fast, non-blocking queue |
| `LinkedBlockingQueue`, `ArrayBlockingQueue` | queues where `take()` waits for an item and `put()` waits for space |
| `ConcurrentSkipListMap` | a sorted, concurrent map |

## Producer–consumer with a BlockingQueue

A `BlockingQueue` is a simple, safe way to pass work between threads:

```java
BlockingQueue<String> queue = new LinkedBlockingQueue<>();

Thread producer = new Thread(() -> {
    for (int i = 0; i < 5; i++) {
        queue.add("job-" + i);
    }
});

Thread consumer = new Thread(() -> {
    try {
        while (true) {
            String job = queue.take();   // waits until a job is available
            System.out.println("processing " + job);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();   // stop when interrupted
    }
});
```

The threads never touch shared variables directly; the queue handles all coordination.

## Summary

- `AtomicInteger`/`AtomicLong` make counters and simple updates thread-safe.
- `ConcurrentHashMap` is the thread-safe map; use its atomic methods like `merge`.
- `BlockingQueue` passes work safely between producer and consumer threads.
