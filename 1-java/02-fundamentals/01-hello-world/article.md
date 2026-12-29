# Hello, world!

Every programming journey starts with a program that prints a greeting. Here's Java's:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

Save it as `Main.java` and run it with `java Main.java` (or the ▶ button in your IDE). You'll see:

```
Hello, world!
```

Compared with some other languages, that's a lot of words for one line of output. Let's go through them one by one. You don't need to understand every detail yet, but you should know roughly what each part is for.

## The class

```java
public class Main {
    ...
}
```

In Java, all code lives inside a **class**. A class is a container for related code and data. We'll study classes properly in [Classes and objects](info:classes). For now, think of it as the box your program goes in.

- `public` means the class can be used from anywhere.
- `class` says we're defining a class.
- `Main` is its name. Class names start with a capital letter by convention.
- The curly braces `{ }` mark where the class begins and ends.

```warn header="File name must match"
A `public` class must be in a file with exactly the same name, including capitalization. `public class Main` must live in `Main.java`. If they don't match, you get a compile error.
```

## The main method

```java
public static void main(String[] args) {
    ...
}
```

A **method** is a named block of code that performs a task. When you run a Java program, the JVM looks for a method called `main` and starts there. It's the entry point.

- `public`: the JVM must be able to call it from outside the class.
- `static`: it belongs to the class itself, so the JVM can call it without creating an object first. (See [Static fields and methods](info:static).)
- `void`: it doesn't return any value.
- `main`: the special name the JVM looks for.
- `String[] args`: a list of text values passed in from the command line. We'll rarely use it.

## The statement

```java
System.out.println("Hello, world!");
```

This line does the actual work:

- `System` is a built-in class that gives access to the system the program runs on.
- `out` is the standard output stream: normally your terminal or the IDE's console.
- `println` means "print line": it prints the text and then moves to a new line.
- `"Hello, world!"` is a **string**, a piece of text. Strings are written in double quotes.
- The `;` ends the statement. Every statement in Java ends with a semicolon.

There's also `System.out.print`, which doesn't add a line break:

```java
System.out.print("Hello, ");
System.out.print("world");
System.out.println("!");
// prints: Hello, world!
```

## A shorter form (Java 25)

Since Java 25, small programs can skip the class declaration and the long `main` signature. This is called a **compact source file**:

```java
void main() {
    IO.println("Hello, world!");
}
```

Java wraps it in a class for you. `IO.println` is a shorter way to print. The `IO` class was also added in Java 25, and you can use it in any program, not only in compact source files.

This form is great for quick experiments and scripts. Real applications, though, are always made of regular classes, and you'll see the full form everywhere in existing code. So this tutorial uses the full form, and you should be comfortable reading both.

## Running with arguments

The `args` parameter receives words typed after the program name:

```java
public class Greet {
    public static void main(String[] args) {
        System.out.println("Hello, " + args[0] + "!");
    }
}
```

```bash
java Greet.java Asha
# Hello, Asha!
```

`args[0]` means "the first argument". If you run it without any arguments, the program crashes with an `ArrayIndexOutOfBoundsException`, because there is no first argument. You'll learn how to handle such cases soon.

## Summary

- All code lives in a class; a `public` class must be in a file of the same name.
- The program starts in `public static void main(String[] args)`.
- `System.out.println(...)` prints a line of text.
- Statements end with `;` and blocks are wrapped in `{ }`.
