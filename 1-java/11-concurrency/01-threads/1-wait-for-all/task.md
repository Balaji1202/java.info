importance: 5

---

# Wait for all the imports

This program starts three threads, one per file, but prints "all imports done" too early:

```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        for (String file : List.of("a.csv", "b.csv", "c.csv")) {
            Thread t = new Thread(() -> System.out.println("importing " + file));
            t.run();
        }
        System.out.println("all imports done");
    }
}
```

Actually, it has two problems. Find them, and fix the program so the three imports run in parallel and "all imports done" is printed only after all of them have finished.
