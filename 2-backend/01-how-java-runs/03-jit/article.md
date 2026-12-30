deep: true

---

# JIT compilation and performance

This is a deep dive: it builds on [Compiler, bytecode and the JVM](info:jvm) and explains how the JVM makes code fast while it runs. You can skip it and continue with [Maven basics](info:maven).

Java is sometimes thought of as slow because it runs bytecode instead of native code. In practice, long-running Java programs are very fast, thanks to the **just-in-time (JIT) compiler**.

## Interpreting, then compiling

When the JVM starts, it **interprets** bytecode instruction by instruction. That's slow, but it starts immediately. Meanwhile, the JVM counts how often each method runs. Methods that run often (**hot** code) are compiled to native machine code in the background:

1. First by a quick compiler (C1) that produces decent code fast.
2. Then, if the method stays hot, by an optimizing compiler (C2) that produces highly optimized code.

Because the JIT compiles while the program runs, it can optimize based on **real behavior**: which branches are actually taken, which classes actually appear at a call site. It can inline methods, remove unneeded checks, and more.

## Warm-up

The consequence: a Java application gets faster during its first seconds or minutes as hot code gets compiled. This is called **warm-up**. For a server that runs for days, it doesn't matter. For a command-line tool that runs for half a second, it does.

It also means naive timing is misleading:

```java
long start = System.nanoTime();
doWork();
System.out.println((System.nanoTime() - start) / 1_000_000 + " ms");
```

The first run includes class loading and interpretation. For serious measurements, use a benchmarking tool like **JMH** (Java Microbenchmark Harness), which handles warm-up and other pitfalls.

## Faster startup

Startup time matters for serverless functions and quickly scaling containers. Options include:

- **Class Data Sharing (CDS)** and **ahead-of-time (AOT) caches**: the JVM saves loaded and linked classes from a training run, and reuses them on later starts. The AOT cache arrived in Java 24 as part of Project Leyden; Java 25 made it easier to create (`java -XX:AOTCacheOutput=app.aot ...`) and also stores method profiles in it, so the JIT warms up sooner.
- **GraalVM Native Image** compiles the whole application ahead of time into a native executable. It starts in milliseconds and uses less memory, but builds take longer and some dynamic features (like reflection) need extra configuration. Spring Boot supports it.

## Performance advice for beginners

- **Write clear code first.** The JIT is good at optimizing ordinary, simple code.
- **Measure before optimizing.** Use a profiler (IntelliJ has one built in, and Java Flight Recorder ships with the JDK) to find where time actually goes. It's rarely where you'd guess.
- **Choose the right data structures**, such as a `HashMap` lookup instead of searching a list. That matters far more than micro-tweaks.
- **In backend services, the database and network usually dominate.** One unnecessary query costs more than thousands of lines of Java. See [Lazy loading and the N+1 problem](info:lazy-loading).

## Summary

- The JVM interprets bytecode first, then JIT-compiles hot methods to optimized native code.
- Applications get faster as they warm up; naive timing is misleading, so use JMH for benchmarks.
- CDS, AOT caches and GraalVM Native Image improve startup.
- Write clear code, and profile before optimizing.
