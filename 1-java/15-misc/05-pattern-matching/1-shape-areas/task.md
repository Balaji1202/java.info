importance: 4

---

# Areas of shapes

Model three shapes with a sealed interface and records:

- a circle with a radius,
- a rectangle with a width and a height,
- a triangle with a base and a height.

Write `static double area(Shape shape)` using a `switch` with record patterns and **no `default`**. Then:

```java
System.out.printf("%.2f%n", area(new Circle(1)));     // 3.14
System.out.println(area(new Rectangle(3, 4)));         // 12.0
System.out.println(area(new Rectangle(5, 5)));         // 25.0
System.out.println(area(new Triangle(6, 2)));          // 6.0
```

Finally, delete the `Triangle` case from the switch. What happens, and why is that useful?
