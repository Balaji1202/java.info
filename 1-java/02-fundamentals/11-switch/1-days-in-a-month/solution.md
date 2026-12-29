```java
int days = switch (month) {
    case 2 -> 28;
    case 4, 6, 9, 11 -> 30;
    case 1, 3, 5, 7, 8, 10, 12 -> 31;
    default -> throw new IllegalArgumentException("Invalid month: " + month);
};
```

A `default` that throws an error is a common way to reject impossible values. See [Exceptions](info:exceptions).
