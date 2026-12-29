1. `ArithmeticException: / by zero`: the program divided a whole number by zero.
2. The first `at` line says where: line 9 of `Main.java`, inside `splitBill`. That's `return total / people;`.
3. The next line is the caller: line 5, in `main`, the line that prints "Each person pays".

So `people` was `0` when `main` called `splitBill`. Check for that case before calling the method:

```java
public class Main {
    public static void main(String[] args) {
        int total = 1200;
        int people = 0;
        if (people == 0) {
            System.out.println("Nobody to split the bill with.");
        } else {
            System.out.println("Each person pays: " + splitBill(total, people));
        }
    }

    static int splitBill(int total, int people) {
        return total / people;
    }
}
```

```
Nobody to split the bill with.
```

With `int people = 4;` it prints `Each person pays: 300`.

Notice that the error happened in `splitBill`, but the real cause was the value passed in from `main`. Reading the whole stack trace, not only the first line, often leads you to the actual mistake.
