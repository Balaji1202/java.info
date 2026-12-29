# Collectors

`toList()` gathers stream results into a list. For anything more, such as maps, groups, counts or joined strings, use `collect` with a **collector** from the `Collectors` class.

We'll reuse the `Employee` data from the [previous article](info:stream-operations).

```java
import static java.util.stream.Collectors.*;
```

## Joining strings

```java
String names = staff.stream()
        .map(Employee::name)
        .collect(joining(", "));
// "Asha, Ravi, Meera, Kiran"

String bracketed = staff.stream().map(Employee::name).collect(joining(", ", "[", "]"));
```

## To sets and maps

```java
Set<String> depts = staff.stream().map(Employee::dept).collect(toSet());

Map<String, Double> salaryByName = staff.stream()
        .collect(toMap(Employee::name, Employee::salary));
```

`toMap` throws an `IllegalStateException` if two items produce the same key (here, `toMap(Employee::dept, Employee::name)` would fail with `Duplicate key Engineering`). Pass a third argument to say how to merge duplicates:

```java
Map<String, Double> maxSalaryByDept = staff.stream()
        .collect(toMap(Employee::dept, Employee::salary, Math::max));
```

## Grouping

`groupingBy` is one of the most useful collectors. It groups items by a key into a `Map`. (In the output comments below, "Asha's record" stands for the full `Employee[name=Asha, ...]` text that would be printed.)

```java
Map<String, List<Employee>> byDept = staff.stream()
        .collect(groupingBy(Employee::dept));
// {Engineering=[Asha's record, Ravi's record], Sales=[Meera's record, Kiran's record]}
```

A second argument says what to do with each group:

```java
Map<String, Long> countByDept = staff.stream()
        .collect(groupingBy(Employee::dept, counting()));
// {Engineering=2, Sales=2}

Map<String, Double> avgSalaryByDept = staff.stream()
        .collect(groupingBy(Employee::dept, averagingDouble(Employee::salary)));
// {Engineering=107500.0, Sales=76000.0}

Map<String, List<String>> namesByDept = staff.stream()
        .collect(groupingBy(Employee::dept, mapping(Employee::name, toList())));
// {Engineering=[Asha, Ravi], Sales=[Meera, Kiran]}

Map<String, Optional<Employee>> topByDept = staff.stream()
        .collect(groupingBy(Employee::dept, maxBy(Comparator.comparingDouble(Employee::salary))));
// {Engineering=Optional[Asha's record], Sales=Optional[Kiran's record]}
```

The order of keys in these maps isn't guaranteed: `groupingBy` returns a `HashMap`.

To keep the groups sorted by key, ask for a `TreeMap`:

```java
Map<String, Long> sorted = staff.stream()
        .collect(groupingBy(Employee::dept, TreeMap::new, counting()));
```

## Partitioning

`partitioningBy` splits into exactly two groups, `true` and `false`:

```java
Map<Boolean, List<Employee>> highEarners = staff.stream()
        .collect(partitioningBy(e -> e.salary() > 90_000));
// {false=[Meera's record, Kiran's record], true=[Asha's record, Ravi's record]}
```

## Statistics

```java
DoubleSummaryStatistics stats = staff.stream()
        .collect(summarizingDouble(Employee::salary));

stats.getMin();      // 70000.0
stats.getMax();      // 120000.0
stats.getAverage();  // 91750.0
stats.getSum();      // 367000.0
stats.getCount();    // 4
```

## toList() vs collect(Collectors.toList())

`stream.toList()` (Java 16+) returns an **unmodifiable** list. `collect(Collectors.toList())` returns a modifiable one (in practice an `ArrayList`). Prefer `toList()` unless you need to modify the result.

## Summary

- `joining` builds strings; `toSet` and `toMap` build sets and maps.
- `groupingBy(key)` groups into a `Map<K, List<T>>`; add `counting()`, `averagingDouble(...)`, `mapping(...)` to summarize groups.
- `partitioningBy` splits into true/false groups.
- `summarizingDouble` gives min, max, average, sum and count at once.
