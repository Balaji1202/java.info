# Calling other APIs from Spring

Backend services often call other services: a payment gateway, an email provider, another team's API. In Spring, the modern way to do this is **RestClient**, or, for a typed interface, an **HTTP interface client**.

## Setup

In Spring Boot 4, add the starter that provides the auto-configured client builder:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>
```

Without it, injecting `RestClient.Builder` fails with "No qualifying bean of type RestClient$Builder". (In Spring Boot 3, the web starter included it.)

## RestClient

Create a client for each external API, with its base URL, in configuration:

```java
@Configuration
public class ClientsConfig {
    @Bean
    RestClient previewClient(RestClient.Builder builder,
                             @Value("${preview.base-url}") String baseUrl) {
        return builder.baseUrl(baseUrl).build();
    }
}
```

Then use it in a service:

```java
@Service
public class PreviewService {
    private final RestClient client;

    public PreviewService(RestClient previewClient) {
        this.client = previewClient;
    }

    public PagePreview fetch(String url) {
        return client.get()
                .uri("/previews?url={url}", url)
                .retrieve()
                .body(PagePreview.class);
    }

    public PagePreview create(CreatePreview request) {
        return client.post()
                .uri("/previews")
                .contentType(MediaType.APPLICATION_JSON)
                .body(request)
                .retrieve()
                .body(PagePreview.class);
    }
}

record PagePreview(String title, String description, String imageUrl) { }
```

- The builder from Spring Boot already uses Spring's configured Jackson, so JSON conversion matches the rest of your app.
- `{url}` placeholders are encoded safely.
- `retrieve().body(Type.class)` converts the response; for lists, use `new ParameterizedTypeReference<List<PagePreview>>() {}`.

### Errors

By default, 4xx and 5xx responses throw `HttpClientErrorException` or `HttpServerErrorException`. Handle specific statuses explicitly:

```java
return client.get()
        .uri("/previews?url={url}", url)
        .retrieve()
        .onStatus(status -> status.value() == 404, (req, res) -> {
            throw new PreviewNotFoundException(url);
        })
        .body(PagePreview.class);
```

## HTTP interface clients

You can also describe the remote API as a Java interface and let Spring implement it, much like a Spring Data repository:

```java
public interface PreviewApi {
    @GetExchange("/previews")
    PagePreview fetch(@RequestParam String url);

    @PostExchange("/previews")
    PagePreview create(@RequestBody CreatePreview request);
}
```

```java
@Configuration
public class ClientsConfig {
    @Bean
    PreviewApi previewApi(RestClient previewClient) {
        return HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(previewClient))
                .build()
                .createClient(PreviewApi.class);
    }
}
```

Your services then depend on `PreviewApi`, a plain interface that's easy to mock in tests. (Spring Framework 7 also adds `@ImportHttpServices`, which registers such interfaces as beans with even less code.)

## Being a good client

Remote calls fail in ways local code doesn't:

- **Set connect and read timeouts.** Spring Boot has HTTP client properties for this (look for the `spring.http.client` settings in your IDE's auto-completion), or you can configure them on the client's request factory.
- **Don't call remote APIs inside database transactions** (see [Transactions](info:transactions)).
- **Retry carefully**: only for temporary failures, with a delay, and only for operations that are safe to repeat. Spring Framework 7 includes `@Retryable` for this.
- **Log** the target and status of failed calls, never the credentials.

## Summary

- In Boot 4, add `spring-boot-starter-restclient` to get an auto-configured `RestClient.Builder`.
- Build one `RestClient` per API with its base URL; use `get()/post()…retrieve().body(...)`.
- 4xx/5xx throw by default; customize with `onStatus`.
- HTTP interface clients turn an annotated interface into a client.
- Set timeouts, keep calls out of transactions, and retry only safe operations.
