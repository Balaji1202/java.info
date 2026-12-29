Submit three `Callable`s to a pool with three threads, then collect the results with `get()`:

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class Main {
    static double priceFrom(String supplier) throws InterruptedException {
        Thread.sleep(1000);   // pretend to call the supplier's API
        return switch (supplier) {
            case "alpha" -> 120.0;
            case "beta" -> 95.5;
            default -> 110.0;
        };
    }

    public static void main(String[] args) throws Exception {
        long start = System.currentTimeMillis();

        try (ExecutorService pool = Executors.newFixedThreadPool(3)) {
            Future<Double> a = pool.submit(() -> priceFrom("alpha"));
            Future<Double> b = pool.submit(() -> priceFrom("beta"));
            Future<Double> c = pool.submit(() -> priceFrom("gamma"));

            double cheapest = Math.min(a.get(), Math.min(b.get(), c.get()));
            System.out.println("cheapest: " + cheapest);
        }

        long seconds = (System.currentTimeMillis() - start) / 1000;
        System.out.println("took about " + seconds + " s");
    }
}
```

Output:

```
cheapest: 95.5
took about 1 s
```

- Each lambda returns a value, so it's a `Callable<Double>`, and `submit` returns a `Future<Double>`. Because `Callable.call()` may throw checked exceptions, the lambdas can call `priceFrom` even though it throws `InterruptedException`.
- All three tasks are submitted before the first `get()`, so they run at the same time. `get()` only waits for results that are already being computed.
- If we called `pool.submit(...).get()` for each supplier in turn, each call would wait for its result before the next one started, and the program would take three seconds.
