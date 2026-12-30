deep: true

---

# Memory: stack and heap

This is a deep dive: it builds on [Garbage collection](info:garbage-collection) and [references](info:references), and looks at the stack, the heap and garbage collectors. You can skip it and continue with [Maven basics](info:maven).

The JVM organizes memory into areas with different purposes. The two that matter most for understanding your programs are the **stack** and the **heap**.

## The stack

Each thread has its own **stack**. Every time a method is called, a **frame** is pushed onto the stack, holding that call's parameters and local variables. When the method returns, its frame is popped and those variables disappear.

```java
public static void main(String[] args) {
    int a = 5;
    int result = square(a);
}

static int square(int n) {
    int r = n * n;
    return r;
}
```

While `square` runs, the stack looks like this:

```
┌──────────────────────┐
│ square: n=5, r=25    │  ← top: the current method
├──────────────────────┤
│ main: a=5, result=?  │
└──────────────────────┘
```

That's exactly what a stack trace shows: the frames on the stack when an exception happened, top first.

Stack memory is small (around 1 MB per thread by default) and very fast. If a method calls itself endlessly, frames pile up until there's no room left:

```java
static int forever(int n) {
    return forever(n + 1);
}
// java.lang.StackOverflowError
```

## The heap

All **objects** live on the **heap**, a large area shared by every thread. A local variable on the stack holds only a **reference** to the object:

```java
static void example() {
    int count = 3;                          // the value 3 is on the stack
    String name = "Asha";                   // the reference is on the stack; the String is on the heap
    List<String> list = new ArrayList<>();  // same: the list object is on the heap
}
```

```
 STACK (example's frame)        HEAP
 count = 3
 name  ──────────────────────▶  "Asha"
 list  ──────────────────────▶  ArrayList [ ]
```

When `example` returns, its frame is gone. The objects stay on the heap until the garbage collector finds that nothing refers to them anymore (see [Garbage collection](info:garbage-collection)).

This picture explains several things from Part 1:

- Why assigning one object variable to another shares the object: you copied a reference.
- Why threads can interfere with each other's objects but not each other's local variables: the heap is shared, stacks are not.

## Heap size

The JVM picks a maximum heap size based on available memory, by default a quarter of the machine's (or container's) memory. You can set it:

```bash
java -Xmx2g -jar app.jar     # maximum heap: 2 GB
java -Xms512m -jar app.jar   # initial heap: 512 MB
```

In containers, a percentage is often more practical:

```bash
java -XX:MaxRAMPercentage=75 -jar app.jar
```

If the heap fills up with objects that are still reachable, the JVM throws `OutOfMemoryError: Java heap space`. Usually that's a memory leak (see [Garbage collection](info:garbage-collection)) or simply too small a heap for the workload.

## Garbage collectors

The JVM ships with several collectors, tuned for different goals. **G1** is the default and a good balance for most applications. **ZGC** keeps pauses extremely short, even with very large heaps, which suits latency-sensitive services (since Java 23 it always runs in its generational mode). You choose with a flag such as `-XX:+UseZGC`, but the default is fine until measurements say otherwise.

## Summary

- Each thread has a stack of frames holding method parameters and local variables.
- Objects live on the shared heap; variables hold references to them.
- Deep or infinite recursion causes `StackOverflowError`; a full heap causes `OutOfMemoryError`.
- Set the maximum heap with `-Xmx` or `-XX:MaxRAMPercentage`.
