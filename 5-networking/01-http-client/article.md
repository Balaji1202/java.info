# HttpClient

Java has a modern HTTP client built in, `java.net.http.HttpClient` (Java 11+). It's enough for calling APIs from plain Java programs, scripts and tools.

## A GET request

```java
import java.net.URI;
import java.net.http.*;
import java.time.Duration;

HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .build();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.github.com/repos/openjdk/jdk"))
        .header("Accept", "application/json")
        .timeout(Duration.ofSeconds(10))
        .GET()
        .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

System.out.println(response.statusCode());   // 200
System.out.println(response.body());         // JSON text
```

- Build one `HttpClient` and reuse it: it manages connections efficiently and is thread-safe.
- Each `HttpRequest` is immutable and can be sent many times.
- The **body handler** decides how to read the response: `ofString()`, `ofByteArray()`, `ofFile(path)`, `ofLines()`.

## A POST with JSON

```java
String json = """
        {"title": "Spring docs", "url": "https://spring.io"}
        """;

HttpRequest post = HttpRequest.newBuilder()
        .uri(URI.create("http://localhost:8080/api/bookmarks"))
        .header("Content-Type", "application/json")
        .POST(HttpRequest.BodyPublishers.ofString(json))
        .build();

HttpResponse<String> res = client.send(post, HttpResponse.BodyHandlers.ofString());
```

To send and receive objects, combine it with Jackson (see [JSON with Jackson](info:json)).

## Status codes aren't exceptions

`send` throws an exception only if the request couldn't be completed at all (no network, timeout). A `404` or `500` is a normal response. Check the status yourself:

```java
if (res.statusCode() >= 400) {
    throw new IllegalStateException("API error " + res.statusCode() + ": " + res.body());
}
```

## Asynchronous requests

`sendAsync` returns a `CompletableFuture` (see [CompletableFuture](info:completable-future)):

```java
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
        .thenApply(HttpResponse::body)
        .thenAccept(System.out::println)
        .join();
```

With [virtual threads](info:virtual-threads), the simpler blocking `send` scales just as well in most cases.

## Always set timeouts

Without timeouts, a request to a server that never answers can hang forever, tying up a thread. Set both `connectTimeout` on the client and `timeout` on each request.

## Summary

- `HttpClient` (built in) sends HTTP requests; build it once and reuse it.
- Build requests with `HttpRequest.newBuilder()`; choose a body handler for the response.
- HTTP error statuses don't throw: check `statusCode()`.
- Always set connect and request timeouts.
