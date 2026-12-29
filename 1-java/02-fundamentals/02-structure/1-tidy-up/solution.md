It prints three lines. The line inside `/* ... */` is a comment, so it never runs:

```
Order received
Preparing order
Order shipped
```

The tidy version:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Order received");
        System.out.println("Preparing order");
        System.out.println("Order shipped");
    }
}
```

It prints exactly the same three lines. Java ignores extra spaces and line breaks, so the layout changes nothing for the compiler. It changes a lot for the reader: now you can see at a glance where the class and the method begin and end, and how many statements there are.

In IntelliJ, **Reformat Code** (Ctrl+Alt+L / ⌥⌘L) does most of this for you. Removing the commented-out line is up to you.
