# Exceptions: try, catch, finally

Things go wrong in every program: a user types letters where a number is expected, a file is missing, the network is down. Java reports such problems with **exceptions**.

## What an exception is

When something goes wrong, Java creates an **exception object** describing the problem and **throws** it. Normal execution stops immediately, and Java looks for code that can handle the exception. If nothing handles it, the program crashes and prints a stack trace:

```java
int n = Integer.parseInt("abc");
System.out.println("never printed");
```

```
Exception in thread "main" java.lang.NumberFormatException: For input string: "abc"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:565)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at Main.main(Main.java:3)
```

Read a stack trace from the top: the first line says what went wrong, and the line that mentions your own class (`Main.main`) shows where in your code it happened. The exact line numbers inside the JDK vary between Java versions.

## try and catch

To handle an exception, put the risky code in a `try` block and the handling code in a `catch` block:

```java
String input = "abc";
try {
    int n = Integer.parseInt(input);
    System.out.println("You entered " + n);
} catch (NumberFormatException e) {
    System.out.println("'" + input + "' is not a number");
}
System.out.println("The program continues");
```

- If the code in `try` runs without problems, `catch` is skipped.
- If an exception of the named type is thrown, the rest of the `try` block is skipped and the `catch` block runs.
- Either way, the program continues after the `try`/`catch`.

The variable `e` is the exception object. Useful methods:

```java
e.getMessage()      // "For input string: \"abc\""
e.printStackTrace() // prints the full stack trace
```

## Catching several types

```java
try {
    int index = Integer.parseInt(args[0]);
    System.out.println(items[index]);
} catch (NumberFormatException e) {
    System.out.println("Please give a number");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("No such item, or no argument given");
}
```

Java checks the `catch` blocks in order and runs the first one that matches. When several types need the same handling, combine them with `|`:

```java
} catch (NumberFormatException | ArrayIndexOutOfBoundsException e) {
    System.out.println("Invalid input: " + e.getMessage());
}
```

## The exception hierarchy

Exceptions are objects, organized in a class hierarchy:

```
Throwable
├── Error                      serious JVM problems: OutOfMemoryError, StackOverflowError
└── Exception
    ├── IOException            (checked) file and network problems
    ├── SQLException           (checked) database problems
    └── RuntimeException       (unchecked) programming errors
        ├── NullPointerException
        ├── IllegalArgumentException
        │   └── NumberFormatException
        ├── IllegalStateException
        ├── IndexOutOfBoundsException
        └── ArithmeticException
```

A `catch` block catches the named type **and all its subtypes**. `catch (IllegalArgumentException e)` also catches `NumberFormatException`. That's why more specific types must be listed before more general ones.

Don't catch `Error`; those indicate problems your code can't reasonably fix. The difference between *checked* and *unchecked* exceptions is the topic of the [next article](info:checked-unchecked).

## finally

A `finally` block runs **no matter what**: whether the `try` succeeds, an exception is caught, or an exception escapes uncaught:

```java
try {
    startTransaction();
    doWork();
    commit();
} catch (Exception e) {
    rollback();
} finally {
    System.out.println("Done, either way");
}
```

It's meant for cleanup. In modern Java, most cleanup is done with [try-with-resources](info:try-with-resources) instead.

## Throwing exceptions yourself

Your code can throw exceptions too, typically to reject invalid input:

```java
public void withdraw(double amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("amount must be positive, got " + amount);
    }
    if (amount > balance) {
        throw new IllegalStateException("insufficient funds");
    }
    balance -= amount;
}
```

Choosing the type:

- `IllegalArgumentException`: the caller passed a bad argument.
- `IllegalStateException`: the object isn't in a state where this operation makes sense.
- `NullPointerException` (via `Objects.requireNonNull(x, "x")`): a required value is missing.
- `UnsupportedOperationException`: the operation isn't supported at all.
- Your own exception classes for business rules: see [Custom exceptions](info:custom-exceptions).

Write messages that would help someone fix the problem: include the bad value.

## Don't swallow exceptions

The worst thing you can do with an exception is ignore it:

```java
try {
    saveOrder(order);
} catch (Exception e) {
    // nothing here
}
```

If saving fails, nobody will ever know, and the bug will be very hard to find. At a minimum, log it. If you can't handle an exception meaningfully, it's usually better to let it propagate to code that can.

## When to catch

Catch an exception where you can **do something useful** about it: retry, use a default, show a helpful message, or translate it into a different error. Don't wrap every line in `try`/`catch` "just in case". In web applications, a central handler usually turns uncaught exceptions into error responses. See [Error handling in APIs](info:error-handling-api).

## Summary

- Exceptions signal errors; uncaught ones crash the program with a stack trace.
- `try { } catch (Type e) { }` handles exceptions of that type and its subtypes.
- `finally` always runs; use it (or try-with-resources) for cleanup.
- `throw new IllegalArgumentException("...")` rejects invalid input.
- Never silently swallow exceptions.
