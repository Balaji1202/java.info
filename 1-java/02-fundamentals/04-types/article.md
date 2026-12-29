# Data types

Every value in Java has a type. Java has two families of types:

1. **Primitive types**: eight simple built-in types for numbers, characters and true/false.
2. **Reference types**: everything else, including `String`, arrays, and all the classes you'll create.

## The eight primitive types

| Type | Holds | Example | Size |
|---|---|---|---|
| `byte` | whole number, −128 to 127 | `byte b = 10;` | 8 bits |
| `short` | whole number, about ±32 thousand | `short s = 1000;` | 16 bits |
| `int` | whole number, about ±2.1 billion | `int n = 42;` | 32 bits |
| `long` | whole number, about ±9.2 quintillion | `long big = 9_000_000_000L;` | 64 bits |
| `float` | decimal number, ~7 digits precision | `float f = 3.14f;` | 32 bits |
| `double` | decimal number, ~15 digits precision | `double d = 3.14159;` | 64 bits |
| `char` | a single character | `char c = 'A';` | 16 bits |
| `boolean` | `true` or `false` | `boolean ok = true;` | — |

In practice you'll use four of them most: **`int`** for whole numbers, **`long`** for very large whole numbers (like IDs or timestamps), **`double`** for decimals, and **`boolean`** for yes/no values.

### Whole numbers

```java
int population = 1_400_000_000;   // underscores make big numbers readable
long distanceToSun = 149_600_000_000L;  // L suffix marks a long literal
```

Without the `L`, Java treats `149600000000` as an `int`, which is too big, and refuses to compile.

### Decimal numbers

```java
double price = 19.99;
double tiny = 1.5e-3;   // scientific notation: 0.0015
float ratio = 0.75f;    // f suffix needed for float
```

Use `double` unless you have a specific reason not to.

```warn header="Don't use double for money"
Decimal types store numbers in binary, so most decimal fractions are approximated. `0.1 + 0.2` gives `0.30000000000000004`. For money, use `BigDecimal` (see [Numbers](info:numbers)) or store amounts as whole numbers of the smallest unit, like paise or cents, in a `long`.
```

### Characters

A `char` holds one character, written in **single** quotes:

```java
char grade = 'A';
char rupee = '₹';
```

`'A'` is a `char`; `"A"` is a `String` that happens to contain one character. They're different types.

### Booleans

```java
boolean isLoggedIn = false;
boolean isAdult = age >= 18;   // comparisons produce booleans
```

## Reference types

Everything that isn't one of the eight primitives is a **reference type**. The most common one by far is `String`:

```java
String greeting = "Hello";
String empty = "";
```

Reference types have abilities that primitives don't. They have **methods** you call with a dot:

```java
String name = "asha";
System.out.println(name.length());        // 4
System.out.println(name.toUpperCase());   // ASHA
```

Primitives have no methods: `int x = 5; x.length()` doesn't compile.

Reference types can also be **`null`**, which means "no object at all":

```java
String nickname = null;   // no string yet
int count = null;         // error: primitives can't be null
```

Calling a method on `null` crashes your program with a `NullPointerException`, probably the most famous error in Java. We'll learn to avoid it in [Object references, copying and null](info:references).

### Why two families?

Primitives are fast and compact: an `int` is just 32 bits stored directly in the variable. Objects are more powerful but carry some overhead. Java gives you both. Each primitive also has a matching class (`int` ↔ `Integer`, `double` ↔ `Double`, and so on) for situations that require an object. See [Wrapper classes and autoboxing](info:wrappers).

## Summary

- Java has 8 primitive types; the everyday ones are `int`, `long`, `double` and `boolean`.
- `char` uses single quotes, `String` uses double quotes.
- Everything else is a reference type. Reference types have methods and can be `null`.
- Don't use `double` for money.
