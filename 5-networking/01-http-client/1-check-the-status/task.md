importance: 5

---

# Fail on error responses

Write a helper for calling APIs:

```java
static String get(HttpClient client, String url) throws IOException, InterruptedException
```

It sends a GET request with a 10-second timeout and returns the response body if the status is between 200 and 299. For any other status, it throws an `ApiException` that carries the status code and the body, so the caller can log what the server said:

```java
public class ApiException extends RuntimeException {
    private final int status;

    public ApiException(int status, String body) {
        super("HTTP " + status + ": " + body);
        this.status = status;
    }

    public int status() { return status; }
}
```
