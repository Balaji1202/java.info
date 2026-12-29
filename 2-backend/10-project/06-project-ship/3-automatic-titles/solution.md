Remove `@NotBlank` from `title` in `CreateBookmarkRequest` (keep `@Size`). Then add a small service that fetches titles with a strict timeout ([Calling other APIs from Spring](info:rest-client), [Resilience](info:resilience)). This version uses the JDK's `HttpClient`, so it needs no extra dependency:

```java
@Service
public class PageTitleFetcher {
    private static final Logger log = LoggerFactory.getLogger(PageTitleFetcher.class);
    private static final Pattern TITLE = Pattern.compile("<title[^>]*>(.*?)</title>",
            Pattern.CASE_INSENSITIVE | Pattern.DOTALL);

    private final HttpClient client = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .followRedirects(HttpClient.Redirect.NORMAL)
            .build();

    public String titleOf(String url) {
        try {
            HttpRequest request = HttpRequest.newBuilder(URI.create(url))
                    .timeout(Duration.ofSeconds(2))
                    .GET()
                    .build();
            HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
            if (response.statusCode() == 200) {
                Matcher m = TITLE.matcher(response.body());
                if (m.find() && !m.group(1).isBlank()) {
                    String title = m.group(1).strip().replaceAll("\\s+", " ");
                    return title.length() > 200 ? title.substring(0, 200) : title;
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();   // keep the interrupt for the caller
        } catch (Exception e) {
            log.info("Could not fetch title for {}: {}", url, e.toString());
        }
        return url.length() > 200 ? url.substring(0, 200) : url;   // fallback
    }
}
```

In `BookmarkService.create`, use it when the title is blank:

```java
String title = (request.title() == null || request.title().isBlank())
        ? titleFetcher.titleOf(url)
        : request.title().strip();
```

Two things to notice. The fetch happens **inside** the transaction here, which holds a database connection for up to two seconds; a better version fetches the title before calling the transactional method, or fills it in afterwards with an [event](info:events). And a production version should refuse URLs pointing to internal addresses (like `localhost` or `10.x.x.x`), because letting users make your server fetch arbitrary URLs can expose internal systems (server-side request forgery).
