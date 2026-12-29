importance: 5

---

# Load a dashboard

Write `loadDashboard()` that fetches the weather and the news **in parallel** with a `StructuredTaskScope`, and returns `"Weather: Sunny | News: Java 25 released"`.

Use these stand-ins for slow services:

```java
static String fetchWeather() throws InterruptedException {
    Thread.sleep(300);
    return "Sunny";
}

static String fetchNews() throws InterruptedException {
    Thread.sleep(200);
    return "Java 25 released";
}
```

The whole call should take about 300 ms, not 500. Then make `fetchNews` throw an exception and check that `loadDashboard()` fails instead of returning half a dashboard.

Remember to run with `--enable-preview`.
