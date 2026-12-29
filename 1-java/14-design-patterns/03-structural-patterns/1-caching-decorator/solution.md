The decorator implements the same interface, wraps another `ExchangeRates`, and only calls it on a cache miss:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    interface ExchangeRates {
        double rate(String from, String to);
    }

    // the slow, real implementation (simulated)
    static class RemoteExchangeRates implements ExchangeRates {
        int calls = 0;

        public double rate(String from, String to) {
            calls++;
            System.out.println("calling remote API for " + from + "->" + to);
            return from.equals("USD") && to.equals("INR") ? 88.0 : 1.0;
        }
    }

    static class CachingExchangeRates implements ExchangeRates {
        private final ExchangeRates inner;
        private final Map<String, Double> cache = new HashMap<>();

        CachingExchangeRates(ExchangeRates inner) {
            this.inner = inner;
        }

        @Override
        public double rate(String from, String to) {
            return cache.computeIfAbsent(from + "->" + to, key -> inner.rate(from, to));
        }
    }

    public static void main(String[] args) {
        RemoteExchangeRates remote = new RemoteExchangeRates();
        ExchangeRates rates = new CachingExchangeRates(remote);

        System.out.println(rates.rate("USD", "INR"));
        System.out.println(rates.rate("USD", "INR"));
        System.out.println(rates.rate("USD", "INR"));
        System.out.println("remote calls: " + remote.calls);
    }
}
```

Output:

```
calling remote API for USD->INR
88.0
88.0
88.0
remote calls: 1
```

- Code that uses `ExchangeRates` doesn't know or care that there's a cache. You could stack more decorators, such as logging or retries, in the same way.
- `computeIfAbsent` calls the lambda only when the key is missing, and stores its result.
- A real cache would also need to expire old rates, and a `HashMap` isn't safe to use from several threads. In a Spring application, `@Cacheable` gives you this decorator for free, built with a [proxy](info:proxies-aop).
