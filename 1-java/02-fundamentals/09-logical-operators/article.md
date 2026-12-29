# Logical operators

Logical operators combine booleans. There are three:

| Operator | Name | True when |
|---|---|---|
| `&&` | AND | both sides are true |
| <code>&#124;&#124;</code> | OR | at least one side is true |
| `!` | NOT | the value is false (it flips it) |

```java
int age = 25;
boolean hasTicket = true;

if (age >= 18 && hasTicket) {
    System.out.println("Come in.");
}

boolean isWeekend = day.equals("Sat") || day.equals("Sun");

if (!isWeekend) {
    System.out.println("Back to work.");
}
```

## Short-circuit evaluation

`&&` and `||` stop as soon as the answer is known:

- With `&&`, if the left side is `false`, the whole thing must be `false`, so the right side **isn't evaluated**.
- With `||`, if the left side is `true`, the whole thing must be `true`, so the right side **isn't evaluated**.

This is very useful for guarding against errors:

```java
String name = null;

if (name != null && name.length() > 3) {
    // safe: if name is null, name.length() is never called
}
```

If the order were reversed, `name.length()` would run first and crash with a `NullPointerException`.

## Precedence

`!` binds tightest, then `&&`, then `||`. So:

```java
a || b && c     // means  a || (b && c)
```

Use parentheses when you mix `&&` and `||`, so nobody has to remember this.

## Simplifying conditions

A few patterns keep conditions readable:

```java
// Instead of comparing a boolean with true/false...
if (isMember == true) { }   // redundant
if (isMember) { }           // better

if (isMember == false) { }  // redundant
if (!isMember) { }          // better

// Give complex conditions a name
boolean canCheckout = cart.size() > 0 && user != null && !user.isBlocked();
if (canCheckout) { ... }
```

```smart header="& and |"
Java also has single `&` and `|`. On booleans they mean AND and OR **without** short-circuiting: both sides always run. On integers they work bit by bit. You'll rarely need them; use `&&` and `||` for conditions.
```

## Summary

- `&&` (and), `||` (or), `!` (not) combine booleans.
- `&&` and `||` short-circuit, which lets you write safe checks like `x != null && x.isValid()`.
- Name complex conditions with a boolean variable.
