importance: 4

---

# Switch to virtual threads

This program runs 1,000 tasks that each wait half a second for a slow service:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        try (ExecutorService executor = Executors.newFixedThreadPool(10)) {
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

1. About how long does it take, and why?
2. Change one line so it takes about half a second.
