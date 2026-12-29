# Iterating over collections

There are several ways to go through the items of a collection. Most of the time the for-each loop is all you need, but it's worth knowing the others and the one big rule.

## The for-each loop

```java
for (String name : names) {
    System.out.println(name);
}
```

It works with every `List`, `Set`, `Queue` and array, and with a map's `keySet()`, `values()` and `entrySet()`.

## forEach with a lambda

```java
names.forEach(name -> System.out.println(name));
names.forEach(System.out::println);   // the same, with a method reference
```

## Iterator

Behind the scenes, a for-each loop uses an `Iterator`, an object that walks through a collection one item at a time:

```java
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    String name = it.next();
    if (name.isBlank()) {
        it.remove();   // safely removes the current item
    }
}
```

You rarely need to write this by hand, except to remove items during a loop, and `removeIf` usually does that more simply.

## The rule: don't modify while iterating

Changing a collection's structure while a for-each loop is going through it throws an error:

```java
for (String name : names) {
    if (name.startsWith("A")) {
        names.remove(name);   // ConcurrentModificationException
    }
}
```

The loop's hidden iterator notices that the list changed underneath it and stops, rather than risk skipping or repeating items. This check is best-effort: in some cases, such as removing the second-to-last item, the loop just ends early and silently skips an item. Either way, the code is wrong.

Safe alternatives:

```java
// 1. removeIf
names.removeIf(name -> name.startsWith("A"));

// 2. Build a new collection
List<String> kept = new ArrayList<>();
for (String name : names) {
    if (!name.startsWith("A")) {
        kept.add(name);
    }
}

// 3. Use the iterator's own remove(), as shown above

// 4. Streams (see the Functional programming section)
List<String> kept2 = names.stream().filter(n -> !n.startsWith("A")).toList();
```

Changing an item's *contents* is fine, for example calling a setter on each object. Only adding or removing items is a problem.

## Looping with an index

When you need positions, use a classic `for` loop over a `List`:

```java
for (int i = 0; i < names.size(); i++) {
    System.out.println((i + 1) + ". " + names.get(i));
}
```

## Iterating a map

```java
for (Map.Entry<String, Integer> e : prices.entrySet()) {
    System.out.println(e.getKey() + " costs " + e.getValue());
}

prices.forEach((item, price) -> System.out.println(item + " costs " + price));
```

To change values while iterating a map, use `entry.setValue(...)` or `prices.replaceAll((k, v) -> v * 2)`.

## Summary

- Use the for-each loop by default, or `forEach` with a lambda.
- Never add or remove items in a for-each loop over the same collection.
- Use `removeIf`, an `Iterator`'s `remove()`, or build a new collection instead.
- For maps, iterate `entrySet()` or use `forEach((k, v) -> ...)`.
