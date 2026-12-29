# Default and static methods in interfaces

Originally, interfaces could only declare methods, never implement them. Since Java 8, interfaces can also contain **default methods** (with a body) and **static methods**.

## Default methods

A default method provides an implementation that implementing classes get for free, and may override:

```java
public interface Greeter {
    String name();

    default String greet() {
        return "Hello, " + name() + "!";
    }
}

public class Person implements Greeter {
    private final String name;
    public Person(String name) { this.name = name; }

    @Override
    public String name() { return name; }
}

new Person("Asha").greet();   // "Hello, Asha!"
```

A default method can call the interface's other methods, like `name()` here.

### Why they exist

Default methods were added so interfaces could gain new methods without breaking every class that already implements them. When Java 8 added `forEach` to `Iterable` and `removeIf` to `Collection`, millions of existing classes kept working, because those methods came with default implementations.

They're also handy for convenience methods built on top of the core ones:

```java
public interface Shape {
    double area();

    default boolean isLargerThan(Shape other) {
        return area() > other.area();
    }
}
```

### Conflicts

If a class implements two interfaces that both provide a default method with the same signature, the class must override it and choose:

```java
public class Robot implements Walker, Swimmer {
    @Override
    public String move() {
        return Walker.super.move();   // explicitly use Walker's version
    }
}
```

## Static methods

Interfaces can hold static helper methods, often factory methods:

```java
public interface Shape {
    double area();

    static Shape square(double side) {
        return () -> side * side;   // a lambda implementing Shape (see Lambda expressions)
    }
}

Shape s = Shape.square(3);
```

You've used these already: `List.of(...)`, `Map.of(...)` and `Comparator.comparing(...)` are static methods on interfaces.

## Private methods

Interfaces can also have `private` methods (Java 9+) to share code between default methods without exposing it.

## Interfaces still have no state

Even with default methods, an interface can't have instance fields. It can't store data, only describe and implement behavior. That's the main remaining difference from an abstract class.

## Summary

- `default` methods have a body; implementing classes inherit them and may override.
- `static` methods on interfaces are called through the interface name, like `List.of`.
- Interfaces still can't have instance fields.
