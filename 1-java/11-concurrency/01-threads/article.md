# Threads

So far, our programs have done one thing at a time, line after line. Real programs often need to do several things **at once**: a web server handles many users simultaneously, an app downloads files while staying responsive. That's **concurrency**, and Java's basic unit of it is the **thread**.

## What is a thread?

A thread is an independent path of execution within a program. Every Java program starts with one thread, the **main thread**, which runs `main`. You can start more, and they run at the same time (truly in parallel on multi-core CPUs, or taking turns on fewer cores).

## Starting a thread

Give a thread a task (a `Runnable`, usually written as a lambda) and start it:

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("worker: " + i);
            }
        });

        worker.start();   // runs the lambda in a new thread

        for (int i = 1; i <= 3; i++) {
            System.out.println("main: " + i);
        }

        worker.join();    // wait for the worker to finish
        System.out.println("done");
    }
}
```

The output interleaves unpredictably, and differs between runs:

```
main: 1
worker: 1
main: 2
main: 3
worker: 2
worker: 3
done
```

- `start()` launches the thread. (Calling `run()` instead would just run the code in the current thread, a common mistake.)
- `join()` waits until the thread finishes.

## Pausing: sleep

```java
Thread.sleep(500);   // pause the current thread for 500 milliseconds
```

`sleep` and `join` throw the checked `InterruptedException`. It means another thread asked this one to stop waiting. In simple programs, declaring `throws InterruptedException` on `main` is fine.

## Why concurrency is hard

Threads share the same memory: the same objects and fields. When two threads change the same data at the same time, the results can be wrong in ways that are rare, unpredictable and hard to reproduce:

```java
class Counter {
    int count = 0;
    void increment() { count++; }
}

Counter c = new Counter();
Thread a = new Thread(() -> { for (int i = 0; i < 100_000; i++) c.increment(); });
Thread b = new Thread(() -> { for (int i = 0; i < 100_000; i++) c.increment(); });
a.start(); b.start();
a.join(); b.join();
System.out.println(c.count);   // usually LESS than 200000!
```

`count++` looks like one step but is really three: read, add one, write. If both threads read the same value before either writes, one increment is lost. This is a **race condition**. The fix is in [Shared state and synchronization](info:synchronization).

## Don't manage threads by hand

Creating threads directly is fine for learning, but real code uses higher-level tools:

- **Executors** manage pools of threads for you. See [Executors and thread pools](info:executors).
- **CompletableFuture** combines asynchronous results. See [CompletableFuture](info:completable-future).
- **Virtual threads** make it cheap to use one thread per task. See [Virtual threads](info:virtual-threads).

In a Spring Boot web application, the framework handles threads for incoming requests. You'll still benefit from understanding what's going on, because every request runs on its own thread and any shared data must be thread-safe.

## Summary

- A thread is an independent path of execution; programs start with the main thread.
- `new Thread(runnable).start()` starts one; `join()` waits for it.
- Threads share memory, so concurrent changes to the same data cause race conditions.
- Prefer executors, `CompletableFuture` and virtual threads over raw threads.
