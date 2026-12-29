# Sealed classes and interfaces

Normally anyone can extend a class or implement an interface. A **sealed** type restricts that: it lists exactly which classes are allowed to be its subtypes. Since Java 17.

## Declaring a sealed interface

```java
public sealed interface Shape permits Circle, Square, Rectangle { }

public record Circle(double radius) implements Shape { }
public record Square(double side) implements Shape { }
public record Rectangle(double width, double height) implements Shape { }
```

- `sealed ... permits A, B, C` names the only allowed subtypes.
- Each permitted subtype must be `final` (records are automatically), `sealed` itself, or `non-sealed` (which opens it up again).
- The permitted classes must be in the same module as the sealed type, or, if you don't use modules, in the same package. If they're in the same file, you can leave out `permits` and Java infers it.

## Why seal a type?

Because the compiler then knows **every possible subtype**. That makes switches exhaustive without a `default`:

```java
static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Square s -> s.side() * s.side();
        case Rectangle r -> r.width() * r.height();
    };
}
```

If someone adds `Triangle` to the `permits` list, every switch like this stops compiling until it handles triangles. You can't forget a case.

## Modeling alternatives

Sealed types are ideal when a value is "one of a fixed set of shapes", each with different data. For example, the result of a payment attempt:

```java
public sealed interface PaymentResult {
    record Success(String transactionId) implements PaymentResult { }
    record Declined(String reason) implements PaymentResult { }
    record Error(Exception cause) implements PaymentResult { }
}

String message = switch (result) {
    case PaymentResult.Success s -> "Paid! Ref " + s.transactionId();
    case PaymentResult.Declined d -> "Card declined: " + d.reason();
    case PaymentResult.Error e -> "Something went wrong, please retry";
};
```

This combination of sealed interfaces, records and pattern matching is sometimes called **data-oriented programming**. It's a different style from classic polymorphism:

- With **polymorphism**, each class carries its own behavior (`shape.area()`). Adding a new class is easy; adding a new operation means editing every class.
- With **sealed types and switch**, behavior lives in functions that switch over the cases. Adding a new operation is easy; adding a new case means updating every switch, and the compiler tells you where.

Both are valid. Use sealed types when the set of cases is fixed and you expect to add operations.

## Summary

- `sealed ... permits ...` restricts which classes can extend or implement a type.
- Permitted subtypes must be `final`, `sealed` or `non-sealed`.
- Switches over sealed types are exhaustive: no `default` needed, and missed cases are compile errors.
- Sealed interfaces plus records model "one of these alternatives" data.
