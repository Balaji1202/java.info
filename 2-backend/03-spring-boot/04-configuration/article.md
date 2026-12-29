# Configuration and profiles

Applications need settings that change between environments: database URLs, passwords, timeouts, feature switches. Spring Boot reads them from **outside the code**, so the same JAR runs on your laptop, in testing and in production.

## application.properties

The main configuration file is `src/main/resources/application.properties`:

```properties
spring.application.name=bookmarks
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/bookmarks
spring.datasource.username=bookmarks
spring.datasource.password=secret

bookmarks.max-per-user=500
bookmarks.preview.enabled=true
```

Many teams prefer YAML. `application.yml` with the same settings:

```yaml
spring:
  application:
    name: bookmarks
  datasource:
    url: jdbc:postgresql://localhost:5432/bookmarks
    username: bookmarks
    password: secret

bookmarks:
  max-per-user: 500
  preview:
    enabled: true
```

Use one format per project. Spring Boot has hundreds of built-in properties (the `spring.*` and `server.*` ones); IntelliJ auto-completes them.

## Reading your own settings

The cleanest way is a **configuration properties** record:

```java
@ConfigurationProperties(prefix = "bookmarks")
public record BookmarkProperties(int maxPerUser, Preview preview) {
    public record Preview(boolean enabled) { }
}
```

Enable it once, for example on the application class:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class BookmarksApplication { ... }
```

Then inject it like any bean:

```java
@Service
public class BookmarkService {
    private final BookmarkProperties props;

    public BookmarkService(BookmarkProperties props) {
        this.props = props;
    }

    void checkLimit(long current) {
        if (current >= props.maxPerUser()) { ... }
    }
}
```

Property names like `max-per-user` map to `maxPerUser` automatically ("relaxed binding").

For a single value, `@Value` also works:

```java
public BookmarkService(@Value("${bookmarks.max-per-user}") int maxPerUser) { ... }
```

## Overriding settings

Spring Boot reads configuration from many sources. Later ones in this list override earlier ones:

1. `application.properties` inside the JAR
2. profile-specific files, such as `application-prod.properties`
3. **environment variables**
4. **command-line arguments**

So you can change any setting without rebuilding:

```bash
java -jar app.jar --server.port=9090
SERVER_PORT=9090 java -jar app.jar
```

Environment variable names are the property name in upper case, with `.` replaced by `_` and `-` removed: `spring.datasource.url` → `SPRING_DATASOURCE_URL`, `bookmarks.max-per-user` → `BOOKMARKS_MAXPERUSER`. This is how settings are usually provided in containers and cloud platforms.

## Profiles

A **profile** is a named set of settings for one environment. Put profile-specific settings in `application-<profile>.properties`:

```properties
# application-dev.properties
spring.jpa.show-sql=true
logging.level.com.example=DEBUG
```

```properties
# application-prod.properties
logging.level.root=WARN
```

Activate profiles with a property:

```bash
java -jar app.jar --spring.profiles.active=prod
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

Beans can be limited to a profile too:

```java
@Bean
@Profile("dev")
public DataSeeder sampleData() { ... }
```

## Secrets

Never commit real passwords or API keys to Git. Keep placeholders or local-only values in `application.properties`, and supply real secrets through environment variables or a secrets manager in each environment. See [Configuration and secrets in production](info:prod-config).

## Summary

- Settings live in `application.properties` or `application.yml`.
- Bind your own settings to a `@ConfigurationProperties` record.
- Environment variables and command-line arguments override file settings.
- Profiles (`application-prod.properties`, `spring.profiles.active`) hold per-environment settings.
- Keep secrets out of the repository.
