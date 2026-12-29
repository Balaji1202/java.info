# Conditional branching: if and ?:

Programs need to make decisions: show an error if the password is wrong, give a discount if the cart is large enough. The `if` statement runs code only when a condition is true.

## if

```java
int age = 20;

if (age >= 18) {
    System.out.println("You can vote.");
}
```

The condition goes in parentheses and must be a `boolean`. If it's `true`, the block runs; otherwise it's skipped.

```smart
Unlike some languages, Java won't treat a number or a string as true or false. `if (count)` doesn't compile; write `if (count > 0)`.
```

## else

`else` runs when the condition is false:

```java
if (age >= 18) {
    System.out.println("You can vote.");
} else {
    System.out.println("Too young to vote.");
}
```

## else if

To check several conditions in order, chain them with `else if`. Java checks each one from top to bottom and runs the **first** block whose condition is true:

```java
int score = 72;

if (score >= 90) {
    System.out.println("A");
} else if (score >= 75) {
    System.out.println("B");
} else if (score >= 60) {
    System.out.println("C");
} else {
    System.out.println("Fail");
}
// prints C
```

Order matters. If the `score >= 60` check came first, a score of 95 would print "C".

## Always use braces

When a block has just one statement, Java lets you leave out the braces:

```java
if (age >= 18)
    System.out.println("You can vote.");
```

Avoid this. If someone later adds a second line, it will look like it's inside the `if` but won't be:

```java
if (age >= 18)
    System.out.println("You can vote.");
    System.out.println("Welcome!");   // runs ALWAYS, despite the indentation
```

Always writing braces prevents this bug entirely.

## The conditional operator ? :

For choosing between two **values**, there's a compact operator with three parts:

```java
String status = age >= 18 ? "adult" : "minor";
```

Read it as: *condition* `?` *value if true* `:` *value if false*. It's the same as:

```java
String status;
if (age >= 18) {
    status = "adult";
} else {
    status = "minor";
}
```

Use `? :` for short, simple choices. When the expressions get long, or when you'd be tempted to nest them, an `if` is easier to read:

```java
// hard to read: don't do this
String grade = score >= 90 ? "A" : score >= 75 ? "B" : score >= 60 ? "C" : "Fail";
```

For choosing among many fixed values, the [switch expression](info:switch) is often cleaner still.

## Summary

- `if (condition) { ... }` runs a block when the condition is true; `else` handles the other case.
- `else if` chains check conditions top to bottom, and only the first match runs.
- Always use braces.
- `condition ? a : b` picks between two values.
