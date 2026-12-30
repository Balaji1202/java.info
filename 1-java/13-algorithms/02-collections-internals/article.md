deep: true

---

# How collections work inside

This is a deep dive: it builds on [Algorithmic complexity](info:complexity) and the collections chapter, and shows how `ArrayList`, `HashMap` and friends work inside. You can skip it and continue with [Design principles: SOLID](info:solid).

You can use `ArrayList` and `HashMap` without knowing how they work. But knowing a little about their insides explains their performance, and why some rules (like overriding `hashCode` with `equals`) exist.

## ArrayList: a growable array

An `ArrayList` keeps its items in an ordinary array, usually with some spare room at the end:

```
size = 3, capacity = 5
[ "a" | "b" | "c" |  –  |  – ]
```

- **`get(i)`** jumps straight to position `i`: **O(1)**.
- **`add(x)`** at the end puts `x` in the next free slot: O(1). When the array is full, the list allocates a bigger array (about 1.5×) and copies everything over. That copy is O(n), but it happens rarely, so adding is O(1) *on average* ("amortized").
- **`add(0, x)`** or **`remove(0)`** must shift every other item along by one: **O(n)**.
- **`contains(x)`** and **`indexOf(x)`** check items one by one: **O(n)**.

If you know roughly how many items you'll add, `new ArrayList<>(10_000)` sets the initial capacity and avoids repeated copying.

## LinkedList: a chain of nodes

A `LinkedList` stores each item in a separate node that points to the next and previous nodes:

```
[a] ⇄ [b] ⇄ [c]
```

- Adding or removing at either end is O(1).
- **`get(i)`** has to walk the chain from one end: **O(n)**.
- Each node is a separate object, which uses more memory and is slow for the CPU's caches.

In practice `ArrayList` beats it almost everywhere, and `ArrayDeque` is better for queues and stacks.

## HashMap: buckets and hash codes

A `HashMap` keeps an array of **buckets**. To store a key:

1. Call `key.hashCode()` to get a number.
2. Use that number to pick a bucket (roughly `hash % bucketCount`).
3. Put the key–value pair in that bucket.

To look up a key, it computes the hash again, goes straight to that bucket, and uses `equals` to find the exact key among the few entries there.

```
bucket 0: –
bucket 1: ("pen" → 10)
bucket 2: ("book" → 3) → ("lamp" → 5)     two keys landed in the same bucket
bucket 3: –
```

- Lookups, inserts and removals are **O(1) on average**: one hash, one bucket, a few `equals` calls.
- When the map gets about 75% full (the **load factor**), it doubles its bucket array and redistributes every entry (rehashing).
- If many keys share a bucket, that bucket gets slow. When one bucket holds more than 8 entries (and the map has at least 64 buckets), Java turns it into a small balanced tree. If the keys are `Comparable`, like `String` and `Integer`, the worst case is then O(log n) rather than O(n).

This explains the rules from [equals and hashCode](info:equals-hashcode):

- **Equal keys must have equal hash codes**, or the lookup searches the wrong bucket and misses the key.
- **Don't change a key after inserting it.** Its hash code would change, and the map would look in a different bucket from the one where it's stored.
- **A bad `hashCode`** (say, always returning 1) puts everything in one bucket, and the map becomes slow.

`HashSet` is a `HashMap` underneath, using only the keys.

## TreeMap: a sorted tree

A `TreeMap` stores keys in a **red-black tree**, a binary search tree that keeps itself balanced. Each node's left subtree has smaller keys, and its right subtree larger ones:

```
        "m"
       /   \
    "d"     "s"
   /  \       \
 "a"  "f"     "z"
```

- Finding, inserting and removing are **O(log n)**: each step goes left or right, halving the remaining keys.
- Keys are always in order, which makes range queries possible (`headMap`, `ceilingKey`…).
- It uses `compareTo` or a `Comparator` instead of `hashCode`.

## Summary of costs

| Operation | ArrayList | LinkedList | HashMap / HashSet | TreeMap / TreeSet |
|---|---|---|---|---|
| get by index | O(1) | O(n) | – | – |
| add at end | O(1)* | O(1) | – | – |
| insert/remove at front | O(n) | O(1) | – | – |
| contains / lookup by key | O(n) | O(n) | O(1)* | O(log n) |
| add / remove by key | – | – | O(1)* | O(log n) |
| kept sorted | no | no | no | yes |

\* on average

## Summary

- `ArrayList` is an array that grows: fast indexing and appending, slow inserts at the front and slow `contains`.
- `HashMap` hashes keys into buckets for O(1) average lookups; this depends on good `equals` and `hashCode`.
- `TreeMap` is a balanced tree: O(log n) operations, always sorted.
- Pick collections by the operations you'll do most.
