importance: 4

---

# Ask three suppliers at once

Getting a price from a supplier takes about a second:

```java
static double priceFrom(String supplier) throws InterruptedException {
    Thread.sleep(1000);   // pretend to call the supplier's API
    return switch (supplier) {
        case "alpha" -> 120.0;
        case "beta" -> 95.5;
        default -> 110.0;
    };
}
```

Write a program that asks the suppliers `"alpha"`, `"beta"` and `"gamma"` for a price **in parallel**, using an `ExecutorService`, and prints the cheapest price. The whole program should take about one second, not three.
