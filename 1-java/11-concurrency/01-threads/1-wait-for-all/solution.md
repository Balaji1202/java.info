The two problems:

1. `t.run()` doesn't start a new thread. It runs the lambda in the main thread, so the imports run one after another. Use `start()`.
2. Nothing waits for the threads. Once you use `start()`, `main` would print "all imports done" right away. Keep the threads in a list and `join()` each one.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        List<Thread> workers = new ArrayList<>();

        for (String file : List.of("a.csv", "b.csv", "c.csv")) {
            Thread t = new Thread(() -> System.out.println("importing " + file));
            t.start();
            workers.add(t);
        }

        for (Thread t : workers) {
            t.join();
        }
        System.out.println("all imports done");
    }
}
```

One possible output:

```
importing a.csv
importing b.csv
importing c.csv
all imports done
```

The three "importing" lines may come out in any order, because the threads run at the same time. "all imports done" is always last: `join()` waits until each thread has finished.

Start all the threads first, then join them. If you joined each thread right after starting it, they would run one at a time again.
