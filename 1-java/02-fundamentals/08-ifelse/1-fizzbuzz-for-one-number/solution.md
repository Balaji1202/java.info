```java
if (n % 15 == 0) {
    System.out.println("FizzBuzz");
} else if (n % 3 == 0) {
    System.out.println("Fizz");
} else if (n % 5 == 0) {
    System.out.println("Buzz");
} else {
    System.out.println(n);
}
```

The `% 15` check must come first. Otherwise 15 would match `% 3` and print only "Fizz".
