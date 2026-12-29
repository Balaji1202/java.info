# Wrapper classes and autoboxing

Each of Java's eight primitive types has a matching class, called a **wrapper class**:

| Primitive | Wrapper |
|---|---|
| `int` | `Integer` |
| `long` | `Long` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |
| `byte`, `short`, `float` | `Byte`, `Short`, `Float` |

A wrapper is an object that holds one primitive value.

## Why do they exist?

Some parts of Java only work with objects. The most important example is collections: a `List` can hold `String` objects or `Integer` objects, but not raw `int`s.

```java
List<int> numbers;       // compile error
List<Integer> numbers;   // fine
```

Wrappers also let a number be `null`, which is sometimes useful to say "no value", for example for an optional field in a database.

## Autoboxing and unboxing

Java converts between primitives and wrappers automatically:

```java
Integer boxed = 42;        // autoboxing: int → Integer
int plain = boxed;         // unboxing: Integer → int

List<Integer> list = new ArrayList<>();
list.add(5);               // the int 5 is boxed automatically
int first = list.get(0);   // and unboxed when read
```

Most of the time you don't notice it happening. But there are two traps.

### Trap 1: unboxing null

```java
Integer count = null;
int n = count;   // NullPointerException!
```

Unboxing calls a method on the wrapper behind the scenes, and there's no object to call it on. This often hides in code like `int total = map.get("missing");`, where `get` returns `null`.

### Trap 2: comparing wrappers with ==

Wrappers are objects, so `==` compares references:

```java
Integer a = 127, b = 127;
System.out.println(a == b);       // true (small values are cached)

Integer c = 128, d = 128;
System.out.println(c == d);       // false!
System.out.println(c.equals(d));  // true
```

Java caches `Integer` objects from −128 to 127, so small numbers seem to work with `==`. Larger ones usually don't. (The upper limit of the cache can be raised with a JVM option, so the result for 128 isn't even guaranteed.) Use `equals`, or unbox to `int` first.

## Useful static methods

The wrapper classes hold many handy helpers:

```java
Integer.parseInt("42")           // 42
Integer.valueOf("42")            // Integer 42
Integer.MAX_VALUE                // 2147483647
Integer.toBinaryString(10)       // "1010"
Integer.compare(3, 7)            // negative
Double.parseDouble("3.5")        // 3.5
Double.isNaN(x)
Character.isDigit('7')           // true
Character.isLetter('a')          // true
Character.toUpperCase('a')       // 'A'
Boolean.parseBoolean("true")     // true
```

## When to use which

- Use **primitives** (`int`, `double`) by default: they're faster and can't be `null`.
- Use **wrappers** when you must: in collections and generics, or when "no value" (`null`) is a meaningful state.

## Summary

- Every primitive has a wrapper class: `int` → `Integer`, `double` → `Double`, etc.
- Collections and generics need wrappers.
- Autoboxing converts automatically, but unboxing `null` throws `NullPointerException`.
- Compare wrappers with `equals`, never `==`.
