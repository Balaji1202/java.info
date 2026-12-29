# Queue, Deque and other collections

Lists, sets and maps cover most needs. This article introduces the remaining common collections: queues for processing items in order, and a few specialized classes.

## Queue: first in, first out

A queue is like a line at a counter: items join at the back and leave from the front.

```java
Queue<String> tasks = new ArrayDeque<>();
tasks.offer("download");    // add to the back
tasks.offer("resize");
tasks.offer("upload");

tasks.peek()     // "download": look at the front without removing
tasks.poll()     // "download": remove and return the front
tasks.poll()     // "resize"
tasks.size()     // 1
```

`poll` and `peek` return `null` when the queue is empty. (There are also `add`, `remove` and `element`, which throw an exception instead.)

## Deque: both ends

A **deque** ("deck", double-ended queue) can add and remove at both ends. `ArrayDeque` is the standard implementation. It's also the right tool for a **stack** (last in, first out), like a pile of plates:

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("page1");     // add to the top
stack.push("page2");
stack.push("page3");

stack.pop()      // "page3": remove from the top
stack.peek()     // "page2"
```

A browser's back button, undo history and checking matched brackets are classic stack problems.

```smart
You'll see an old `Stack` class in some code. Prefer `ArrayDeque`, which is faster and better designed.
```

## PriorityQueue: always get the smallest

A `PriorityQueue` hands out items in priority order rather than arrival order. By default the smallest comes out first:

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(5, 1, 8, 3));
pq.poll()   // 1
pq.poll()   // 3
```

With a comparator, you control the priority:

```java
record Job(String name, int priority) { }

PriorityQueue<Job> jobs = new PriorityQueue<>(
        Comparator.comparingInt(Job::priority).reversed());   // highest priority first
jobs.offer(new Job("email", 1));
jobs.offer(new Job("payment", 10));
jobs.poll()   // payment
```

Printing a `PriorityQueue` shows its internal layout, not sorted order. Only `poll` gives sorted order.

## Summary table

| Need | Use |
|---|---|
| Ordered list, access by position | `ArrayList` |
| Unique items, fast lookup | `HashSet` (`LinkedHashSet` for order, `TreeSet` for sorted) |
| Key → value lookup | `HashMap` (`LinkedHashMap`, `TreeMap`) |
| First in, first out | `ArrayDeque` as a `Queue` |
| Last in, first out (stack) | `ArrayDeque` as a `Deque` |
| Always take the smallest/highest | `PriorityQueue` |
| Keys are enum values | `EnumMap`, `EnumSet` |
| Shared between threads | concurrent collections ([Atomic variables and concurrent collections](info:concurrent-collections)) |

## Sequenced collections (Java 21)

Java 21 added a common interface for collections with a defined order, called `SequencedCollection`. It gives lists, deques, `LinkedHashSet` and `TreeSet` the same methods for both ends:

```java
list.getFirst();  list.getLast();
list.addFirst(x); list.addLast(x);
list.removeFirst(); list.removeLast();
list.reversed();   // a reversed view
```

Sorted sets like `TreeSet` support everything except `addFirst` and `addLast`, since their order is decided by sorting. Maps with an order, `LinkedHashMap` and `TreeMap`, get matching methods through `SequencedMap`: `firstEntry()`, `lastEntry()`, `pollFirstEntry()` and `reversed()`.

## Summary

- `Queue` (via `ArrayDeque`): `offer` to add, `poll` to take from the front, `peek` to look.
- `Deque` as a stack: `push`, `pop`, `peek`.
- `PriorityQueue` always returns the smallest item, or the first by your comparator.
- Java 21 gives ordered collections `getFirst`, `getLast` and `reversed`.
