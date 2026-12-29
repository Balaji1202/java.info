# Garbage collection

Every object you create with `new` takes up memory. Programs create millions of objects, so something must free the memory of objects that are no longer needed. In Java, that's the **garbage collector** (GC).

## Reachability

An object is kept alive as long as it's **reachable**: as long as some chain of references leads to it from a "root", such as a local variable in a running method or a static field.

```java
BankAccount account = new BankAccount("Asha", 100);
account = new BankAccount("Ravi", 50);
```

After the second line, nothing refers to Asha's account anymore. It's unreachable, so it's garbage, and the GC will free its memory at some point.

Objects referring to each other don't keep each other alive. If two objects point at each other but nothing reachable points at either, both are collected.

```java
Person a = new Person();
Person b = new Person();
a.friend = b;
b.friend = a;
a = null;
b = null;
// both Person objects are now unreachable and can be collected
```

## When does it run?

You don't control that. The JVM runs the garbage collector when it decides memory is needed, usually in the background with very short pauses. There's a `System.gc()` method that *suggests* a collection, but you should practically never call it.

There's also no way to "delete" an object yourself. You simply stop referring to it.

## Memory leaks still exist

Garbage collection prevents most memory bugs, but not all. If you keep references to objects you don't need, they stay reachable and are never collected. The classic example is a static list that only grows:

```java
static List<Request> history = new ArrayList<>();

void handle(Request r) {
    history.add(r);   // every request is kept forever
}
```

Over days, a server with this code runs out of memory and crashes with `OutOfMemoryError`. If you need a cache, give it a size limit.

## Resources aren't memory

The GC frees memory, but it doesn't close files, network connections or database connections promptly. Those must be closed explicitly, which Java makes easy with [try-with-resources](info:try-with-resources).

## Should you care?

As a beginner, mostly no. Create objects freely; the JVM's collectors are very good at cleaning up short-lived ones. You'll think about the GC more when tuning large servers. See [Memory: stack and heap](info:memory) in Part 2 for how the JVM organizes memory.

## Summary

- The garbage collector frees memory of objects that are no longer reachable.
- You can't delete objects; you just drop references to them.
- Holding references you don't need, for example in a growing static list, still leaks memory.
- Files and connections must be closed explicitly; the GC doesn't handle them.
