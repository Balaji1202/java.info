# Methods

As programs grow, you'll find yourself writing the same steps again and again. A **method** gives a block of code a name so you can run it whenever you need it. (Other languages call these *functions*. In Java they always live inside a class, so they're called methods.)

## Declaring and calling a method

```java
public class Main {
    static void greet() {
        System.out.println("Hello!");
    }

    public static void main(String[] args) {
        greet();
        greet();
    }
}
```

`greet()` is called twice, so "Hello!" is printed twice.

For now, we'll mark our methods `static` so we can call them directly from `main`. You'll learn exactly what `static` means in [Static fields and methods](info:static).

## Parameters

Methods become far more useful when you give them input. **Parameters** are variables listed in the parentheses:

```java
static void greet(String name) {
    System.out.println("Hello, " + name + "!");
}

greet("Asha");   // Hello, Asha!
greet("Ravi");   // Hello, Ravi!
```

Each parameter has a type. Multiple parameters are separated by commas:

```java
static void printTotal(String item, int quantity, double price) {
    System.out.println(item + ": " + quantity * price);
}

printTotal("Pen", 3, 10.5);   // Pen: 31.5
```

The values you pass in are called **arguments**. They must match the parameters in number, order and type. `printTotal("Pen", "three", 10.5)` won't compile.

## Return values

A method can calculate something and send it back with `return`. Replace `void` with the type of value it returns:

```java
static int square(int n) {
    return n * n;
}

int result = square(5);               // 25
System.out.println(square(3) + 1);    // 10
```

`void` means "returns nothing". Any other return type means the method **must** return a value of that type on every path:

```java
static String sign(int n) {
    if (n > 0) {
        return "positive";
    } else if (n < 0) {
        return "negative";
    }
    return "zero";   // without this line: "missing return statement"
}
```

`return` also ends the method immediately. This lets you handle special cases early, a pattern called a **guard clause**:

```java
static double average(int[] numbers) {
    if (numbers.length == 0) {
        return 0;   // nothing to average: leave right away
    }
    int sum = 0;
    for (int n : numbers) {
        sum += n;
    }
    return (double) sum / numbers.length;
}
```

## Parameters are copies

When you pass a primitive, the method receives a **copy** of the value. Changing the parameter doesn't affect the caller's variable:

```java
static void tryToChange(int x) {
    x = 100;
}

int value = 5;
tryToChange(value);
System.out.println(value);   // still 5
```

For objects it's more subtle: the method gets a copy of the *reference*, so it can change the object's contents. See [Object references, copying and null](info:references).

## Overloading

Several methods can share a name if their parameters differ. Java picks the right one based on the arguments:

```java
static int add(int a, int b) { return a + b; }
static double add(double a, double b) { return a + b; }
static int add(int a, int b, int c) { return a + b + c; }

add(1, 2);       // calls the first
add(1.5, 2.5);   // calls the second
add(1, 2, 3);    // calls the third
```

`System.out.println` is overloaded too: there are versions for `int`, `double`, `String`, `boolean` and more.

## Variable scope

A variable declared inside a method (or inside any block) exists only within it:

```java
static void a() {
    int local = 5;
}

static void b() {
    System.out.println(local);   // error: cannot find symbol
}
```

This is a good thing: each method's variables are private to it, so methods can't accidentally interfere with each other.

## Naming methods

Methods do things, so name them with verbs in camelCase: `calculateTotal`, `sendEmail`, `isValid`, `findUserById`. Methods that return a boolean often start with `is`, `has` or `can`.

A good method does **one thing**, and its name says what. If you struggle to name a method, it's probably doing too much.

A method can also call itself. That's called recursion, and it's the topic of the [next article](info:recursion).

## Summary

- A method is a named, reusable block of code.
- Parameters pass data in; `return` passes a result out. `void` means no result.
- Primitive arguments are copied; the method can't change the caller's variable.
- Methods can be overloaded with different parameter lists.
- Variables declared in a method exist only inside it.
