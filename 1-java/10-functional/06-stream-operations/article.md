# Stream operations

This article is a tour of the stream operations you'll use most, with examples. We'll use these records:

```java
record Employee(String name, String dept, double salary, List<String> skills) { }

List<Employee> staff = List.of(
        new Employee("Asha", "Engineering", 120_000, List.of("java", "sql")),
        new Employee("Ravi", "Engineering", 95_000, List.of("java", "docker")),
        new Employee("Meera", "Sales", 70_000, List.of("negotiation")),
        new Employee("Kiran", "Sales", 82_000, List.of("crm", "sql")));
```

## filter: keep matching items

```java
staff.stream().filter(e -> e.salary() > 90_000)   // Asha, Ravi
```

## map: transform each item

```java
staff.stream().map(Employee::name)                // "Asha", "Ravi", "Meera", "Kiran"
staff.stream().map(e -> e.name().length())        // 4, 4, 5, 5
```

## flatMap: one item to many

When each item produces a collection and you want all of them in one flat stream:

```java
List<String> allSkills = staff.stream()
        .flatMap(e -> e.skills().stream())
        .distinct()
        .toList();
// [java, sql, docker, negotiation, crm]
```

With `map` you'd get a stream of lists; `flatMap` flattens them into one stream of strings.

## distinct, sorted, limit, skip

```java
Stream.of(3, 1, 3, 2).distinct()                                   // 3, 1, 2
staff.stream().sorted(Comparator.comparingDouble(Employee::salary)) // lowest salary first
staff.stream().sorted(Comparator.comparingDouble(Employee::salary).reversed()).limit(2)  // top 2 earners
staff.stream().skip(1)                                             // all but the first
```

`limit` and `skip` are useful for "top N" and for paging.

## peek: look without changing

```java
.peek(e -> System.out.println("after filter: " + e))
```

It's meant for debugging; don't rely on it for real work.

## Finding things

```java
Optional<Employee> firstSales = staff.stream()
        .filter(e -> e.dept().equals("Sales"))
        .findFirst();

Optional<Employee> topEarner = staff.stream()
        .max(Comparator.comparingDouble(Employee::salary));

boolean anyoneKnowsDocker = staff.stream()
        .anyMatch(e -> e.skills().contains("docker"));
```

## reduce: combine everything into one value

`reduce` folds all items into one, using a starting value and a combining function:

```java
int sum = Stream.of(1, 2, 3, 4).reduce(0, (a, b) -> a + b);   // 10
String joined = Stream.of("a", "b", "c").reduce("", String::concat);   // "abc"
```

For common cases there are simpler options (`sum()`, `max()`, `Collectors.joining()`), so you won't need `reduce` often.

## Stopping early: takeWhile and dropWhile

On ordered streams:

```java
Stream.of(1, 2, 3, 10, 4).takeWhile(n -> n < 5)   // 1, 2, 3
Stream.of(1, 2, 3, 10, 4).dropWhile(n -> n < 5)   // 10, 4
```

## Creating streams

```java
Stream.of("a", "b", "c")
Arrays.stream(new int[]{1, 2, 3})
IntStream.range(0, 5)                        // 0..4
IntStream.rangeClosed(1, 5)                  // 1..5
Stream.iterate(1, n -> n * 2).limit(10)      // 1, 2, 4, ..., 512
Stream.generate(() -> "x").limit(3)          // x, x, x
"hello".chars()                              // IntStream of character codes
Files.lines(path)                            // lines of a file (close it: use try-with-resources)
```

## Parallel streams

`list.parallelStream()` splits the work across CPU cores. It only helps for large amounts of CPU-heavy work, and it can make things slower or cause bugs if your lambdas share state. Don't use it unless you've measured a benefit.

## Summary

- `filter`, `map`, `flatMap` select and transform items.
- `distinct`, `sorted`, `limit`, `skip` shape the stream.
- `findFirst`, `max`, `min`, `anyMatch` find things; `reduce` combines everything.
- Avoid side effects in lambdas, and avoid `parallelStream` unless measured.
