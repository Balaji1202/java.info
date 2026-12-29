importance: 4

---

# A caching decorator

Your app gets currency exchange rates through this interface:

```java
interface ExchangeRates {
    double rate(String from, String to);
}
```

The real implementation calls a remote API, which is slow and charges per request:

```java
static class RemoteExchangeRates implements ExchangeRates {
    int calls = 0;

    public double rate(String from, String to) {
        calls++;
        System.out.println("calling remote API for " + from + "->" + to);
        return from.equals("USD") && to.equals("INR") ? 88.0 : 1.0;
    }
}
```

Write a **decorator** `CachingExchangeRates` that remembers each rate after the first call, without changing `RemoteExchangeRates`. Asking for `USD` to `INR` three times should call the remote API only once.
