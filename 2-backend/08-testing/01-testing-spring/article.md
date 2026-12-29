# Testing Spring Boot applications

In [Automated testing with JUnit](info:testing-junit) you tested plain methods. A Spring Boot application has more to test: services with dependencies, controllers that speak HTTP, repositories that talk to a database. This article gives the overall strategy; the next two cover the specific tools.

## Test dependencies

Spring Boot 4 has a test starter per technology, each bringing JUnit, AssertJ, Mockito and the right Spring test support:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa-test</artifactId>
    <scope>test</scope>
</dependency>
```

(In Spring Boot 3, one `spring-boot-starter-test` covered everything.)

## Three kinds of tests

| Kind | Tests | Speed | Spring involved? |
|---|---|---|---|
| **Unit** | one class, with its dependencies replaced by fakes | milliseconds | no |
| **Slice** | one layer: just the web layer, or just JPA | about a second | partly |
| **Integration** | the whole application, often with a real database | seconds | fully |

A healthy project has many unit tests, a fair number of slice tests, and a few integration tests covering the main paths.

## Unit testing a service with Mockito

Because services use constructor injection, you can create them directly in a test, passing **mocks** for their dependencies. A mock is a fake object whose behavior you script:

```java
import static org.assertj.core.api.Assertions.*;
import static org.mockito.Mockito.*;

class BookmarkServiceTest {

    BookmarkRepository repository = mock(BookmarkRepository.class);
    BookmarkService service = new BookmarkService(repository);

    @Test
    void rejectsDuplicateUrl() {
        when(repository.existsByUrl("https://spring.io")).thenReturn(true);

        assertThatThrownBy(() -> service.create(new CreateBookmarkRequest("Spring", "https://spring.io")))
                .isInstanceOf(DuplicateBookmarkException.class);

        verify(repository, never()).save(any());
    }

    @Test
    void savesNewBookmark() {
        when(repository.existsByUrl(anyString())).thenReturn(false);
        when(repository.save(any(Bookmark.class))).thenAnswer(inv -> inv.getArgument(0));

        BookmarkResponse response = service.create(new CreateBookmarkRequest("Spring", "https://spring.io"));

        assertThat(response.title()).isEqualTo("Spring");
    }
}
```

- `mock(X.class)` creates a fake `X`.
- `when(...).thenReturn(...)` scripts a response.
- `verify(...)` checks that a call did (or didn't) happen.
- **AssertJ**'s `assertThat(...)` gives readable, chainable assertions with good failure messages.

No Spring, no database: these tests run in milliseconds. Put most of your business-rule tests here.

## Full integration tests

`@SpringBootTest` starts the entire application context:

```java
@SpringBootTest
class BookmarksApplicationTests {
    @Test
    void contextLoads() {
    }
}
```

This generated test fails if the application can't start, which catches wiring and configuration mistakes. For HTTP-level integration tests, combine `@SpringBootTest` with `@AutoConfigureMockMvc` (Boot 4 no longer adds it automatically), and with a real database through Testcontainers (see [Testcontainers](info:testcontainers)).

## Replacing beans in Spring tests

In a Spring test, `@MockitoBean` replaces a bean in the context with a Mockito mock:

```java
@MockitoBean
PaymentClient paymentClient;
```

(Older code uses `@MockBean`, which was removed in Spring Boot 4.)

## Summary

- Use the per-technology test starters, such as `spring-boot-starter-webmvc-test`.
- Unit-test services with Mockito mocks, without Spring: fast and focused.
- Use slice tests for one layer and `@SpringBootTest` for the whole app.
- `@MockitoBean` swaps a bean for a mock inside a Spring test.
