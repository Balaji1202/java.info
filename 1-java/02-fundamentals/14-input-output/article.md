# Input and output

So far our programs have printed things. Now let's read input from the user and format output nicely.

## Printing, revisited

You know `println` and `print`. There's a third option, `printf`, for **formatted** output:

```java
String name = "Asha";
double total = 1234.5;
int items = 3;

System.out.printf("%s bought %d items for %.2f%n", name, items, total);
// Asha bought 3 items for 1234.50
```

The first argument is a **format string** with placeholders:

| Placeholder | Meaning |
|---|---|
| `%s` | any value, as text |
| `%d` | a whole number |
| `%f` | a decimal; `%.2f` means two digits after the point |
| `%n` | a line break |
| `%,d` | a number with thousands separators: `1,234,567` |
| `%5d` | right-align in 5 characters |

To build a formatted string without printing it, use `String.format` or the `formatted` method:

```java
String label = String.format("%.1f%%", 42.25);     // "42.3%"  (%% prints a %)
String line = "%s: %d".formatted("Score", 90);    // "Score: 90"
```

## Reading input with Scanner

The `Scanner` class reads text that the user types into the terminal:

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);

        System.out.print("What's your name? ");
        String name = in.nextLine();

        System.out.print("How old are you? ");
        int age = in.nextInt();

        System.out.println("Hi " + name + ", next year you'll be " + (age + 1));
    }
}
```

`import java.util.Scanner;` at the top tells Java where to find the `Scanner` class. You'll learn about imports in [Packages and imports](info:packages).

Useful `Scanner` methods:

| Method | Reads |
|---|---|
| `nextLine()` | the whole line as a `String` |
| `next()` | the next word |
| `nextInt()` | the next whole number |
| `nextDouble()` | the next decimal number |
| `hasNextInt()` | checks (without reading) whether the next input is a whole number |

### The nextInt/nextLine trap

Mixing `nextInt()` and `nextLine()` causes a classic bug:

```java
int age = in.nextInt();       // user types 30 and presses Enter
String city = in.nextLine();  // returns "" immediately!
```

`nextInt()` reads `30` but leaves the Enter key's line break behind. The next `nextLine()` sees that line break and returns an empty string. The simplest fix is to always read whole lines and convert them yourself:

```java
int age = Integer.parseInt(in.nextLine().strip());
String city = in.nextLine();
```

### Validating input

If the user types `abc` where a number is expected, `nextInt()` throws an `InputMismatchException`. Check first with `hasNextInt()`:

```java
System.out.print("Enter a number: ");
while (!in.hasNextInt()) {
    System.out.print("That's not a number. Try again: ");
    in.next();   // throw away the bad input
}
int n = in.nextInt();
```

## The IO class (Java 25)

Java 25 added a small `IO` class with simple methods for console programs:

```java
String name = IO.readln("What's your name? ");
IO.println("Hi " + name);
```

`IO.readln` prints a prompt and reads a line in one call. It's convenient for learning and small tools. `Scanner` is still worth knowing, because you'll see it everywhere and it can also read from files.

## Real-world note

Backend services, which most Java developers write, rarely read from the keyboard. Their input arrives as HTTP requests, database rows and files. Console input is mostly for learning and small command-line tools. Still, `printf`-style formatting is used everywhere, for example in log messages.

## Summary

- `printf` and `String.format` format text with placeholders like `%s`, `%d` and `%.2f`.
- `Scanner` reads typed input: `nextLine()`, `nextInt()` and friends.
- Avoid mixing `nextInt()` and `nextLine()`; read lines and parse them instead.
- Java 25's `IO.readln` and `IO.println` are handy shortcuts for console programs.
