importance: 5

---

# The key that got lost

What does this program print, and why?

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    static class Sku {
        final String code;

        Sku(String code) { this.code = code; }

        @Override
        public boolean equals(Object o) {
            return o instanceof Sku other && code.equals(other.code);
        }
    }

    public static void main(String[] args) {
        Map<Sku, Integer> stock = new HashMap<>();
        stock.put(new Sku("PEN-01"), 40);

        System.out.println(stock.get(new Sku("PEN-01")));
        System.out.println(stock.containsKey(new Sku("PEN-01")));
    }
}
```

Fix `Sku` so the program prints `40` and `true`.
