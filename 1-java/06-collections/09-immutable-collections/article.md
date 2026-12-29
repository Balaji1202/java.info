# Immutable collections

An **unmodifiable** collection can't be changed after it's created: no adding, removing or replacing. That sounds limiting, but it prevents a whole category of bugs.

## Creating them

```java
List<String> days = List.of("Mon", "Tue", "Wed");
Set<Integer> primes = Set.of(2, 3, 5, 7);
Map<String, Integer> codes = Map.of("IN", 91, "US", 1);

days.add("Thu");   // UnsupportedOperationException
```

These factory methods also reject `null` items, and `Set.of` and `Map.of` reject duplicates.

For maps with more than 10 pairs, use `Map.ofEntries`:

```java
Map<String, Integer> big = Map.ofEntries(
        Map.entry("a", 1),
        Map.entry("b", 2));
```

## Copying into an unmodifiable collection

```java
List<String> snapshot = List.copyOf(mutableList);
```

`copyOf` makes an independent, unmodifiable copy. Later changes to `mutableList` don't affect `snapshot`.

## Views vs copies

There's an older method, `Collections.unmodifiableList(list)`. It returns a **view**: you can't change the list through the view, but if the original list changes, the view shows the changes. `List.copyOf` is usually what you want.

## Why use them?

### Safe to share

If a method returns an internal list, the caller could modify your object's data:

```java
public class Course {
    private final List<String> students = new ArrayList<>();

    public List<String> getStudents() {
        return students;   // callers can now add or remove students!
    }
}
```

Return an unmodifiable copy instead:

```java
public List<String> getStudents() {
    return List.copyOf(students);
}
```

Now the only way to add a student is through a method you control, like `enroll(String name)`, which can check rules (is the course full?). This is [encapsulation](info:encapsulation) applied to collections.

### Safe with threads

Multiple threads can read an unmodifiable collection at the same time without any locking. See the [Concurrency](info:threads) section.

### Clear intent

`List.of(...)` tells readers: this is fixed.

## Immutable vs unmodifiable

Strictly, these collections are *unmodifiable*: the collection itself can't change. If it holds mutable objects, those objects can still change. A `List.of(account1, account2)` can't gain or lose accounts, but each account's balance can change. For a collection that's fully immutable, fill it with immutable objects, such as records and strings.

## Summary

- `List.of`, `Set.of` and `Map.of` create unmodifiable collections; changes throw `UnsupportedOperationException`.
- `List.copyOf` makes an unmodifiable snapshot of another collection.
- Return unmodifiable copies from getters to protect your object's internal data.
