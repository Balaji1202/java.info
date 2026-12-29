# Comments and Javadoc

Comments explain code to humans. Used well, they save hours. Used badly, they clutter the code or, worse, mislead.

## Good comments explain *why*

The code already says *what* it does. A comment should explain what the code can't: the reason behind it.

```java
// Bad: repeats the code
i++; // increment i

// Good: explains a non-obvious decision
// The payment provider rejects amounts below 1 rupee, so we round up tiny charges.
long amount = Math.max(amountInPaise, 100);
```

Other good uses:

- Explaining a workaround: `// Retry once: the API sometimes returns 503 on the first call after deploy.`
- Warning about consequences: `// Changing this format breaks the mobile app's parser.`
- Linking to a reference: `// Algorithm from RFC 6238, section 4.`
- `// TODO:` notes for unfinished work. IntelliJ collects them in its **TODO** panel.

## If you need a comment to explain *what*, improve the code

Often a comment is a sign that the code could be clearer:

```java
// check if the user can get free shipping
if (user.orders().size() > 10 && cart.total() > 500) { ... }
```

Name the idea instead:

```java
boolean qualifiesForFreeShipping = user.orders().size() > 10 && cart.total() > 500;
if (qualifiesForFreeShipping) { ... }
```

Or extract a method called `qualifiesForFreeShipping(user, cart)`. Now the code says it, and code can't go out of date the way a comment can.

## Don't leave commented-out code

Old code left in comments confuses readers ("is this needed? why was it disabled?"). Delete it. Version control (git) remembers it if you ever need it back.

## Javadoc comments

Java has a special comment format for documenting classes and methods: it starts with `/**`.

```java
/**
 * Calculates the price after applying a percentage discount.
 *
 * @param price    the original price; must not be negative
 * @param percent  the discount, from 0 to 100
 * @return the discounted price
 * @throws IllegalArgumentException if percent is outside 0 to 100
 */
public static double applyDiscount(double price, double percent) {
    if (percent < 0 || percent > 100) {
        throw new IllegalArgumentException("percent must be 0 to 100");
    }
    return price * (100 - percent) / 100;
}
```

Common tags:

| Tag | Describes |
|---|---|
| `@param name` | a parameter |
| `@return` | the return value |
| `@throws Type` | an exception the method may throw |
| `@see` | a related class or method |
| `{@code text}` | inline code formatting |
| `{@link Type#method}` | a clickable link to another element |

Javadoc comments do two things:

1. IntelliJ shows them when you hover over a method or press F1/Ctrl+Q, anywhere it's used.
2. The `javadoc` tool turns them into HTML documentation, the same format as the official Java API docs.

Since Java 23 you can also write Javadoc in **Markdown**, using `///` at the start of each line:

```java
/// Calculates the price after applying a percentage discount.
///
/// @param price the original price
/// @return the discounted price
```

Write Javadoc for public methods that others will call, especially in libraries and shared code. For small private helpers, a good name is usually enough.

## Summary

- Comment *why*, not *what*.
- If you need a comment to explain what code does, try better names or a new method first.
- Delete commented-out code.
- Use `/** ... */` Javadoc for public APIs, with `@param`, `@return` and `@throws`.
