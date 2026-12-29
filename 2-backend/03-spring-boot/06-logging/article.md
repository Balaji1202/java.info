# Logging

`System.out.println` is fine for learning, but real applications use a **logging** library. Logs record what the application is doing, so you can understand problems in production, where there's no debugger.

## Logging in Spring Boot

Spring Boot sets up logging out of the box (with Logback underneath). In your classes, use the **SLF4J** API:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class BookmarkService {
    private static final Logger log = LoggerFactory.getLogger(BookmarkService.class);

    public Bookmark create(String url) {
        log.info("Creating bookmark for {}", url);
        try {
            ...
        } catch (PreviewException e) {
            log.warn("Could not fetch preview for {}", url, e);
        }
    }
}
```

The output includes a timestamp, level, thread, and the class name:

```
2026-03-15T10:12:01.123+05:30  INFO 4242 --- [bookmarks] [nio-8080-exec-1] c.e.bookmarks.BookmarkService : Creating bookmark for https://spring.io
```

## Levels

| Level | Use for |
|---|---|
| `ERROR` | something failed and needs attention |
| `WARN` | something unexpected, but the app coped |
| `INFO` | important normal events: startup, a payment completed |
| `DEBUG` | detailed information for troubleshooting |
| `TRACE` | very fine-grained detail |

By default, Spring Boot shows `INFO` and above. Change levels per package in `application.properties`:

```properties
logging.level.com.example.bookmarks=DEBUG
logging.level.org.hibernate.SQL=DEBUG
```

The second line logs every SQL statement Hibernate runs, which is very useful while learning JPA.

## Placeholders, not concatenation

```java
log.debug("Loaded " + items.size() + " items for " + user);   // builds the string even if DEBUG is off
log.debug("Loaded {} items for {}", items.size(), user);      // only builds it if needed
```

Use `{}` placeholders. To log an exception with its stack trace, pass it as the **last** argument, without a placeholder: `log.error("Payment failed for order {}", orderId, e);`.

## What to log, and what not to

- Log events that help you reconstruct what happened: requests that fail, external calls, important state changes.
- Include identifiers: order IDs, user IDs (not names), request IDs.
- **Never log secrets or personal data**: passwords, tokens, card numbers, full addresses.
- Don't log the same exception at every layer. Log it once, where it's handled.

## Writing to files and JSON

Logs go to the console by default. That's the right choice in containers, where the platform collects console output. To also write a file:

```properties
logging.file.name=logs/bookmarks.log
```

For log collection systems, Spring Boot can output structured JSON logs:

```properties
logging.structured.format.console=ecs
```

## Summary

- Use SLF4J's `Logger` (`LoggerFactory.getLogger(MyClass.class)`), not `System.out`.
- Levels: ERROR, WARN, INFO, DEBUG, TRACE; set them per package with `logging.level.*`.
- Use `{}` placeholders and pass exceptions as the last argument.
- Never log secrets or personal data.
