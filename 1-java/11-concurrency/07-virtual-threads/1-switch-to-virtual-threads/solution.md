1. About 50 seconds. Ten threads each run one task at a time, so the 1,000 tasks go through in 100 rounds of half a second each. The threads spend almost all that time sleeping, not computing.

2. Use a virtual thread per task:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 1_000; i++) {
                executor.submit(() -> {
                    Thread.sleep(500);   // pretend to call a slow service
                    return null;
                });
            }
        }

        long ms = System.currentTimeMillis() - start;
        System.out.println("took about " + Math.round(ms / 100.0) / 10.0 + " s");
    }
}
```

Output (the exact number varies a little):

```
took about 0.5 s
```

Each task gets its own virtual thread, so all 1,000 sleeps happen at the same time. While a virtual thread sleeps, it doesn't hold on to an operating-system thread, so a few carrier threads are enough to run all of them.
