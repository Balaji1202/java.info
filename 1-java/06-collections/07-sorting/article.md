# Sorting: Comparable and Comparator

Sorting numbers and strings is easy, because Java knows their natural order. But how should Java sort `Person` objects: by name? By age? You decide, using `Comparable` or `Comparator`.

## Natural order: Comparable

A class can define its own default order by implementing the `Comparable` interface and its `compareTo` method:

```java
public record Version(int major, int minor) implements Comparable<Version> {
    @Override
    public int compareTo(Version other) {
        if (major != other.major) {
            return Integer.compare(major, other.major);
        }
        return Integer.compare(minor, other.minor);
    }
}

List<Version> versions = new ArrayList<>(List.of(
        new Version(2, 1), new Version(1, 9), new Version(2, 0)));
Collections.sort(versions);   // order: 1.9, 2.0, 2.1
```

`compareTo` returns:

- a **negative** number if `this` comes before `other`,
- **zero** if they're equal in order,
- a **positive** number if `this` comes after.

Use `Integer.compare`, `Double.compare` or `a.compareTo(b)` to produce these, rather than subtracting numbers (subtraction can overflow).

`String`, `Integer`, `LocalDate` and many other built-in classes are already `Comparable`.

## Custom orders: Comparator

Often you want different orders at different times, or the class isn't yours to change. A `Comparator` is a separate object that defines an order. Modern Java builds them with readable factory methods:

```java
record Person(String name, int age) { }

List<Person> people = new ArrayList<>(List.of(
        new Person("Ravi", 31),
        new Person("Asha", 28),
        new Person("Meera", 31)));

people.sort(Comparator.comparing(Person::name));
// [Asha, Meera, Ravi]

people.sort(Comparator.comparingInt(Person::age));
// [Asha 28, Meera 31, Ravi 31]
```

`Person::name` is a method reference meaning "call `name()` on each person". You'll learn about them in [Method references](info:method-references); for now, read `Comparator.comparing(Person::name)` as "compare people by their name".

### Reversing and tie-breaking

```java
// Oldest first
people.sort(Comparator.comparingInt(Person::age).reversed());

// By age, then by name for people of the same age
people.sort(Comparator.comparingInt(Person::age)
        .thenComparing(Person::name));
// [Asha 28, Meera 31, Ravi 31]
```

### Handling null

If a field can be `null`, say a `nickname` that not everyone has, tell the comparator where to put the `null`s:

```java
Comparator.comparing(Person::nickname, Comparator.nullsLast(Comparator.naturalOrder()))
```

### Case-insensitive strings

```java
names.sort(String.CASE_INSENSITIVE_ORDER);
```

## Where comparators are used

- `list.sort(comparator)` and `Collections.sort(list, comparator)`
- `new TreeSet<>(comparator)` and `new TreeMap<>(comparator)`
- `Collections.max(list, comparator)` and `Collections.min`
- Streams: `stream.sorted(comparator)` and `stream.max(comparator)`

## Is sorting stable?

Yes. Java's sort for objects is **stable**: items that compare as equal keep their original relative order. That's why sorting first by name and then by age gives you people of the same age in name order.

## Summary

- `Comparable` defines a class's natural order through `compareTo`.
- `Comparator` defines any other order, separately from the class.
- Build comparators with `Comparator.comparing(...)`, `.reversed()` and `.thenComparing(...)`.
- `compareTo` and `compare` return negative, zero or positive; use `Integer.compare` rather than subtraction.
