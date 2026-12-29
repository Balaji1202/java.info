# Numbers

You've used `int` and `double` already. This article covers the details you'll need in real programs: precision, rounding, money, and very large numbers.

## Writing number literals

```java
int million = 1_000_000;         // underscores for readability
long big = 10_000_000_000L;      // L for long
double d = 1.5;
double sci = 2.5e6;              // 2,500,000
float f = 1.5f;                  // f for float
int hex = 0xFF;                  // 255, hexadecimal
int bin = 0b1010;                // 10, binary
```

## Floating-point imprecision

`double` stores numbers in binary. Just as 1/3 can't be written exactly in decimal (0.333…), most decimal fractions like 0.1 can't be stored exactly in binary:

```java
System.out.println(0.1 + 0.2);         // 0.30000000000000004
System.out.println(1.1 * 3);           // 3.3000000000000003
```

For scientific calculations, measurements and graphics, this tiny error doesn't matter. For money, it's unacceptable.

## BigDecimal for exact decimals

`BigDecimal` represents decimal numbers exactly:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

BigDecimal price = new BigDecimal("19.99");
BigDecimal qty = new BigDecimal("3");
BigDecimal total = price.multiply(qty);           // 59.97, exactly

BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
System.out.println(a.add(b));                     // 0.3
```

Things to know about `BigDecimal`:

- **Create it from a string**, not a double. `new BigDecimal(0.1)` captures the imprecise double: `0.1000000000000000055511151231257827…`. `new BigDecimal("0.1")` is exact. `BigDecimal.valueOf(0.1)` also works.
- **Use methods, not operators**: `add`, `subtract`, `multiply`, `divide`. `+` doesn't work on objects.
- **It's immutable**: `price.add(tax)` returns a new value; it doesn't change `price`.
- **Division needs a rounding rule** when the result doesn't terminate:

```java
BigDecimal ten = new BigDecimal("10");
ten.divide(new BigDecimal("3"));                          // ArithmeticException
ten.divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP); // 3.33
```

- **Compare with `compareTo`**, not `equals`. `equals` also compares the scale (number of decimal places), so `2.0` and `2.00` aren't `equals`:

```java
new BigDecimal("2.0").equals(new BigDecimal("2.00"))      // false
new BigDecimal("2.0").compareTo(new BigDecimal("2.00"))   // 0, meaning equal
```

An alternative for money is to store whole numbers of the smallest unit (paise, cents) in a `long`, and only format with a decimal point for display.

## Rounding

```java
Math.round(2.5)     // 3
Math.round(-2.5)    // -2   (rounds toward positive infinity on .5)
Math.floor(2.7)     // 2.0
Math.ceil(2.1)      // 3.0

// Round to 2 decimals for display: format it
String s = String.format("%.2f", 3.14159);   // "3.14"

// Round to 2 decimals as a value: BigDecimal
BigDecimal r = new BigDecimal("3.14159").setScale(2, RoundingMode.HALF_UP);  // 3.14
```

## Special double values

```java
System.out.println(1.0 / 0);      // Infinity
System.out.println(-1.0 / 0);     // -Infinity
System.out.println(0.0 / 0);      // NaN ("not a number")
System.out.println(1 / 0);        // ArithmeticException: integer division by zero
```

`NaN` is not equal to anything, even itself: `Double.NaN == Double.NaN` is `false`. Check for it with `Double.isNaN(x)`.

## BigInteger for huge whole numbers

When even `long` isn't big enough, `BigInteger` handles integers of any size:

```java
import java.math.BigInteger;

BigInteger factorial = BigInteger.ONE;
for (int i = 1; i <= 50; i++) {
    factorial = factorial.multiply(BigInteger.valueOf(i));
}
System.out.println(factorial);
// 30414093201713378043612608166064768844377641568960512000000000000
```

## Formatting numbers for people

```java
String.format("%,d", 1234567)           // "1,234,567"
String.format("%.1f%%", 12.345)         // "12.3%"

import java.text.NumberFormat;
import java.util.Locale;

NumberFormat inr = NumberFormat.getCurrencyInstance(Locale.of("en", "IN"));
inr.format(1234567.5)                   // "₹1,234,567.50"
```

`NumberFormat` uses each locale's currency symbol and separators. It doesn't support India's lakh-and-crore grouping (`12,34,567`); for that, use the ICU4J library.

## Summary

- `double` is approximate; don't use it for money.
- `BigDecimal` is exact. Create it from strings, use `add`/`multiply`, give `divide` a rounding mode, and compare with `compareTo`.
- `BigInteger` handles arbitrarily large integers.
- Use `String.format` or `NumberFormat` to present numbers to people.
