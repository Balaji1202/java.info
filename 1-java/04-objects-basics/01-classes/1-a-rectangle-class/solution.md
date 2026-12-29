```java
public class Rectangle {
    double width;
    double height;

    double area() {
        return width * height;
    }

    double perimeter() {
        return 2 * (width + height);
    }
}
```

```java
Rectangle r1 = new Rectangle();
r1.width = 3;
r1.height = 4;

Rectangle r2 = new Rectangle();
r2.width = 10;
r2.height = 2;

System.out.println(r1.area());   // 12.0
System.out.println(r2.area());   // 20.0
```
