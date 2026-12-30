deep: true

---

# Stream gatherers

This is a deep dive: it builds on [streams](info:streams) and [collectors](info:collectors) to write custom intermediate operations, a feature most code never needs. You can skip it and continue with [Threads](info:threads).

Streams give you `map`, `filter`, `flatMap` and friends, and they cover most jobs. But some everyday tasks don't fit them: "split these orders into batches of 100", "give me a running total", "compute a moving average over the last 3 readings". Each of these needs to look at more than one item at a time, or remember something between items.

Before Java 24, you'd leave the stream, write a loop, and come back. **Gatherers** (Java 24+) fill that gap: they are custom intermediate operations that you plug into a stream with `.gather(...)`.

```smart header="Java 24+"
`Stream.gather` and the `Gatherers` class are part of the standard library since Java 24. On older versions they don't exist.
```

## Ready-made gatherers

The `java.util.stream.Gatherers` class has the common ones built in.

### windowFixed: batches

`windowFixed(n)` groups items into lists of `n`. The last list may be shorter:

```java
List<Integer> orderIds = List.of(1, 2, 3, 4, 5, 6, 7);

orderIds.stream()
        .gather(Gatherers.windowFixed(3))
        .toList();
// [[1, 2, 3], [4, 5, 6], [7]]
```

This is exactly what you need for sending records to a database or an API in batches.

### windowSliding: overlapping windows

`windowSliding(n)` moves a window of `n` items one step at a time:

```java
orderIds.stream()
        .gather(Gatherers.windowSliding(3))
        .toList();
// [[1, 2, 3], [2, 3, 4], [3, 4, 5], [4, 5, 6], [5, 6, 7]]
```

Combine it with `map` for a moving average:

```java
List<Double> temperatures = List.of(20.0, 22.0, 24.0, 23.0, 21.0);

temperatures.stream()
        .gather(Gatherers.windowSliding(3))
        .map(window -> window.stream().mapToDouble(Double::doubleValue).average().orElseThrow())
        .toList();
// [22.0, 23.0, 22.666666666666668]
```

### scan: running totals

`scan` keeps a running result and emits it after every item. It takes a starting value (as a supplier) and a function that combines the result so far with the next item:

```java
List<Integer> dailySales = List.of(120, 80, 200, 50);

dailySales.stream()
        .gather(Gatherers.scan(() -> 0, Integer::sum))
        .toList();
// [120, 200, 400, 450]
```

### fold: one result, still a stream

`fold` is like `scan`, but emits only the final result. It works like `reduce`, except the result stays in the stream, so you can keep chaining:

```java
dailySales.stream()
        .gather(Gatherers.fold(() -> 0, Integer::sum))
        .toList();
// [450]
```

### mapConcurrent: map in parallel, keep the order

`mapConcurrent(maxConcurrency, function)` runs the function on up to `maxConcurrency` items at once, each in a [virtual thread](info:virtual-threads), and still emits results in the original order:

```java
List<String> prices = productIds.stream()
        .gather(Gatherers.mapConcurrent(10, id -> priceService.fetch(id)))  // priceService: your own slow call
        .toList();
```

It's a simple way to call a slow service for many items without flooding it: never more than 10 calls are in flight.

## Writing your own gatherer

When none of the built-in ones fits, you can write your own. A gatherer has up to four parts, but most need only two:

- an **initializer**: creates the state the gatherer remembers between items;
- an **integrator**: called for each item, with the state, the item and a `downstream` to push results to.

`Gatherer.ofSequential(initializer, integrator)` builds one. Here's `distinctBy`, which keeps only the first item for each key (the built-in `distinct()` can only compare whole items):

```java
record Reading(String sensor, double value) { }

static <T, K> Gatherer<T, ?, T> distinctBy(Function<T, K> key) {
    return Gatherer.ofSequential(
            HashSet<K>::new,                                          // state: keys seen so far
            Gatherer.Integrator.ofGreedy((seen, item, downstream) -> {
                if (seen.add(key.apply(item))) {                      // add returns false for a repeat
                    return downstream.push(item);
                }
                return true;                                          // skip it, keep going
            }));
}
```

```java
List<Reading> readings = List.of(
        new Reading("a", 1), new Reading("b", 2), new Reading("a", 3));

readings.stream().gather(distinctBy(Reading::sensor)).toList();
// [Reading[sensor=a, value=1.0], Reading[sensor=b, value=2.0]]
```

The integrator returns a `boolean`: `true` means "send me more items", `false` means "I'm done, stop the stream". `downstream.push(item)` also returns `false` when the rest of the stream wants no more (for example after `limit`), so returning its result passes that signal along.

`Integrator.ofGreedy` is a hint that this integrator never stops early by itself, which lets the stream skip some checks. If your gatherer *can* stop early, use a plain lambda:

```java
// Emits numbers while they keep increasing, then stops the whole stream.
static Gatherer<Integer, ?, Integer> whileIncreasing() {
    class Last { Integer value; }
    return Gatherer.ofSequential(
            Last::new,
            (last, n, downstream) -> {
                if (last.value != null && n <= last.value) {
                    return false;           // stop
                }
                last.value = n;
                return downstream.push(n);
            });
}

Stream.of(1, 3, 5, 4, 6).gather(whileIncreasing()).toList();   // [1, 3, 5]
```

The local class `Last` is just a small mutable box for the state.

```smart header="Finisher and combiner"
A gatherer can also have a **finisher**, called after the last item (that's how `windowFixed` emits the last, shorter batch), and a **combiner**, which lets it run on a parallel stream. `Gatherer.ofSequential` with three arguments takes a finisher; `Gatherer.of` takes all four.
```

## Chaining gatherers

Gatherers can be chained with `andThen`, or simply by calling `.gather` twice:

```java
orderIds.stream()
        .gather(Gatherers.windowFixed(2))
        .gather(Gatherers.scan(() -> 0, (count, batch) -> count + batch.size()))
        .toList();
// [2, 4, 6, 7]   items sent after each batch
```

## When to use a gatherer

- The built-in operations (`map`, `filter`, `flatMap`, `takeWhile`...) are clearer when they fit. Use them first.
- Reach for a gatherer when the operation needs **memory between items** (windows, running totals, "first per key", "changes only") or needs to **stop early** based on what it has seen.
- If the logic only makes sense on the final result, a [collector](info:collectors) is the right tool: a collector ends the stream, a gatherer keeps it going.

## Summary

- `stream.gather(gatherer)` (Java 24+) adds a custom intermediate operation to a stream.
- `Gatherers` has ready-made ones: `windowFixed` (batches), `windowSliding` (overlapping windows), `scan` (running result), `fold` (final result as a stream), `mapConcurrent` (parallel mapping with a limit, order kept).
- A custom gatherer needs an initializer (state) and an integrator (per-item logic); build it with `Gatherer.ofSequential`.
- The integrator returns `true` to keep going and `false` to stop the stream.
