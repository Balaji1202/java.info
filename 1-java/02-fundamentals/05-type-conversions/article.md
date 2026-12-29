# Type conversions

Sometimes you have a value of one type and need it as another: a whole number as a decimal, a decimal rounded down to a whole number, or text typed by a user turned into a number.

## Widening: automatic and safe

Java converts automatically from a "smaller" type to a "bigger" one, where the value always fits:

```java
int count = 42;
long bigCount = count;     // int → long, automatic
double asDecimal = count;  // int → double, automatic: 42.0
```

The order is `byte → short → int → long → float → double`. Going right is always allowed. (One small catch: a very large `int` or `long` turned into a `float` or `double` stays roughly right but may lose its last few digits, because those types store only about 7 or 15 significant digits.)

## Narrowing: you must ask for it (casting)

Going the other way can lose information, so Java makes you say so explicitly with a **cast**: the target type in parentheses.

```java
double price = 19.99;
int whole = (int) price;    // 19: the decimal part is cut off, not rounded
```

```java
long big = 3_000_000_000L;
int squeezed = (int) big;   // -1294967296: doesn't fit, so it wraps around!
```

A cast tells the compiler "I know what I'm doing." It's your responsibility to make sure the value fits.

To round instead of cutting off, use `Math.round`:

```java
long rounded = Math.round(19.99);   // 20
```

## Integer division

This surprises everyone once:

```java
int a = 7;
int b = 2;
System.out.println(a / b);   // 3, not 3.5!
```

When both sides are integers, Java does **integer division** and discards the remainder. To get a decimal result, make at least one side a `double`:

```java
System.out.println((double) a / b);   // 3.5
System.out.println(7.0 / 2);          // 3.5
```

## Strings to numbers and back

Text and numbers are completely different types. You can't cast between them; use methods instead.

**Number to String:**

```java
int age = 30;
String s1 = String.valueOf(age);   // "30"
String s2 = "" + age;              // also "30": joining with a string converts
String s3 = Integer.toString(age); // "30"
```

**String to number:**

```java
int n = Integer.parseInt("42");          // 42
double d = Double.parseDouble("3.14");   // 3.14
long l = Long.parseLong("9000000000");
```

If the text isn't a valid number, parsing throws an error:

```java
int bad = Integer.parseInt("forty-two");  // NumberFormatException
int alsoBad = Integer.parseInt(" 42 ");   // NumberFormatException: spaces aren't allowed
int fixed = Integer.parseInt(" 42 ".strip()); // 42
```

You'll learn how to handle these errors gracefully in [Exceptions](info:exceptions).

## Joining strings and numbers

When you use `+` with a `String` on either side, Java converts the other side to text and joins them:

```java
System.out.println("Total: " + 10);        // Total: 10
System.out.println("Total: " + 10 + 5);    // Total: 105  (left to right: text + 10, then + 5)
System.out.println("Total: " + (10 + 5));  // Total: 15
System.out.println(10 + 5 + " items");     // 15 items  (numbers added first)
```

Evaluation goes left to right. Use parentheses whenever you mix arithmetic and text.

## chars are numbers underneath

A `char` is stored as a number (its Unicode code), so you can convert between them:

```java
char c = 'A';
int code = c;            // 65
char next = (char) (c + 1);  // 'B'
```

## Summary

- Small-to-big conversions happen automatically; big-to-small need a cast like `(int)`.
- Casting a decimal to an integer truncates; use `Math.round` to round.
- `int / int` gives an `int`. Make one side `double` for a decimal result.
- Use `Integer.parseInt` / `Double.parseDouble` to turn text into numbers, and `String.valueOf` for the reverse.
