# Shared state and synchronization

When several threads read and write the same data, you need to coordinate them. This article explains the main problems and Java's basic tools for solving them.

## The race condition, again

In [Threads](info:threads) we saw two threads incrementing a shared counter and losing updates. The problem: `count++` is a read–modify–write sequence, and the threads' steps interleave.

## synchronized

The `synchronized` keyword lets only **one thread at a time** run a piece of code for a given object:

```java
class Counter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int get() {
        return count;
    }
}
```

Every Java object has a built-in **lock**. A thread entering a `synchronized` method takes the object's lock; other threads trying to enter any synchronized method on the same object wait until it's released. Now the counter always reaches 200,000.

You can also synchronize just a block:

```java
public void transfer(Account from, Account to, double amount) {
    synchronized (this) {
        from.withdraw(amount);
        to.deposit(amount);
    }
}
```

Note that reads need synchronization too. Without it, one thread may see a stale value, or never see another thread's changes at all, because the compiler and the CPU are allowed to keep values in registers and caches and to reorder operations. Synchronization guarantees **visibility** as well as one-at-a-time access: everything a thread wrote before releasing a lock is visible to the next thread that takes the same lock.

## Deadlocks

Locks introduce a new danger. If thread 1 holds lock A and waits for lock B, while thread 2 holds B and waits for A, both wait forever. That's a **deadlock**. The usual prevention is to always acquire locks in the same order, or better, to avoid holding several locks at once.

## The best fix: don't share mutable state

Synchronization is easy to get subtly wrong. The most reliable approaches avoid the problem:

1. **Immutability.** Objects that never change, such as records with immutable fields, strings and `List.of(...)`, are safe to share between any number of threads without locking. See [Immutability](info:immutability).
2. **Confinement.** Keep data local to one thread, for example as local variables inside a task. Each web request in Spring works on its own objects.
3. **Thread-safe classes.** Use classes designed for concurrency, such as `AtomicInteger` and `ConcurrentHashMap`. See the [next article](info:concurrent-collections).
4. **Message passing.** Have threads hand results back (through `Future`s or queues) instead of writing to shared variables.

## volatile

A field marked `volatile` guarantees that a read sees the most recent write to it from any thread:

```java
private volatile boolean running = true;

public void stop() { running = false; }

public void loop() {
    while (running) { doWork(); }   // doWork() stands for your own code
}
```

`volatile` fixes visibility but not read–modify–write races: `volatile int count; count++;` is still broken. Use it for simple flags.

## Summary

- `synchronized` methods or blocks allow one thread at a time and make changes visible to other threads.
- Locks can deadlock; acquire them in a consistent order or avoid nesting.
- Prefer immutability, thread confinement and thread-safe classes over manual locking.
- `volatile` is for simple flags read by other threads.
