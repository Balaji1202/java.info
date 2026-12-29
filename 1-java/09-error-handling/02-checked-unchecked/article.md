# Checked and unchecked exceptions

Java has a feature that few other languages share: **checked exceptions**. The compiler forces you to deal with certain exceptions. Understanding the difference is essential for reading Java code.

## Unchecked exceptions

Subclasses of `RuntimeException` (and `Error`) are **unchecked**. You may catch them, but the compiler doesn't require it:

```java
int n = Integer.parseInt(text);   // may throw NumberFormatException; no handling required
```

They usually indicate **programming errors**: passing a bad argument, calling a method on `null`, using an index that's out of range. The fix is usually to change the code, not to catch the exception.

## Checked exceptions

All other subclasses of `Exception` are **checked**. If a method can throw one, the compiler requires that you either **catch** it or **declare** it.

```java
import java.nio.file.Files;
import java.nio.file.Path;

String text = Files.readString(Path.of("notes.txt"));
// error: unreported exception IOException; must be caught or declared to be thrown
```

`Files.readString` declares that it `throws IOException`, because reading a file can fail for reasons outside your program's control: the file is missing, permissions are wrong, the disk fails.

### Option 1: catch it

```java
try {
    String text = Files.readString(Path.of("notes.txt"));
    System.out.println(text);
} catch (IOException e) {
    System.out.println("Couldn't read notes: " + e.getMessage());
}
```

### Option 2: declare it with throws

```java
static String loadNotes() throws IOException {
    return Files.readString(Path.of("notes.txt"));
}
```

Now `loadNotes` passes the responsibility to its callers, who in turn must catch or declare it. `main` can also declare `throws Exception`, which is fine for small programs.

## Why checked exceptions exist

The idea is that some failures are **expected** and recoverable: a file may be missing, a network call may time out. Java's designers wanted the compiler to make sure you think about them.

## The debate

In practice, checked exceptions are controversial:

- They're noisy: `throws` clauses spread through many methods.
- They don't work well with lambdas: a `Function` can't throw a checked exception.
- People often "handle" them badly just to make the compiler happy, by swallowing them.

Most modern Java libraries and frameworks, including Spring, use **unchecked** exceptions almost exclusively. Spring, for example, converts the checked `SQLException` into unchecked `DataAccessException` subclasses.

## Wrapping checked exceptions

A common pattern is to catch a checked exception and rethrow it as an unchecked one, keeping the original as the **cause**:

```java
static String loadConfig(Path path) {
    try {
        return Files.readString(path);
    } catch (IOException e) {
        throw new UncheckedIOException("Failed to read config " + path, e);
    }
}
```

Passing `e` as the cause keeps the original stack trace, which you'll see as "Caused by: …" in logs. Always pass the cause when wrapping.

## Guidance for your own code

- Use **unchecked** exceptions (extend `RuntimeException`) for your own exception types. That's the modern default.
- When you call a method that throws a checked exception, catch it where you can handle it; otherwise wrap it in an unchecked exception with the cause.

## Summary

- Unchecked exceptions (`RuntimeException` and subclasses) don't need to be caught or declared.
- Checked exceptions (other `Exception` subclasses, like `IOException`) must be caught or declared with `throws`.
- Modern code mostly uses unchecked exceptions; wrap checked ones with the original as the cause.
