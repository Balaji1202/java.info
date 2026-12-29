# Fundamentals recap

This chapter briefly sums up what you've learned so far, with a focus on the details that commonly trip people up.

## Program structure

```java
public class Main {                           // all code lives in a class
    public static void main(String[] args) {  // the program starts here
        System.out.println("Hi");             // statements end with ;
    }
}
```

- A `public` class must live in a file with the same name: `Main.java`.
- Run a single file with `java Main.java`.
- Java is case-sensitive. Blocks use `{ }`.

## Variables and types

```java
int count = 0;              // whole numbers
long id = 9_000_000_000L;   // big whole numbers
double price = 9.99;        // decimals
boolean done = false;       // true / false
char letter = 'A';          // one character, single quotes
String name = "Asha";       // text, double quotes
final int MAX = 10;         // can't be changed
var total = 42;             // type inferred: int
```

- Every variable has a fixed type.
- A local variable must be assigned before it's read.
- Primitives can't be `null`. Objects can, and calling a method on `null` crashes.

## Operators

- `int / int` is integer division: `7 / 2` is `3`.
- `%` is the remainder.
- `+` with a `String` joins text, evaluated left to right.
- `=` assigns; `==` compares.
- **Compare strings with `.equals()`, never `==`.**
- `&&` and `||` short-circuit, so `x != null && x.isEmpty()` is safe.

## Conversions

```java
double d = 5;                    // widening: automatic
int i = (int) 5.9;               // narrowing: explicit cast, gives 5
int n = Integer.parseInt("42");  // text → number
String s = String.valueOf(42);   // number → text
```

## Control flow

```java
if (a > b) { ... } else if (a == b) { ... } else { ... }

String size = n > 100 ? "big" : "small";

String kind = switch (day) {
    case "SAT", "SUN" -> "weekend";
    default -> "weekday";
};

for (int i = 0; i < 10; i++) { ... }
for (String item : items) { ... }
while (condition) { ... }
```

- Always use braces, even for one-line bodies.
- Arrow-style `switch` doesn't fall through; old `case X:` style does unless you `break`.

## Methods

```java
static int add(int a, int b) {
    return a + b;
}
```

- Parameters have types; the return type comes before the name (`void` if none).
- Primitive arguments are copied.
- Methods can be overloaded with different parameter lists.

## What's next

You now know enough to write small programs. Before moving on to objects, the next section covers habits that make code easier to work with: debugging, coding style, comments and automated tests.
