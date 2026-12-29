# Polymorphism

**Polymorphism** ("many forms") means one piece of code can work with objects of different classes, and each object responds in its own way. It's one of the most important ideas in object-oriented programming.

## The idea

```java
public class Shape {
    public double area() { return 0; }
}

public class Circle extends Shape {
    private final double radius;
    public Circle(double radius) { this.radius = radius; }

    @Override
    public double area() { return Math.PI * radius * radius; }
}

public class Rectangle extends Shape {
    private final double width, height;
    public Rectangle(double w, double h) { width = w; height = h; }

    @Override
    public double area() { return width * height; }
}
```

Now look at this method:

```java
static double totalArea(List<Shape> shapes) {
    double total = 0;
    for (Shape s : shapes) {
        total += s.area();
    }
    return total;
}

totalArea(List.of(new Circle(1), new Rectangle(2, 3), new Circle(2)));   // 21.707963267948966
```

`totalArea` only knows about `Shape`. Yet `s.area()` runs the circle's formula for circles and the rectangle's for rectangles. Java picks the method based on the **actual class of the object** at run time, not the type of the variable. This is called **dynamic dispatch**.

## Why it matters

Suppose you add a `Triangle` class next month. `totalArea` works with it immediately, without a single change. Code that uses the general type (`Shape`) is open to new kinds of shapes, and closed to modification. That's what makes large programs manageable: new features are added as new classes rather than as edits scattered across existing code.

Compare the alternative without polymorphism:

```java
// Fragile: every new shape means editing this method
if (s is a circle) { ... }
else if (s is a rectangle) { ... }
else if (s is a triangle) { ... }
```

## Declared type vs actual type

```java
Shape s = new Circle(2);
```

- The **declared type** of `s` is `Shape`. It decides which methods you're *allowed* to call: only those that `Shape` has.
- The **actual type** of the object is `Circle`. It decides *which version* of the method runs.

```java
s.area();          // allowed (Shape has area()), runs Circle's version
s.getRadius();     // compile error: Shape has no getRadius()
```

If you really need `Circle`-specific methods, check the type first. See [instanceof and pattern matching](info:instanceof). But if you find yourself doing that often, it's usually a sign that the method belongs in the parent type.

## Polymorphism everywhere

You've already been using it:

```java
List<String> names = new ArrayList<>();
```

`names` is declared as `List`, but the object is an `ArrayList`. Every call runs `ArrayList`'s implementation. Switch to `new LinkedList<>()` and the same code runs `LinkedList`'s versions instead.

`System.out.println(obj)` calls `obj.toString()`, which runs whatever version the object's class defines. That's polymorphism too.

In practice, polymorphism through **interfaces** is even more common than through class inheritance. That's the topic of [Interfaces](info:interfaces). And the `Shape` class above, with its meaningless `return 0`, really should be **abstract**, which is next.

## Summary

- Polymorphism: code written for a general type works with any subtype, and each object behaves according to its own class.
- The declared type decides which methods you can call; the actual object decides which implementation runs.
- New subtypes work with existing code without changing it.
