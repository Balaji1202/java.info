# Basic operators, math

An **operator** takes one or more values and produces a result. You already know most of them from school.

## Arithmetic

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | addition | `7 + 2` | `9` |
| `-` | subtraction | `7 - 2` | `5` |
| `*` | multiplication | `7 * 2` | `14` |
| `/` | division | `7 / 2` | `3` (integer division!) |
| `%` | remainder | `7 % 2` | `1` |

The **remainder** operator `%` (also called modulo) is more useful than it looks:

```java
boolean isEven = n % 2 == 0;     // even numbers leave no remainder
int lastDigit = 1234 % 10;       // 4
int minutes = 135 % 60;          // 15 (135 minutes = 2 hours 15 minutes)
int hours = 135 / 60;            // 2
```

### Precedence

Multiplication, division and remainder (`*`, `/`, `%`) happen before addition and subtraction, just like in math:

```java
int result = 2 + 3 * 4;      // 14, not 20
int other = (2 + 3) * 4;     // 20
```

When in doubt, add parentheses. They cost nothing and make intent clear.

## Assignment shortcuts

Updating a variable based on its current value is so common that there's a shorthand:

```java
int score = 10;
score += 5;   // same as score = score + 5;   → 15
score -= 3;   // score = score - 3;           → 12
score *= 2;   // score = score * 2;           → 24
score /= 4;   // score = score / 4;           → 6
score %= 4;   // score = score % 4;           → 2
```

## Increment and decrement

Adding or subtracting 1 has an even shorter form:

```java
int count = 0;
count++;   // count is now 1
count++;   // 2
count--;   // 1
```

You'll see `i++` constantly in loops.

There's a subtle difference between `count++` (postfix) and `++count` (prefix) when you use the result in the same expression:

```java
int a = 5;
int b = a++;   // b gets the OLD value (5), then a becomes 6
int c = ++a;   // a becomes 7 first, then c gets the NEW value (7)
```

Code that depends on this difference is hard to read. Prefer using `++` as a statement on its own line.

## Overflow

Each integer type has a maximum value. Go past it, and the number silently wraps around to the most negative value:

```java
int max = Integer.MAX_VALUE;   // 2147483647
System.out.println(max + 1);   // -2147483648
```

No error, just a wrong answer. If numbers might get large, use `long`. If you want an error instead of a silent wrap, use `Math.addExact(a, b)`, which throws an exception on overflow.

## The Math class

For anything beyond basic arithmetic, Java's `Math` class has you covered:

```java
Math.max(3, 8)        // 8
Math.min(3, 8)        // 3
Math.abs(-5)          // 5
Math.pow(2, 10)       // 1024.0
Math.sqrt(16)         // 4.0
Math.round(2.5)       // 3
Math.floor(2.7)       // 2.0  (round down)
Math.ceil(2.1)        // 3.0  (round up)
Math.random()         // a random double from 0.0 (inclusive) to 1.0 (exclusive)
Math.PI               // 3.141592653589793
```

To get a random whole number in a range, `Random` is clearer:

```java
import java.util.Random;

int dice = new Random().nextInt(1, 7);   // 1 to 6 (the upper bound is exclusive)
```

## Summary

- `+ - * /` work as expected, but `int / int` drops the remainder. `%` gives the remainder.
- `+=`, `-=`, `++`, `--` are shorthands for updating a variable.
- Integers silently overflow; use `long` for large values.
- `Math` has `max`, `min`, `abs`, `pow`, `sqrt`, `round` and more.
