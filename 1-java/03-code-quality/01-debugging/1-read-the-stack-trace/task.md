importance: 5

---

# Read the stack trace

A program that splits a restaurant bill crashes:

```java
public class Main {
    public static void main(String[] args) {
        int total = 1200;
        int people = 0;
        System.out.println("Each person pays: " + splitBill(total, people));
    }

    static int splitBill(int total, int people) {
        return total / people;
    }
}
```

```
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.splitBill(Main.java:9)
	at Main.main(Main.java:5)
```

Using only the stack trace and the code:

1. What went wrong?
2. On which line, and in which method?
3. Which line called that method?
4. Change `main` so that, when there are no people, it prints `Nobody to split the bill with.` instead of crashing.
