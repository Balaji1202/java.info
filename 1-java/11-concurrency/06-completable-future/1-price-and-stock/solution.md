Start both calls with `supplyAsync`, then combine them with `thenCombine`:

```java
import java.util.concurrent.CompletableFuture;

public class Main {
    static double fetchPrice(String product) {
        sleep(1000);   // pretend to call the pricing service
        return 10.0;
    }

    static int fetchStock(String product) {
        sleep(1000);   // pretend to call the warehouse service
        return 5;
    }

    static void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        CompletableFuture<Double> price = CompletableFuture.supplyAsync(() -> fetchPrice("pen"));
        CompletableFuture<Integer> stock = CompletableFuture.supplyAsync(() -> fetchStock("pen"));

        String line = price.thenCombine(stock,
                (p, s) -> "pen: " + p + " (" + s + " in stock)").join();

        System.out.println(line);
        System.out.println("took about " + (System.currentTimeMillis() - start) / 1000 + " s");
    }
}
```

Output:

```
pen: 10.0 (5 in stock)
took about 1 s
```

- Both `supplyAsync` calls return immediately, so the two services are called at the same time.
- `thenCombine` runs the lambda once both results are ready.
- `join()` at the end waits for the final string. Without it, `main` could finish before anything is printed.
