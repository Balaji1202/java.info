# Algorithmic complexity

Two programs can give the same answer, but one takes a millisecond and the other an hour. The difference is usually not the language or the computer, but **how the amount of work grows as the input grows**. Big-O notation is the vocabulary for that.

## Counting steps

Suppose we check whether a list of user IDs contains a duplicate:

```java
static boolean hasDuplicate(List<Long> ids) {
    for (int i = 0; i < ids.size(); i++) {
        for (int j = i + 1; j < ids.size(); j++) {
            if (ids.get(i).equals(ids.get(j))) {
                return true;
            }
        }
    }
    return false;
}
```

For `n` IDs, the inner comparison runs about `n²/2` times:

| n | comparisons |
|---|---|
| 10 | 45 |
| 1,000 | ~500,000 |
| 100,000 | ~5,000,000,000 |

Doubling the input quadruples the work. With a set, it's different:

```java
static boolean hasDuplicate(List<Long> ids) {
    Set<Long> seen = new HashSet<>();
    for (Long id : ids) {
        if (!seen.add(id)) {
            return true;
        }
    }
    return false;
}
```

Now each ID costs one `add`, which takes about the same time regardless of the set's size. For 100,000 IDs, that's 100,000 steps instead of five billion.

## Big-O notation

Big-O describes how the work grows with the input size `n`, ignoring constant factors and small terms. The first version is **O(n²)**, the second **O(n)**.

| Notation | Name | Example | n = 1,000,000 |
|---|---|---|---|
| O(1) | constant | `list.get(i)`, `map.get(key)` (on average) | 1 step |
| O(log n) | logarithmic | binary search in a sorted list | ~20 steps |
| O(n) | linear | loop over a list once | 1,000,000 |
| O(n log n) | linearithmic | good sorting algorithms | ~20,000,000 |
| O(n²) | quadratic | nested loops over the same list | 10¹² (far too slow) |
| O(2ⁿ) | exponential | naive recursive Fibonacci | impossible |

As a rough guide, a modern computer does around a hundred million simple steps per second. So O(n²) over a million items would take hours, while O(n log n) takes a fraction of a second.

## Rules of thumb

- **One loop over the input**: O(n).
- **Nested loops over the input**: O(n²). The usual suspect when something is slow.
- **Halving the problem each step**: O(log n).
- **Sorting**: O(n log n).
- **Calls inside loops count too.** `list.contains(x)` is a loop. Calling it inside another loop is O(n²), even though you only wrote one loop:

```java
for (Order o : orders) {
    if (blockedCustomers.contains(o.customerId())) { ... }   // O(n) each time if it's a List
}
```

Making `blockedCustomers` a `HashSet` turns the whole thing from O(n × m) into O(n).

## Memory counts too

Complexity applies to memory as well. The `HashSet` version above uses O(n) extra memory; the nested-loop version uses O(1). Often you trade memory for speed, which is usually a good deal, but not always (a set of a billion items won't fit in memory).

## Average and worst case

Some operations are fast on average but slow in rare cases. A `HashMap` lookup is O(1) on average, but if many keys land in the same bucket, it gets slower. Sorting algorithms have different worst cases. If you want to see where these numbers come from, the optional deep dive [How collections work inside](info:collections-internals) explains it.

## In backend code

The biggest wins in real services often come from the same idea applied to databases and networks:

- A query inside a loop (the [N+1 problem](info:lazy-loading)) is O(n) round trips; a join is one.
- A query without an index scans the whole table, O(n); with an index it's O(log n). See [Indexes and query performance](info:indexes).

## Summary

- Big-O describes how work grows with input size: O(1), O(log n), O(n), O(n log n), O(n²)…
- Nested loops over the same data, including hidden ones like `list.contains`, are the classic cause of slowness.
- Choosing the right data structure, such as a `HashSet` instead of a `List` for lookups, often changes the complexity class.
- The same thinking applies to database queries and network calls.
