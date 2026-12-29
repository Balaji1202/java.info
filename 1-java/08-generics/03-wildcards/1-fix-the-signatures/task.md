importance: 4

---

# Fix the signatures

This doesn't compile:

```java
import java.util.List;
public class Main {
    static double total(List<Number> prices) {
        double sum = 0;
        for (Number p : prices) {
            sum += p.doubleValue();
        }
        return sum;
    }
    public static void main(String[] args) {
        List<Double> cart = List.of(19.99, 5.01);
        System.out.println(total(cart));
    }
}
```

1. Explain the error, and change only the signature of `total` so that it accepts a `List<Double>`, a `List<Integer>` or any other list of numbers.
2. Write `static void addDefaultQuantities(... target)` that adds `1`, `5` and `10` to a list. It should accept a `List<Integer>`, a `List<Number>` or a `List<Object>`.
