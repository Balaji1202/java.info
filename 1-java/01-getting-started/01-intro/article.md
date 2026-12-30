# An introduction to Java

Welcome! This tutorial teaches Java from the very beginning. You don't need to know any other programming language. By the end you'll be able to write real programs, and in Part 2 you'll build a web service that stores data in a database, the kind of work Java developers do every day.

Articles marked **Deep dive** are optional: you can skip them and still finish the course.

Let's start with what Java is and why it's worth learning.

## What is Java?

Java is a **general-purpose programming language**. You write instructions in a text file, and a computer carries them out. Java was created at Sun Microsystems by James Gosling's team and released in 1995. Today it's maintained by Oracle together with a large open-source community called **OpenJDK**.

Here is a tiny Java program:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

When you run it, it prints `Hello, world!`. Don't worry about all the words around the print line yet. We'll explain every one of them in the next few chapters.

## Where is Java used?

Java is one of the most widely used languages in the world. You'll find it in:

- **Backend servers.** Banks, online shops, airlines and streaming services run huge amounts of Java on their servers. This is where most Java jobs are.
- **Android apps.** Android was built around Java, and many apps are still written in Java or its close relative Kotlin.
- **Big data tools.** Systems like Apache Kafka, Hadoop and Elasticsearch are written in Java.
- **Desktop tools.** IntelliJ IDEA, the most popular Java editor, is itself written in Java. So is Minecraft (the original edition).

## What makes Java special?

### "Write once, run anywhere"

Most languages either turn your code into instructions for one specific kind of computer, or read your code line by line while running. Java does something in between:

1. The **compiler** (`javac`) turns your source code into **bytecode**, a compact format that no real processor understands.
2. The **Java Virtual Machine (JVM)** reads that bytecode and runs it on your actual computer.

Because there's a JVM for Windows, macOS, Linux and many other systems, the same compiled program runs on all of them. If you're curious, the optional deep dive [Compiler, bytecode and the JVM](info:jvm) looks at this closely.

### Statically typed

In Java, every variable has a **type** that is known before the program runs. If you say a variable holds a number, you can't accidentally put text into it:

```java
int age = 30;
age = "thirty"; // error: the compiler refuses to build this
```

This catches many mistakes early, before your program ever runs. It also lets your editor give excellent auto-completion, because it always knows what kind of value you're working with.

### Object-oriented

Java programs are organized around **objects**: bundles of data together with the actions you can perform on that data. A `BankAccount` object might hold a balance and offer `deposit` and `withdraw` actions. We'll spend a whole section on this, starting with [Classes and objects](info:classes).

### Automatic memory management

Some languages make you free up memory yourself, which is a common source of bugs. Java has a **garbage collector** that does it for you. You create objects, and when nothing uses them anymore, Java cleans them up.

### Backwards compatible

Code written for old versions of Java usually still runs on new ones. Companies love this, because it means their programs keep working for decades.

## Java versions

Java gets a new version every six months, in March and September. Every two years, one of them is a **Long-Term Support (LTS)** release, which companies use in production for years.

The recent LTS versions are **Java 17**, **Java 21** and **Java 25**. This tutorial is written for **Java 25**. Almost everything also works in Java 21, and where a feature needs a newer version, we'll say so.

```smart header="Java and JavaScript"
Despite the name, Java and JavaScript are completely different languages. JavaScript was named that way in 1995 for marketing reasons, when Java was the hot new thing. They look a bit alike on the surface, but they work very differently.
```

## What you'll need

To follow along you need two things:

1. **The JDK** (Java Development Kit), which includes the compiler and the JVM. See [Installing Java](info:install-jdk).
2. **An editor**, ideally IntelliJ IDEA. See [Code editors and IDEs](info:ide).

## Summary

- Java is a general-purpose, statically typed, object-oriented language.
- Your code is compiled to bytecode, which the JVM runs on any operating system.
- It's used heavily for backend servers, Android, and data infrastructure.
- This tutorial targets Java 25, the current long-term support version.
