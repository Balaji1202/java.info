# Automated testing with JUnit

How do you know your code works? You run it and check the output. But every time you change something, you'd need to re-check everything by hand. **Automated tests** do that checking for you, in seconds, as often as you like.

## What a test looks like

Suppose we have a method:

```java
public class Prices {
    public static double applyDiscount(double price, double percent) {
        if (percent < 0 || percent > 100) {
            throw new IllegalArgumentException("percent must be 0 to 100");
        }
        return price * (100 - percent) / 100;
    }
}
```

A test is another piece of code that calls it and checks the result. Java's standard testing library is **JUnit**:

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class PricesTest {

    @Test
    void appliesTenPercentDiscount() {
        double result = Prices.applyDiscount(200, 10);
        assertEquals(180, result);
    }

    @Test
    void zeroDiscountKeepsPrice() {
        assertEquals(99.5, Prices.applyDiscount(99.5, 0));
    }
}
```

- Each method marked `@Test` is one test.
- `assertEquals(expected, actual)` checks that the two values are equal. If not, the test **fails** and reports both values.
- Test classes are usually named after the class they test, plus `Test`.

Run the tests with the ▶ button next to the class or method. Green means pass, red means fail.

## Setting up JUnit

JUnit is a library, not part of the JDK, so it needs to be added to your project. In IntelliJ's simple projects, write `@Test`, press Alt+Enter on the red text and choose the option to add JUnit to the classpath. That's fine for experiments.

In real projects, libraries are managed by a build tool. With Maven or Gradle, tests live in `src/test/java`, and the dependency looks like this (Maven):

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

There's no `<version>` here because Spring Boot manages it for you. In a plain Maven project, add a `<version>` line with the current JUnit release. We'll cover this properly in [Dependencies and scopes](info:dependencies). Spring Boot projects include JUnit automatically.

## Useful assertions

```java
assertEquals(expected, actual);
assertNotEquals(a, b);
assertTrue(list.isEmpty());
assertFalse(user.isAdmin());
assertNull(result);
assertNotNull(result);

// Decimals: allow a tiny difference
assertEquals(0.3, 0.1 + 0.2, 1e-9);

// Check that code throws an error
assertThrows(IllegalArgumentException.class,
        () -> Prices.applyDiscount(100, 150));
```

The `() -> ...` in the last example is a lambda, a small piece of code passed as a value. You'll learn about lambdas in [Lambda expressions](info:lambdas); for now, read it as "run this code".

## The Arrange-Act-Assert pattern

Good tests have a clear three-part shape:

```java
@Test
void addingItemIncreasesTotal() {
    // Arrange: set up the situation
    Cart cart = new Cart();

    // Act: do the thing being tested
    cart.add("Pen", 10.0);

    // Assert: check the result
    assertEquals(10.0, cart.total());
}
```

## Test names describe behavior

A test's name should say what behavior it checks, so a failing test explains itself: `rejectsNegativeQuantity`, `emptyCartTotalIsZero`. You can also add a readable name with `@DisplayName("Empty cart has a total of zero")`.

## Testing several inputs at once

When the same check applies to many inputs, use a parameterized test (from the `junit-jupiter-params` module, included in `junit-jupiter`):

```java
@ParameterizedTest
@CsvSource({
    "200, 10, 180",
    "100, 0, 100",
    "50, 50, 25"
})
void discounts(double price, double percent, double expected) {
    assertEquals(expected, Prices.applyDiscount(price, percent));
}
```

## What to test

- The normal, expected cases.
- **Edge cases**: zero, empty lists, the largest and smallest values, `null`.
- Error cases: does invalid input produce the right exception?
- Every bug you fix. Write a test that reproduces it first, then fix it, so the bug can never silently return.

## Why bother?

Tests feel like extra work at first. They pay off because they:

- catch mistakes the moment you make them,
- let you change and improve code without fear of breaking something,
- document how code is supposed to behave, with examples that are guaranteed to be up to date.

Professional Java projects have lots of tests, and in Part 2 we'll test Spring Boot applications in [Testing Spring Boot applications](info:testing-spring).

## Summary

- JUnit is Java's standard test library. Mark test methods with `@Test`.
- Check results with `assertEquals`, `assertTrue`, `assertThrows` and friends.
- Structure tests as Arrange, Act, Assert, and name them after the behavior they check.
- Test normal cases, edge cases, error cases, and every bug you fix.
