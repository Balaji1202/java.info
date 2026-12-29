```java
for (int row = 1; row <= 4; row++) {
    for (int i = 0; i < row; i++) {
        System.out.print("*");
    }
    System.out.println();
}
```

Or, using a built-in method: `System.out.println("*".repeat(row));`
