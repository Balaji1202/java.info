# Diagnosing problems in a running JVM

Some problems only appear in production: the service gets slower over days, CPU sits at 100%, requests hang, or it crashes with `OutOfMemoryError`. The JDK includes excellent tools for looking inside a running JVM, without restarting it.

## Finding the process: jcmd

`jcmd` is the Swiss army knife. Run it on the machine (or inside the container) where the app runs:

```bash
jcmd                          # list Java processes and their IDs
jcmd <pid> VM.version
jcmd <pid> VM.flags           # the JVM options in use
jcmd <pid> GC.heap_info       # heap usage right now
jcmd <pid> help               # all available commands
```

In a container, use `docker exec -it <container> jcmd 1 ...`; the Java process is usually PID 1. Images with only a JRE may not include the diagnostic tools, so check what your base image ships.

## Hanging or slow: thread dumps

A **thread dump** is a snapshot of what every thread is doing at this moment: each thread's state and stack trace.

```bash
jcmd <pid> Thread.print > threads.txt
```

```
"http-nio-8080-exec-7" #54 daemon prio=5 os_prio=0 tid=0x... nid=0x... waiting on condition
   java.lang.Thread.State: TIMED_WAITING (parking)
	at jdk.internal.misc.Unsafe.park(Native Method)
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:181)
	at org.springframework.jdbc.datasource.DataSourceUtils.doGetConnection(...)
	...
	at com.example.bookmarks.BookmarkService.list(BookmarkService.java:42)
```

How to read it:

- Many request threads waiting in `HikariPool.getConnection`: the **connection pool is exhausted**. Look for slow queries or long transactions.
- Many threads in `SocketInputStream.read` inside an HTTP client: a **remote call without a timeout** is hanging. See [Resilience](info:resilience).
- Threads `BLOCKED` waiting for a monitor held by another thread: **lock contention**, and the dump reports actual **deadlocks** explicitly ("Found one Java-level deadlock").
- Take two or three dumps a few seconds apart. Threads stuck in the same place each time are the problem.

For virtual threads, use `jcmd <pid> Thread.dump_to_file -format=json threads.json`, which includes them.

## High CPU

Take a few thread dumps while CPU is high and look for `RUNNABLE` threads in your code that appear every time: an infinite loop, a pathological regex (see [Regular expressions in Java](info:regex)), or heavy work in a loop. A profiler, below, gives a precise picture.

## Running out of memory: heap dumps

If memory keeps growing until `OutOfMemoryError`, something is holding on to objects (see [Garbage collection](info:garbage-collection)). A **heap dump** captures every object in memory:

```bash
jcmd <pid> GC.heap_dump /tmp/heap.hprof
```

Better yet, have the JVM write one automatically when it runs out of memory:

```bash
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps -jar app.jar
```

Open the `.hprof` file in **Eclipse MAT** (Memory Analyzer Tool) or IntelliJ's profiler. Its "Leak Suspects" report and **dominator tree** show which objects keep the most memory alive, typically an ever-growing collection, cache or map.

```warn
Heap dumps contain everything in memory, including personal data, tokens and passwords. Handle them as sensitive files, and delete them when you're done.
```

## Continuous recording: Java Flight Recorder

**Java Flight Recorder** (JFR) records detailed events (CPU samples, allocations, GC pauses, locks, I/O) with very low overhead, so it can run in production:

```bash
jcmd <pid> JFR.start duration=60s filename=/tmp/recording.jfr
```

Or keep a rolling recording from startup:

```bash
java -XX:StartFlightRecording=maxage=1h,filename=/dumps/app.jfr -jar app.jar
```

Open recordings in **JDK Mission Control** or IntelliJ IDEA. You'll see which methods use the most CPU ("hot methods"), what allocates the most memory, how long GC pauses were, and where threads waited.

## GC logs

To understand memory behavior over time, enable GC logging:

```bash
java -Xlog:gc*:file=/dumps/gc.log:time,uptime -jar app.jar
```

Frequent, long, full collections with little memory freed each time mean the heap is too small or filling with live objects.

## A troubleshooting order

1. Check **metrics** and **logs**: when did it start, and what changed (a deployment, traffic, a dependency)?
2. Slow or hanging: **thread dumps**.
3. Memory growing: **heap usage** over time, then a **heap dump**.
4. Unclear CPU or latency: a **JFR recording**.
5. Fix, then add a metric, alert or test so you see it coming next time.

## Summary

- `jcmd` inspects running JVMs: flags, heap, threads, dumps and recordings.
- Thread dumps show what threads are doing: exhausted pools, hung calls, deadlocks.
- Heap dumps, analyzed in Eclipse MAT, reveal memory leaks; enable `HeapDumpOnOutOfMemoryError`.
- Java Flight Recorder profiles production safely; view recordings in JDK Mission Control.
