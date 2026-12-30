deep: true

---

# Compiler, bytecode and the JVM

This is a deep dive: it builds on [Hello, world!](info:hello-world) and looks closely at what `javac` and `java` do. You can skip this article and the next two, and continue with [Maven basics](info:maven).

In Part 1 you ran programs with a click or `java Main.java`. Now let's see what actually happens between your source code and a running program. Understanding this helps with build tools, performance and error messages.

## Two steps: compile, then run

```
Main.java  ──javac──▶  Main.class  ──java (JVM)──▶  running program
 (source)              (bytecode)
```

### 1. Compiling

The compiler, `javac`, checks your code (syntax, types, missing methods) and translates it into **bytecode**, stored in `.class` files, one per class.

```bash
javac Main.java
ls
# Main.java  Main.class
```

Bytecode is a set of simple instructions for an imaginary computer. You can peek at it:

```bash
javap -c Main
```

```
public static void main(java.lang.String[]);
  Code:
     0: getstatic     #7   // Field java/lang/System.out:Ljava/io/PrintStream;
     3: ldc           #13  // String Hello, world!
     5: invokevirtual #15  // Method java/io/PrintStream.println:(Ljava/lang/String;)V
     8: return
```

You never need to write or read bytecode, but it's good to know it's there.

### 2. Running

The `java` command starts the **Java Virtual Machine** (JVM). The JVM:

1. **loads** the classes it needs, from your code and from libraries on the classpath, as they're first used,
2. **verifies** the bytecode is safe (no jumping to invalid places, no type cheating),
3. **executes** it, first by interpreting it, then by compiling frequently used parts to native machine code (see [JIT compilation and performance](info:jit)),
4. **manages memory**, including garbage collection.

## Why the extra step?

Bytecode is the same on every platform. A `.class` or `.jar` file built on a Mac runs unchanged on a Linux server or a Windows laptop, as long as it has a JVM. That's Java's "write once, run anywhere" promise, and why libraries are distributed as JARs rather than source code or per-platform binaries.

## Compile-time vs run-time errors

Knowing the two phases makes errors easier to place:

| When | Examples | Caught by |
|---|---|---|
| Compile time | syntax errors, wrong types, missing methods, unhandled checked exceptions | `javac` (and your IDE, as you type) |
| Run time | `NullPointerException`, `ClassCastException`, `ClassNotFoundException`, `OutOfMemoryError` | the JVM, while running |

Static typing moves many mistakes into the first row, where they're cheap to fix.

## Class versions

Each `.class` file records which Java version it was compiled for. A JVM can run bytecode from its own version or older, but not newer. Running code compiled for Java 25 on a Java 21 JVM fails with:

```
UnsupportedClassVersionError: Main has been compiled by a more recent version of the Java Runtime
(class file version 69.0), this version of the Java Runtime only recognizes class file versions up to 65.0
```

The fix is to run with a newer JVM, or compile for the older version (`javac --release 21`). Build tools have a setting for this, which you'll see in [pom.xml explained](info:pom).

## Other JVM languages

The JVM runs bytecode, and it doesn't care which language produced it. **Kotlin**, **Scala**, **Groovy** and **Clojure** all compile to bytecode, and can use Java libraries directly. Gradle build files are often written in Kotlin or Groovy for this reason.

## Summary

- `javac` compiles `.java` source into `.class` bytecode; `java` starts the JVM to run it.
- Bytecode is platform-independent, which is why JARs run anywhere.
- The JVM loads, verifies and executes classes, and manages memory.
- A JVM can't run bytecode compiled for a newer Java version.
