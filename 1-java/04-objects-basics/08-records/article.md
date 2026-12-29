# Records

Many classes exist just to carry data: a point with `x` and `y`, a user with a name and email, the response from an API. Writing such a class properly takes a lot of code: private final fields, a constructor, getters, `equals`, `hashCode` and `toString`. **Records** (Java 16+) do all that in one line.

## A simple record

```java
public record Point(int x, int y) { }
```

That's the whole thing. Java automatically generates:

- a private `final` field for each component (`x`, `y`),
- a constructor that takes all components: `new Point(3, 4)`,
- accessor methods named after the components: `p.x()`, `p.y()` (no `get` prefix),
- `equals` and `hashCode` that compare all components,
- a readable `toString`: `Point[x=3, y=4]`.

```java
Point a = new Point(3, 4);
Point b = new Point(3, 4);

System.out.println(a.x());        // 3
System.out.println(a);            // Point[x=3, y=4]
System.out.println(a.equals(b));  // true: same contents
System.out.println(a == b);       // false: still two objects
```

## Records are immutable

There are no setters, and the fields are final. To "change" a record, create a new one:

```java
Point moved = new Point(a.x() + 1, a.y());
```

Immutable objects are simpler to reason about: they can be shared freely without anyone changing them unexpectedly. See [Immutability](info:immutability).

The immutability is shallow, though. If a component is a mutable object, such as an `ArrayList`, the record can't point to a different list, but the list itself can still be changed.

## Validation: the compact constructor

To check values when a record is created, write a **compact constructor**: no parameter list, and no assignments needed. Java assigns the fields after your code runs.

```java
public record Email(String value) {
    public Email {
        if (value == null || !value.contains("@")) {
            throw new IllegalArgumentException("invalid email: " + value);
        }
        value = value.strip().toLowerCase();   // you can also normalize
    }
}
```

## Adding methods

Records can have methods, static fields and static factory methods:

```java
public record Rectangle(double width, double height) {
    public double area() {
        return width * height;
    }

    public static Rectangle square(double side) {
        return new Rectangle(side, side);
    }
}
```

They can also implement interfaces. They **can't** extend other classes or declare extra instance fields beyond their components.

## Where records shine

- **DTOs**: the request and response objects of a web API. See [Request and response DTOs](info:dtos).
- **Value objects**: small types like `Money`, `Email`, `Coordinates` that are defined by their values.
- **Returning several values** from a method:

```java
record MinMax(int min, int max) { }

static MinMax minMax(int[] numbers) {
    int min = Integer.MAX_VALUE, max = Integer.MIN_VALUE;
    for (int n : numbers) {
        min = Math.min(min, n);
        max = Math.max(max, n);
    }
    return new MinMax(min, max);
}
```

- **Keys in maps and sets**, since `equals` and `hashCode` work correctly out of the box.

Records can even be declared inside a method, like `MinMax` above could be, when only that method needs them.

## When not to use a record

Use a regular class when the object needs to change over time (a shopping cart that items are added to), when it needs to hide its data, or when it must extend another class. JPA entities, which you'll meet in Part 2, are regular classes for these reasons.

## Summary

- `record Name(Type a, Type b) { }` creates an immutable data class.
- You get a constructor, accessors `a()`, `b()`, `equals`, `hashCode` and `toString` for free.
- Validate in a compact constructor.
- Use records for data carriers and value objects; use classes for things that change.
