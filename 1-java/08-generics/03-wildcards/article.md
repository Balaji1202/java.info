deep: true

---

# Wildcards

This is a deep dive: it builds on [Generics, the basics](info:generics) and [generic methods](info:generic-methods), and explains how to write and read `?` wildcards in detail. You can skip it and continue with [Exceptions: try, catch, finally](info:exceptions).

This article covers a part of generics that confuses almost everyone at first: the `?` wildcard. You'll mostly *read* wildcards in library signatures rather than write them, so the goal is to recognize what they mean.

## A surprising rule

An `Integer` is a `Number`. But is a `List<Integer>` a `List<Number>`? **No.**

```java
List<Integer> ints = new ArrayList<>(List.of(1, 2));
List<Number> nums = ints;   // compile error
```

If it were allowed, this would happen:

```java
nums.add(3.14);             // a Double is a Number, so this looks fine...
Integer i = ints.get(2);    // ...but ints now contains a Double!
```

So Java forbids it. Generic types are **invariant**: `List<A>` and `List<B>` are unrelated, even when `A` and `B` are related.

## ? extends: reading

Suppose you want a method that sums any list of numbers: `List<Integer>`, `List<Double>`, whatever. Use `? extends Number`:

```java
static double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();
    }
    return total;
}

sum(List.of(1, 2, 3));        // List<Integer>: OK
sum(List.of(1.5, 2.5));       // List<Double>: OK
```

`List<? extends Number>` means "a list of *some* type that is `Number` or a subtype". You can **read** `Number`s out of it. But you can't **add** to it (except `null`), because Java doesn't know which exact type the list holds.

## ? super: writing

The opposite case: a method that adds integers to a list.

```java
static void addOneToTen(List<? super Integer> target) {
    for (int i = 1; i <= 10; i++) {
        target.add(i);
    }
}

addOneToTen(new ArrayList<Integer>());   // OK
addOneToTen(new ArrayList<Number>());    // OK
addOneToTen(new ArrayList<Object>());    // OK
```

`List<? super Integer>` means "a list of `Integer` or some supertype of it". You can safely **add** integers. When you read from it, you only get `Object`.

## PECS

A memory aid: **Producer Extends, Consumer Super**.

- If a parameter **produces** values for you to read, use `? extends T`.
- If it **consumes** values you write into it, use `? super T`.
- If it does both, use plain `T`.

`Collections.copy` shows both at once:

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

## Plain ?

`List<?>` means "a list of some unknown type". You can read items as `Object`, check its size, and so on, but not add anything. It's useful when the type doesn't matter:

```java
static void printAll(List<?> items) {
    for (Object item : items) {
        System.out.println(item);
    }
}
```

## Summary

- `List<Integer>` is not a `List<Number>`; generic types are invariant.
- `? extends T`: accepts lists of `T` or subtypes; you can read, not add.
- `? super T`: accepts lists of `T` or supertypes; you can add `T`s.
- PECS: Producer Extends, Consumer Super.
