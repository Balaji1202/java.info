# Streams, introduction

Much of programming is processing collections: filter some items, transform them, combine them into a result. Loops can do it, but the logic gets buried in bookkeeping. **Streams** let you describe *what* you want as a pipeline of steps.

## A first example

Given a list of orders, we want the IDs of paid orders over 1000, sorted:

```java
record Order(long id, double amount, boolean paid) { }
```

With a loop:

```java
List<Long> result = new ArrayList<>();
for (Order o : orders) {
    if (o.paid() && o.amount() > 1000) {
        result.add(o.id());
    }
}
Collections.sort(result);
```

With a stream:

```java
List<Long> result = orders.stream()
        .filter(o -> o.paid() && o.amount() > 1000)
        .map(Order::id)
        .sorted()
        .toList();
```

Each line is one step, and reads almost like a sentence: take the orders, keep the paid ones over 1000, take their IDs, sort them, collect them into a list.

## How a stream pipeline works

A pipeline has three parts:

1. **A source**: `list.stream()`, `set.stream()`, `Arrays.stream(array)`, `Stream.of(a, b, c)`.
2. **Intermediate operations**: `filter`, `map`, `sorted`, `distinct`, `limit`… Each returns a new stream, so they chain.
3. **A terminal operation**: `toList()`, `count()`, `forEach(...)`, `sum()`, `collect(...)`. It produces the result and ends the pipeline.

Important properties:

- **Streams don't change the source.** `filter` doesn't remove anything from `orders`; it produces a new sequence.
- **Streams are lazy.** Nothing happens until the terminal operation runs. Then items flow through the steps one at a time. (A few steps, such as `sorted`, have to see every item before passing any on.)
- **A stream can be used only once.** After the terminal operation, create a new stream if you need another pass.

## Common terminal operations

```java
orders.stream().count()                                // how many
orders.stream().anyMatch(o -> !o.paid())               // is any unpaid?
orders.stream().allMatch(Order::paid)                  // are all paid?
orders.stream().noneMatch(o -> o.amount() < 0)
orders.stream().findFirst()                            // Optional<Order>
orders.stream().map(Order::id).toList()                // List<Long>
orders.stream().forEach(o -> System.out.println(o));
```

## Number streams

`mapToInt`, `mapToLong` and `mapToDouble` produce primitive streams with maths built in:

```java
double total = orders.stream()
        .filter(Order::paid)
        .mapToDouble(Order::amount)
        .sum();

OptionalDouble avg = orders.stream().mapToDouble(Order::amount).average();

int[] squares = IntStream.rangeClosed(1, 5).map(n -> n * n).toArray();   // [1, 4, 9, 16, 25]
```

`IntStream.range(0, 10)` is a stream-based alternative to a counting `for` loop.

## Streams vs loops

Streams aren't always better. They shine for filter–transform–collect pipelines. A plain loop is often clearer when:

- the logic has several branches, early exits, or complicated state,
- you need to modify things as you go,
- you need checked exceptions, which don't work well inside lambdas.

Use whichever reads more clearly. Experienced Java developers use both.

## Summary

- A stream pipeline: source → intermediate operations → terminal operation.
- Streams don't modify their source, are lazy, and can be consumed only once.
- `filter`, `map`, `sorted` transform; `toList`, `count`, `sum`, `anyMatch` produce results.
- Use `mapToInt`/`mapToDouble` for number crunching.
