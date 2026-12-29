# Code structure

Now that you've seen a complete program, let's look at the building blocks of Java code.

## Statements

A **statement** is a single instruction. Each one ends with a semicolon:

```java
System.out.println("One");
System.out.println("Two");
```

You can put several statements on one line, but it's harder to read, so don't:

```java
System.out.println("One"); System.out.println("Two"); // works, but avoid
```

Java does **not** insert semicolons for you. Forgetting one is the most common beginner error. The compiler reports `';' expected` and points to the spot right after the last word on that line.

## Blocks

A **block** is a group of statements wrapped in curly braces `{ }`. Blocks appear everywhere: around a class body, a method body, the body of an `if` or a loop.

```java
public class Main {                      // class block starts
    public static void main(String[] args) {   // method block starts
        System.out.println("Inside main");
    }                                    // method block ends
}                                        // class block ends
```

Every `{` must have a matching `}`. Indenting the contents of each block by four spaces makes this structure visible. IntelliJ does it automatically, and **Reformat Code** (Ctrl+Alt+L / ⌥⌘L) fixes it if it gets messy.

## Whitespace

Java ignores extra spaces, tabs and line breaks between words. These two are identical to the compiler:

```java
int total=price*quantity;
int total = price * quantity;
```

Use the second style. Whitespace is for humans.

## Case sensitivity

Java is case-sensitive. `main`, `Main` and `MAIN` are three different names, and `system.out.println` (lowercase `s`) won't compile.

## Comments

Comments are notes for humans; the compiler ignores them.

```java
// A one-line comment runs to the end of the line.

/*
   A multi-line comment
   can span several lines.
*/

System.out.println("Hi"); // comments can follow code too
```

There's a third kind, `/** ... */`, called a Javadoc comment, used for documentation. We'll cover it in [Comments and Javadoc](info:comments).

A handy trick: to temporarily disable a line of code, comment it out. In IntelliJ, press **Ctrl+/** (⌘/ on Mac) to toggle comments on the current line.

## Keywords

Some words are reserved by the language and can't be used as names: `class`, `public`, `static`, `void`, `int`, `if`, `else`, `for`, `while`, `return`, `new`, `true`, `false`, `null` and several dozen others. Your IDE colors them differently so they're easy to spot.

## Summary

- Statements end with `;`. Blocks are grouped with `{ }`.
- Indentation and spacing don't matter to Java but matter a lot to readers.
- Java is case-sensitive.
- Comments use `//` or `/* */`.
