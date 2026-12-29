Use a `Semaphore` with three permits. Two `AtomicInteger`s count how many tasks are inside, and the maximum seen:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final Semaphore permits = new Semaphore(3);
    static final AtomicInteger inside = new AtomicInteger();
    static final AtomicInteger maxInside = new AtomicInteger();

    static void callReportService() throws InterruptedException {
        permits.acquire();
        try {
            int now = inside.incrementAndGet();
            maxInside.accumulateAndGet(now, Math::max);
            Thread.sleep(100);   // pretend to wait for the slow service
            inside.decrementAndGet();
        } finally {
            permits.release();
        }
    }

    public static void main(String[] args) {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 20; i++) {
                executor.submit(() -> {
                    callReportService();
                    return null;   // returning a value makes this a Callable, which may throw
                });
            }
        }
        System.out.println("most calls at once: " + maxInside.get());
    }
}
```

Output:

```
most calls at once: 3
```

- `acquire()` takes a permit, waiting if all three are in use; `release()` in `finally` gives it back even if the call fails.
- The counting happens inside the `try`, so at most three tasks can be there at once.
- `accumulateAndGet(now, Math::max)` updates the maximum atomically. A separate read, compare and write could miss a value when two tasks update it at the same moment.
- The 20 tasks take about 0.7 seconds in total: seven rounds of at most three calls, 100 ms each.
