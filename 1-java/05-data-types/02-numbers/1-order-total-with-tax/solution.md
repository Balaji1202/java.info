```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class Main {
    public static void main(String[] args) {
        BigDecimal price = new BigDecimal("199.99");
        int quantity = 3;
        BigDecimal taxRate = new BigDecimal("0.18");

        BigDecimal subtotal = price.multiply(BigDecimal.valueOf(quantity));
        BigDecimal tax = subtotal.multiply(taxRate).setScale(2, RoundingMode.HALF_UP);
        BigDecimal total = subtotal.add(tax);

        System.out.println("Subtotal: " + subtotal);
        System.out.println("Tax:      " + tax);
        System.out.println("Total:    " + total);
    }
}
```

- Prices and the tax rate are created from strings, so they're exact.
- `BigDecimal.valueOf(quantity)` turns the `int` into a `BigDecimal`, because you can't multiply a `BigDecimal` by an `int` directly.
- 599.97 × 0.18 is exactly 107.9946. `setScale(2, RoundingMode.HALF_UP)` rounds it to 107.99.

With `double`, `199.99 * 3` gives `599.97` only by luck of rounding, and the errors grow as you add more items. For money, `BigDecimal` (or whole paise in a `long`) is the safe choice.
