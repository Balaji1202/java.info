```java
public class Main {
    sealed interface Shape permits Circle, Rectangle, Triangle { }
    record Circle(double radius) implements Shape { }
    record Rectangle(double width, double height) implements Shape { }
    record Triangle(double base, double height) implements Shape { }

    static double area(Shape shape) {
        return switch (shape) {
            case Circle(double r) -> Math.PI * r * r;
            case Rectangle(double w, double h) -> w * h;
            case Triangle(double b, double h) -> b * h / 2;
        };
    }

    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Circle(1)));
        System.out.println(area(new Rectangle(3, 4)));
        System.out.println(area(new Rectangle(5, 5)));
        System.out.println(area(new Triangle(6, 2)));
    }
}
```

Output:

```
3.14
12.0
25.0
6.0
```

Each `case` matches one record type and pulls out its components in the same step, so there are no casts and no accessor calls.

Without the `Triangle` case, the program no longer compiles:

```
error: the switch expression does not cover all possible input values
```

Because `Shape` is sealed, the compiler knows the full list of shapes and checks that the switch handles each one. That's also why no `default` is needed. If someone later adds a `Hexagon` to the `permits` list, every switch that forgets it becomes a compile error, instead of a bug found in production.
