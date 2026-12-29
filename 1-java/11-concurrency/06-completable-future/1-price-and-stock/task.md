importance: 4

---

# Price and stock in parallel

A product page needs a price and a stock count. Each comes from a different service, and each call takes about a second:

```java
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
```

Using `CompletableFuture`, fetch both at the same time and print:

```
pen: 10.0 (5 in stock)
```

The program should take about one second, not two.
