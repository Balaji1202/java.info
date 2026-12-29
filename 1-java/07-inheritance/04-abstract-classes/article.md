# Abstract classes

In the previous article, `Shape.area()` returned 0, which made no sense: there's no such thing as a plain "shape" with an area. We only ever want circles, rectangles and so on. An **abstract class** expresses exactly that.

## Declaring an abstract class

```java
public abstract class Shape {
    private final String color;

    protected Shape(String color) {
        this.color = color;
    }

    public String getColor() { return color; }

    public abstract double area();   // no body: subclasses must provide one

    public String describe() {
        return color + " shape with area " + String.format("%.2f", area());
    }
}
```

- `abstract class` means you **can't create objects** of this class directly: `new Shape("red")` doesn't compile.
- `abstract double area();` is an **abstract method**: it has no body, just a declaration ending in `;`.
- Every concrete (non-abstract) subclass **must** implement all abstract methods, or the compiler complains.
- An abstract class can still have fields, constructors and normal methods.

```java
public class Circle extends Shape {
    private final double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}

Shape s = new Circle("red", 1);
s.describe();   // "red shape with area 3.14"
```

## The template method pattern

Notice `describe()`. It's written once in `Shape`, but it calls `area()`, which each subclass fills in. The parent defines the overall steps; subclasses provide the specific parts. This is a common design called the **template method** pattern:

```java
public abstract class Report {
    public final String generate() {        // final: subclasses can't change the steps
        return header() + "\n" + body() + "\n" + footer();
    }

    protected String header() { return "=== Report ==="; }
    protected abstract String body();
    protected String footer() { return "=== End ==="; }
}
```

## Abstract class or interface?

Java also has interfaces, covered next, which serve a similar purpose. Rough guidance:

- Use an **interface** to describe a capability that unrelated classes might share ("can be compared", "can be saved"). A class can implement many interfaces. This is the more common choice in modern Java.
- Use an **abstract class** when subclasses share **state** (fields) and substantial code, and they truly are variations of one kind of thing.

## Summary

- An `abstract` class can't be instantiated; it exists to be extended.
- An `abstract` method has no body; concrete subclasses must implement it.
- Abstract classes can have fields, constructors and regular methods.
- Prefer interfaces for shared capabilities; abstract classes for shared state and code.
