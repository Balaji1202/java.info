# Variables

Programs work with information: a user's name, a price, the number of items in a cart. To store information and use it later, we use **variables**.

## Declaring a variable

A variable is a named box that holds a value. In Java, every variable has a **type** that says what kind of value it can hold.

```java
int age;          // declare a variable named age that holds whole numbers
age = 30;         // assign it a value
```

Usually you declare and assign in one step:

```java
int age = 30;
String name = "Asha";
double price = 19.99;
boolean isMember = true;
```

The pattern is always: **type**, **name**, `=`, **value**, `;`.

Once a variable exists, use its name to read its value:

```java
int age = 30;
System.out.println(age);        // 30
System.out.println(age + 1);    // 31
```

## Changing a value

You can assign a new value to a variable at any time, as long as it's the same type:

```java
int score = 10;
score = 15;           // fine
score = score + 5;    // read the old value, add 5, store the result: 20
score = "high";       // compile error: a String is not an int
```

Notice that you only write the type once, when you **declare** the variable. Writing it again creates a second variable with the same name, which Java doesn't allow:

```java
int score = 10;
int score = 20;   // error: variable score is already defined
```

## Constants: final

If a value should never change, mark the variable `final`:

```java
final double VAT_RATE = 0.18;
VAT_RATE = 0.2;   // compile error: cannot assign a value to final variable
```

Using `final` makes your intent clear and protects you from accidental changes. By convention, constants that are fixed for the whole program are written in `UPPER_SNAKE_CASE`.

## Naming rules

Variable names:

- may contain letters, digits, `_` and `$`,
- must not start with a digit,
- must not be a single `_` on its own,
- must not be a keyword like `class` or `int`,
- are case-sensitive: `count` and `Count` are different.

Java's convention is **camelCase** for variables: start lowercase, and capitalize each following word.

```java
int itemCount;          // good
String firstName;       // good
double totalPriceInRupees;  // good, if long
int x;                  // legal, but says nothing
int item_count;         // legal, but not Java style
```

Good names matter more than you'd think. `remainingAttempts` explains itself; `r` makes the reader guess.

## A variable must be assigned before use

Java won't let you read a variable that doesn't have a value yet:

```java
int total;
System.out.println(total); // error: variable total might not have been initialized
```

This rule prevents a whole class of bugs where a program accidentally uses garbage values.

## Type inference with var

Since Java 10, you can let the compiler figure out the type of a local variable from the value you assign:

```java
var age = 30;          // int
var name = "Asha";     // String
```

The variable still has a fixed type; you just don't have to write it. We'll discuss when to use `var` in [Local variable type inference: var](info:var). While learning, writing the type explicitly helps you see what's going on.

## Summary

- Declare variables with a type and a name: `int count = 0;`.
- A variable can only hold values of its type.
- `final` makes a variable unchangeable after it's assigned.
- Use descriptive camelCase names.
