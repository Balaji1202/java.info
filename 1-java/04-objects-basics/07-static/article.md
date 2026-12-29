# Static fields and methods

Most fields and methods belong to individual objects: each account has its own balance. Sometimes, though, something belongs to the **class as a whole**. That's what `static` means.

## Static fields

A static field has **one copy shared by all objects** of the class (and it exists even if there are no objects):

```java
public class BankAccount {
    private static int accountsCreated = 0;   // shared

    private final String owner;               // one per object

    public BankAccount(String owner) {
        this.owner = owner;
        accountsCreated++;
    }

    public static int getAccountsCreated() {
        return accountsCreated;
    }
}

new BankAccount("Asha");
new BankAccount("Ravi");
System.out.println(BankAccount.getAccountsCreated());   // 2
```

Static members are accessed through the **class name**: `BankAccount.getAccountsCreated()`, not through an object.

```warn header="Use mutable static fields sparingly"
A changeable static field is effectively a global variable: any code anywhere can change it. That makes programs hard to reason about and causes bugs when multiple threads run at once. Prefer passing objects around explicitly.
```

## Constants

The most common use of `static` is for **constants**, combined with `final`:

```java
public class Shipping {
    public static final double FREE_SHIPPING_THRESHOLD = 500.0;
    public static final int MAX_WEIGHT_KG = 30;
}

if (total >= Shipping.FREE_SHIPPING_THRESHOLD) { ... }
```

`static final` fields that hold simple values are named in `UPPER_SNAKE_CASE`. You've used built-in ones already: `Math.PI`, `Integer.MAX_VALUE`.

## Static methods

A static method doesn't work on any particular object. It has no `this` and can't access instance fields. It just takes inputs and produces an output:

```java
public class Temperature {
    public static double celsiusToFahrenheit(double c) {
        return c * 9 / 5 + 32;
    }
}

double f = Temperature.celsiusToFahrenheit(25);   // 77.0
```

You've used many static methods: `Math.max`, `Integer.parseInt`, `String.valueOf`. And `main` is static so the JVM can call it without creating an object first.

### When should a method be static?

Make a method static when it doesn't need any object's state: pure calculations, conversions, and helper functions. Classes that contain only static helpers are called **utility classes**:

```java
public final class StringUtils {
    private StringUtils() { }   // private constructor: no objects of this class

    public static boolean isNullOrBlank(String s) {
        return s == null || s.isBlank();
    }
}
```

If a method reads or changes an object's fields, it should be an instance method.

### Static methods can't use instance members

```java
public class Counter {
    private int count;

    public static void reset() {
        count = 0;   // error: non-static variable count cannot be referenced from a static context
    }
}
```

Which counter's `count`? There's no object, so the question has no answer. You'll see this error message often while learning. It almost always means you meant to call the method on an object, or the method shouldn't be static.

## Static factory methods

A common pattern is a static method that creates objects, as an alternative to a constructor:

```java
public class Money {
    private final long paise;

    private Money(long paise) { this.paise = paise; }

    public static Money ofRupees(double rupees) {
        return new Money(Math.round(rupees * 100));
    }

    public static Money zero() {
        return new Money(0);
    }
}

Money price = Money.ofRupees(19.99);
```

Unlike constructors, factory methods have descriptive names. The standard library uses this pattern widely: `List.of(...)`, `LocalDate.of(2026, 1, 15)`, `Optional.empty()`.

## Static imports

If you use a class's static members a lot, you can import them so you don't need the class name:

```java
import static java.lang.Math.max;
import static java.lang.Math.PI;

double r = max(2.0, 3.0) * PI;
```

This is common in tests (`assertEquals` is a static import). Elsewhere, use it sparingly, since the class name helps readers know where a method comes from.

## Summary

- `static` members belong to the class, not to individual objects.
- `static final` is for constants: `MAX_SIZE`, `Math.PI`.
- Static methods have no `this` and can't use instance fields; use them for stateless helpers.
- Static factory methods like `List.of(...)` are a named alternative to constructors.
