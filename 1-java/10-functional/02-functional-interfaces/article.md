# Functional interfaces

A **functional interface** has exactly one abstract method. Any lambda or method reference can be used as an instance of one. The `java.util.function` package provides standard interfaces for the common shapes of functions, so you rarely need to define your own.

## The core four

| Interface | Method | Takes → returns | Example use |
|---|---|---|---|
| `Function<T, R>` | `R apply(T t)` | T → R | convert a user into their email |
| `Predicate<T>` | `boolean test(T t)` | T → boolean | is this order paid? |
| `Consumer<T>` | `void accept(T t)` | T → nothing | print, save, send |
| `Supplier<T>` | `T get()` | nothing → T | create a default value |

```java
Function<String, Integer> length = s -> s.length();
length.apply("hello")       // 5

Predicate<Integer> isEven = n -> n % 2 == 0;
isEven.test(4)              // true

Consumer<String> shout = s -> System.out.println(s.toUpperCase());
shout.accept("hi")          // prints HI

Supplier<List<String>> newList = () -> new ArrayList<>();
List<String> fresh = newList.get();
```

## Two-argument versions

```java
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
BiPredicate<String, Integer> longerThan = (s, n) -> s.length() > n;
BiConsumer<String, Integer> printPair = (k, v) -> System.out.println(k + "=" + v);
```

## Same-type shortcuts

When input and output have the same type:

```java
UnaryOperator<String> trim = s -> s.strip();        // like Function<String, String>
BinaryOperator<Integer> max = (a, b) -> a > b ? a : b;   // like BiFunction<Integer, Integer, Integer>
```

## Primitive versions

To avoid boxing numbers into `Integer` objects, there are primitive variants: `IntPredicate`, `IntFunction<R>`, `ToIntFunction<T>`, `IntUnaryOperator`, `IntBinaryOperator`, and the same for `Long` and `Double`.

## Combining functions

These interfaces have default methods for composing behavior:

```java
Predicate<String> notBlank = s -> !s.isBlank();
Predicate<String> shortText = s -> s.length() < 10;
Predicate<String> both = notBlank.and(shortText);
Predicate<String> notShort = shortText.negate();

Function<String, String> trim = String::strip;
Function<String, Integer> trimmedLength = trim.andThen(String::length);
trimmedLength.apply("  hi  ")   // 2
```

## Writing methods that accept behavior

You can use these interfaces as parameter types to make your own methods flexible:

```java
static <T> List<T> filter(List<T> items, Predicate<T> condition) {
    List<T> result = new ArrayList<>();
    for (T item : items) {
        if (condition.test(item)) {
            result.add(item);
        }
    }
    return result;
}

filter(List.of(1, 2, 3, 4), n -> n > 2);              // [3, 4]
filter(List.of("a", "", "b"), s -> !s.isEmpty());     // [a, b]
```

(Streams already provide `filter`, but this shows the idea.)

## Defining your own

If none of the standard interfaces fits, or a descriptive name would help, define one. `@FunctionalInterface` makes the compiler check that it has exactly one abstract method:

```java
@FunctionalInterface
public interface PriceRule {
    double apply(double price, Customer customer);
}

PriceRule loyalty = (price, c) -> c.isLoyal() ? price * 0.9 : price;
```

## Summary

- A functional interface has one abstract method; lambdas implement it.
- `Function` (T→R), `Predicate` (T→boolean), `Consumer` (T→nothing), `Supplier` (nothing→T) cover most needs.
- `Bi...` versions take two arguments; `Int...`, `Long...`, `Double...` avoid boxing.
- Combine with `and`, `or`, `negate`, `andThen`.
