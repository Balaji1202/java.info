# instanceof and pattern matching

Sometimes you have a variable of a general type and need to know the object's actual class. `instanceof` checks that.

## Checking the type

```java
Object value = "hello";

if (value instanceof String) {
    System.out.println("It's a string");
}
```

`x instanceof Type` is `true` if `x` is an instance of `Type` or any of its subtypes. For `null`, it's always `false`, so you don't need a separate null check.

## Casting

Once you know the type, you can **cast** the reference to that type to use its methods:

```java
if (value instanceof String) {
    String s = (String) value;
    System.out.println(s.length());
}
```

A cast to the wrong type fails at run time with a `ClassCastException`, which is why you check with `instanceof` first.

## Pattern matching: check and cast in one step

The check-then-cast pattern is so common that Java 16 combined them:

```java
if (value instanceof String s) {
    System.out.println(s.length());   // s is already a String
}
```

If the check succeeds, the new variable `s` is ready to use. You can even use it in the same condition:

```java
if (value instanceof String s && !s.isBlank()) {
    System.out.println("Non-blank text: " + s);
}
```

## Switching on types

When there are several possibilities, a `switch` with type patterns is cleaner than a chain of `if`s:

```java
static String describe(Object o) {
    return switch (o) {
        case null -> "nothing";
        case Integer i when i > 100 -> "a big number: " + i;
        case Integer i -> "a number: " + i;
        case String s -> "text of length " + s.length();
        case List<?> list -> "a list of " + list.size() + " items";
        default -> "something else: " + o;
    };
}
```

- Each `case Type name` matches and binds the variable.
- `when` adds an extra condition (a **guard**).
- More specific cases must come before more general ones.
- `case null` handles null explicitly; without it, a null throws a `NullPointerException`.

This becomes especially powerful with sealed types and records. See [Sealed classes and interfaces](info:sealed) and [Pattern matching in switch](info:pattern-matching).

## Use it sparingly

Checking types is sometimes necessary, for example when handling different kinds of messages or input. But if you write code like this:

```java
if (shape instanceof Circle c) { area = Math.PI * c.r() * c.r(); }
else if (shape instanceof Square s) { area = s.side() * s.side(); }
```

ask whether the logic belongs in the classes themselves, as an overridden `area()` method. That's what [polymorphism](info:polymorphism) is for. The exception is sealed hierarchies, where switching on types is a deliberate, checked design.

## Summary

- `x instanceof Type` checks an object's type; it's `false` for `null`.
- `x instanceof Type t` checks and binds a typed variable in one step.
- `switch` with type patterns handles several types cleanly, with `when` guards and `case null`.
- Prefer polymorphism when the behavior belongs to the classes themselves.
