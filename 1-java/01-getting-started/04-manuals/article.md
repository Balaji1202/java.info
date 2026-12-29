# Manuals and specifications

As you learn, you'll want to look things up: what methods does `String` have? What exactly does `switch` do? This article lists the references that Java developers actually use.

## The API documentation (Javadoc)

The **Java SE API documentation** describes every class and method in the standard library. Search for "Java 25 API" and you'll land on Oracle's documentation site, which has a search box at the top right.

Each class page shows:

- what the class is for, often with examples,
- its constructors and methods, each with a description of parameters, return values and exceptions,
- the Java version where each method appeared ("Since: 11").

This is the reference you'll open most. For example, if you wonder how to check whether a string is empty or only spaces, the `String` page tells you about `isBlank()`.

```smart
In IntelliJ you don't need a browser for this. Put the cursor on a class or method name and press **F1** (macOS) or **Ctrl+Q** (Windows/Linux) to see its documentation right in the editor.
```

## Learning sites

- **dev.java** is Oracle's official learning site. Its "Learn" section has well-written tutorials on every part of the language, and it's a good companion to this one.
- **Baeldung** (baeldung.com) has thousands of short articles answering "how do I do X in Java or Spring?" Search results often point there.
- **Spring guides** (spring.io/guides) are short, hands-on tutorials for Spring Boot, which we use in Part 2.

## The specifications

For the deepest questions there are two formal documents:

- **The Java Language Specification (JLS)** defines exactly what every piece of Java syntax means.
- **The Java Virtual Machine Specification (JVMS)** defines the bytecode format and how the JVM must behave.

They're precise and long, and they're not meant for learning. You'll rarely need them, but it's good to know that when two people disagree about how Java works, the JLS settles it.

## JEPs: how Java evolves

New Java features are proposed as **JEPs** (JDK Enhancement Proposals), published on openjdk.org. Each JEP explains a feature's motivation, design and examples. When you read about "records (JEP 395)" or "virtual threads (JEP 444)", that's what the number refers to. JEPs are surprisingly readable and are the best way to understand *why* a feature exists.

Some features first appear as **preview features**. They're complete but may still change, so you must switch them on explicitly with `--enable-preview`. This tutorial sticks to finished features unless it says otherwise.

## Summary

- Use the **API documentation** (or F1/Ctrl+Q in IntelliJ) to look up classes and methods.
- **dev.java**, **Baeldung** and the **Spring guides** are good for learning and how-tos.
- The **JLS** is the formal definition of the language; **JEPs** explain new features.
