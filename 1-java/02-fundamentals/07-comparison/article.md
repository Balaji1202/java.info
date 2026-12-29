# Comparisons

Comparison operators compare two values and produce a `boolean`: `true` or `false`.

| Operator | Meaning |
|---|---|
| `==` | equal to |
| `!=` | not equal to |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal to |
| `<=` | less than or equal to |

```java
int age = 20;
System.out.println(age >= 18);   // true
System.out.println(age == 21);   // false
System.out.println(age != 21);   // true

boolean canVote = age >= 18;     // store the result
```

Note the difference between `=` (assignment: put a value into a variable) and `==` (comparison: are these equal?). Java usually catches mix-ups, because `if (age = 18)` doesn't produce a boolean and won't compile.

## Comparing numbers of different types

Java converts to the wider type before comparing, so this works as you'd expect:

```java
System.out.println(5 == 5.0);    // true
System.out.println(3 < 3.5);     // true
```

But be careful comparing decimals for equality. Because of tiny rounding errors, values that "should" be equal often aren't:

```java
System.out.println(0.1 + 0.2 == 0.3);   // false!
```

Compare decimals with a tolerance instead:

```java
System.out.println(Math.abs((0.1 + 0.2) - 0.3) < 1e-9);   // true
```

## Comparing strings: never use ==

This is one of the most important rules in Java:

```java
String a = "hello";
String b = new String("hello");

System.out.println(a == b);        // false!
System.out.println(a.equals(b));   // true
```

For reference types like `String`, `==` checks whether two variables point to the **same object in memory**, not whether the objects contain the same text. Two different string objects with identical text are not `==`.

To compare contents, always use `.equals()`:

```java
if (password.equals("secret")) { ... }
if (command.equalsIgnoreCase("QUIT")) { ... }   // ignores upper/lower case
```

```warn header="== on strings sometimes seems to work"
Java stores each distinct string literal only once, so `"hi" == "hi"` is `true`: both sides are the very same object. Strings that come from user input, files or calculations are new objects, so `==` on them usually gives `false` even when the text matches. Always use `equals` for strings.
```

If the variable might be `null`, put the known value first to avoid a `NullPointerException`:

```java
String input = null;
input.equals("yes");    // crashes
"yes".equals(input);    // false, no crash
```

### Ordering strings

To check alphabetical order, use `compareTo`. It returns a negative number if the first string comes first, zero if they're equal, and a positive number otherwise:

```java
"apple".compareTo("banana")   // negative: apple comes first
"pear".compareTo("pear")      // 0
```

The same `==` versus `equals` rule applies to all objects, not just strings. We'll come back to it in [equals and hashCode](info:equals-hashcode).

## Summary

- Comparison operators return `boolean`.
- `=` assigns, `==` compares.
- Don't compare decimals with `==`; use a small tolerance.
- For strings and other objects, use `.equals()`, never `==`.
