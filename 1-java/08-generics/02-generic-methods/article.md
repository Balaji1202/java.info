# Generic methods and bounded types

A whole class doesn't have to be generic. A single method can have its own type parameters.

## Generic methods

```java
public static <T> T firstOrDefault(List<T> list, T fallback) {
    return list.isEmpty() ? fallback : list.get(0);
}

String name = firstOrDefault(List.of("Asha", "Ravi"), "nobody");
Integer n = firstOrDefault(List.<Integer>of(), 0);
```

The `<T>` before the return type declares the type parameter for this method. Java infers `T` from the arguments, so callers rarely write it explicitly.

Many standard methods are generic this way: `List.of(...)`, `Collections.max(...)`, `Arrays.asList(...)`.

## Bounded types

Sometimes the code needs to do something with `T`, such as compare items. A plain `T` could be anything, so the compiler won't let you call methods on it beyond those of `Object`:

```java
public static <T> T max(List<T> items) {
    T best = items.get(0);
    for (T item : items) {
        if (item.compareTo(best) > 0) { ... }   // error: T might not have compareTo
    }
    return best;
}
```

A **bound** restricts which types are allowed:

```java
public static <T extends Comparable<T>> T max(List<T> items) {
    T best = items.get(0);
    for (T item : items) {
        if (item.compareTo(best) > 0) {
            best = item;
        }
    }
    return best;
}

max(List.of(3, 9, 4))             // 9
max(List.of("pear", "apple"))     // "pear"
```

`T extends Comparable<T>` means "T can be any type that is comparable to itself". (`extends` is used for both classes and interfaces here.) Now the compiler knows `compareTo` exists.

You can combine bounds with `&`:

```java
<T extends Number & Comparable<T>>
```

## Bounds on classes

Classes can have bounded type parameters too:

```java
public class Statistics<T extends Number> {
    private final List<T> values;

    public Statistics(List<T> values) { this.values = values; }

    public double average() {
        double sum = 0;
        for (T v : values) {
            sum += v.doubleValue();   // allowed: every Number has doubleValue()
        }
        return sum / values.size();
    }
}

new Statistics<>(List.of(1, 2, 3)).average();        // 2.0
new Statistics<>(List.of(1.5, 2.5)).average();       // 2.0
new Statistics<>(List.of("a"));                      // compile error
```

## Reading wildcards

In library signatures you'll often see a `?` in place of a type argument. It's a **wildcard**, meaning "some type I don't name":

- `List<?>`: a list of some unknown type. You can read its elements as `Object`.
- `List<? extends Number>`: a list of `Number` or of any subtype, such as `List<Integer>` or `List<Double>`. You can read elements as `Number`.
- `List<? super Integer>`: a list that can hold `Integer`, such as `List<Integer>`, `List<Number>` or `List<Object>`. You can add `Integer`s to it.

For example, Spring Security's `UserDetails` has `Collection<? extends GrantedAuthority> getAuthorities()`: it returns a collection of some kind of authority, and you can return a `List<SimpleGrantedAuthority>` from it. Reading signatures like this is usually all you need; the deep dive [Wildcards](info:wildcards) explains when and why to write them.

## Summary

- Generic methods declare their own type parameters before the return type: `static <T> T first(List<T> l)`.
- Java usually infers the type arguments.
- `T extends SomeType` restricts `T` so you can use `SomeType`'s methods.
- A wildcard `?` means "some type": `? extends T` is T or a subtype, `? super T` is T or a supertype.
