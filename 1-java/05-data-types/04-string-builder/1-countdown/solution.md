```java
public class Main {
    static String countdown(int from) {
        StringBuilder sb = new StringBuilder();
        for (int i = from; i >= 1; i--) {
            sb.append(i).append("... ");
        }
        sb.append("Liftoff!");
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(countdown(5));
        System.out.println(countdown(1));
        System.out.println(countdown(0));
    }
}
```

Output:

```
5... 4... 3... 2... 1... Liftoff!
1... Liftoff!
Liftoff!
```

The loop appends each number followed by `"... "`, and `"Liftoff!"` is appended once at the end. For `countdown(0)` the loop doesn't run at all, so only `"Liftoff!"` remains. `toString()` turns the builder into a regular `String` to return.
