```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

public class Main {
    static String fetchWeather() throws InterruptedException {
        Thread.sleep(300);
        return "Sunny";
    }

    static String fetchNews() throws InterruptedException {
        Thread.sleep(200);
        return "Java 25 released";
    }

    static String loadDashboard() throws InterruptedException {
        try (var scope = StructuredTaskScope.open()) {
            Subtask<String> weather = scope.fork(Main::fetchWeather);
            Subtask<String> news = scope.fork(Main::fetchNews);

            scope.join();

            return "Weather: " + weather.get() + " | News: " + news.get();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        long start = System.currentTimeMillis();
        System.out.println(loadDashboard());
        System.out.println("took about " + (System.currentTimeMillis() - start) + " ms");
    }
}
```

Run it with `java --enable-preview Main.java`. It prints the dashboard line, then a time a little over 300 ms (the exact number varies).

The two fetches run at the same time, so the total is the slower one (300 ms), not the sum.

If `fetchNews` throws, the default policy cancels `fetchWeather` and `scope.join()` throws `StructuredTaskScope.FailedException`, with the original exception as its cause. `loadDashboard()` never reaches the `return`, so the caller can't get half a dashboard by accident.
