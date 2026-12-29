`TaxRule` has a single method, so each strategy can be a lambda, kept in a map:

```java
import java.util.Map;

public class Main {
    interface TaxRule {
        double tax(double amount);
    }

    static final Map<String, TaxRule> RULES = Map.of(
            "food", amount -> amount * 0.05,
            "electronics", amount -> amount * 0.18,
            "books", amount -> 0);

    static double totalWithTax(String category, double amount) {
        TaxRule rule = RULES.get(category);
        if (rule == null) {
            throw new IllegalArgumentException("Unknown category: " + category);
        }
        return amount + rule.tax(amount);
    }

    public static void main(String[] args) {
        System.out.println(totalWithTax("food", 200));
        System.out.println(totalWithTax("electronics", 1000));
        System.out.println(totalWithTax("books", 350));
    }
}
```

Output:

```
210.0
1180.0
350.0
```

- `totalWithTax` no longer knows about any category; it looks up a strategy and uses it.
- A new category is one more line in `RULES`. In a larger application, the map could be filled from configuration, or Spring could inject one bean per rule.
- `books` returns `0` (an `int`), which is fine: the lambda's result is converted to `double` because `TaxRule.tax` returns `double`.
