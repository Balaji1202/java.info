```java
static String get(HttpClient client, String url) throws IOException, InterruptedException {
    HttpRequest request = HttpRequest.newBuilder(URI.create(url))
            .timeout(Duration.ofSeconds(10))
            .GET()
            .build();

    HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

    int status = response.statusCode();
    if (status < 200 || status > 299) {
        throw new ApiException(status, response.body());
    }
    return response.body();
}
```

`send` throws only when there's no response at all: the server can't be reached, or the timeout runs out. A `404` or `500` comes back as a normal `HttpResponse`, so checking `statusCode()` is the helper's job.

The client is a parameter rather than created inside the method, so the whole program can share one `HttpClient`, built once with a `connectTimeout`.
