# try-with-resources

Some objects hold **resources** outside the JVM: open files, network connections, database connections. They must be closed when you're done, or your program will eventually run out of them. The garbage collector doesn't do this promptly.

## The problem

Closing correctly by hand is surprisingly hard:

```java
BufferedReader reader = new BufferedReader(new FileReader("data.txt"));
String line = reader.readLine();   // if this throws...
reader.close();                    // ...this never runs
```

The classic fix used `finally`, with nested null checks and a second `try` around `close()`. It was long and easy to get wrong.

## try-with-resources

Declare the resource in parentheses after `try`. Java closes it automatically when the block ends, whether normally or because of an exception:

```java
try (BufferedReader reader = Files.newBufferedReader(Path.of("data.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    System.out.println("Couldn't read file: " + e.getMessage());
}
// reader is closed here, guaranteed
```

## Multiple resources

Separate them with semicolons. They're closed in reverse order:

```java
try (var in = Files.newInputStream(source);
     var out = Files.newOutputStream(target)) {
    in.transferTo(out);
}
```

## Which objects work?

Any object whose class implements the `AutoCloseable` interface, which has a single method, `close()`. That includes streams, readers, writers, database connections, `Scanner`, network sockets and executors. Your own classes can implement it too:

```java
public class Timer implements AutoCloseable {
    private final long start = System.nanoTime();
    private final String label;

    public Timer(String label) { this.label = label; }

    @Override
    public void close() {
        System.out.println(label + " took " + (System.nanoTime() - start) / 1_000_000 + " ms");
    }
}

try (var t = new Timer("loading")) {
    loadData();
}
// prints "loading took 42 ms" even if loadData throws
```

## Suppressed exceptions

If the body throws an exception and then `close()` also throws, Java keeps the first one (the more important one) and attaches the second as a **suppressed** exception, visible with `e.getSuppressed()` and in stack traces. The old `finally` approach would lose the original exception.

## In practice

In Spring applications, the framework manages database connections and most other resources for you. You'll use try-with-resources mostly when working with files, streams and low-level clients. Whenever you open something that has a `close()` method, reach for it.

## Summary

- Resources like files and connections must be closed.
- `try (Resource r = ...) { }` closes `r` automatically, even on exceptions.
- Works with anything that implements `AutoCloseable`, including your own classes.
