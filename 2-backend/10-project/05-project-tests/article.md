# Testing the application

The application works when we try it by hand. Now we make sure it keeps working, with three kinds of automated tests ([Testing Spring Boot applications](info:testing-spring)):

- **unit tests** for the business rules in `BookmarkService`, with no Spring at all,
- **web-layer tests** for the controller: status codes, JSON, validation, security,
- **an integration test** of the whole application against a real PostgreSQL.

The test dependencies were added in [Setting up the project](info:project-setup).

## Unit tests for the service

`src/test/java/com/example/bookmarks/bookmark/BookmarkServiceTest.java`:

```java
package com.example.bookmarks.bookmark;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import com.example.bookmarks.common.ConflictException;
import com.example.bookmarks.common.NotFoundException;
import com.example.bookmarks.user.User;
import com.example.bookmarks.user.UserRepository;
import java.util.Optional;
import java.util.Set;
import org.junit.jupiter.api.Test;

class BookmarkServiceTest {

    BookmarkRepository bookmarks = mock(BookmarkRepository.class);
    TagRepository tags = mock(TagRepository.class);
    UserRepository users = mock(UserRepository.class);
    BookmarkService service = new BookmarkService(bookmarks, tags, users);

    @Test
    void rejectsDuplicateUrlForSameUser() {
        when(bookmarks.existsByOwnerIdAndUrl(1L, "https://spring.io")).thenReturn(true);

        assertThatThrownBy(() -> service.create(1L,
                new CreateBookmarkRequest("Spring", "https://spring.io", null, null)))
                .isInstanceOf(ConflictException.class);

        verify(bookmarks, never()).save(any());
    }

    @Test
    void normalizesAndReusesTags() {
        Tag java = new Tag("java");
        when(users.getReferenceById(1L)).thenReturn(new User("asha@example.com", "hash", "Asha"));
        when(tags.findByName("java")).thenReturn(Optional.of(java));
        when(tags.findByName("spring")).thenReturn(Optional.empty());
        when(tags.save(any(Tag.class))).thenAnswer(inv -> inv.getArgument(0));
        when(bookmarks.save(any(Bookmark.class))).thenAnswer(inv -> inv.getArgument(0));

        BookmarkResponse response = service.create(1L,
                new CreateBookmarkRequest("Spring docs", " https://spring.io ", null, Set.of(" Java", "SPRING")));

        assertThat(response.url()).isEqualTo("https://spring.io");
        assertThat(response.tags()).containsExactly("java", "spring");
    }

    @Test
    void someoneElsesBookmarkIsNotFound() {
        when(bookmarks.findByIdAndOwnerId(42L, 2L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.get(2L, 42L)).isInstanceOf(NotFoundException.class);
    }
}
```

The service gets Mockito mocks through its constructor. Each test scripts the repositories' answers and checks one rule: duplicates are rejected, tags are normalized and reused, other users' bookmarks are invisible. These run in milliseconds.

## Web-layer tests

`@WebMvcTest` starts only the MVC layer, with our `SecurityConfig` imported so the real security rules apply ([Slice tests](info:slice-tests)):

```java
package com.example.bookmarks.bookmark;

import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.Mockito.when;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.user;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import com.example.bookmarks.common.NotFoundException;
import com.example.bookmarks.security.AuthUser;
import com.example.bookmarks.security.SecurityConfig;
import java.time.Instant;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

@WebMvcTest(BookmarkController.class)
@Import(SecurityConfig.class)
class BookmarkControllerTest {

    static final AuthUser ASHA = new AuthUser(1L, "asha@example.com", "unused");

    @Autowired
    MockMvc mvc;

    @MockitoBean
    BookmarkService service;

    @MockitoBean
    UserDetailsService userDetailsService;   // required by HTTP Basic; the tests authenticate directly

    @Test
    void requiresAuthentication() throws Exception {
        mvc.perform(get("/api/bookmarks/1"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void returnsBookmark() throws Exception {
        when(service.get(1L, 7L)).thenReturn(new BookmarkResponse(7L, "Spring docs", "https://spring.io",
                null, List.of("java"), Instant.parse("2026-01-01T00:00:00Z"), Instant.parse("2026-01-01T00:00:00Z"), 0));

        mvc.perform(get("/api/bookmarks/7").with(user(ASHA)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Spring docs"))
                .andExpect(jsonPath("$.tags[0]").value("java"));
    }

    @Test
    void missingBookmarkIs404() throws Exception {
        when(service.get(anyLong(), anyLong())).thenThrow(new NotFoundException("Bookmark 9 not found"));

        mvc.perform(get("/api/bookmarks/9").with(user(ASHA)))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.detail").value("Bookmark 9 not found"));
    }

    @Test
    void invalidInputIs400WithFieldErrors() throws Exception {
        mvc.perform(post("/api/bookmarks").with(user(ASHA))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title": "", "url": "not-a-url"}
                                """))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors.title").exists())
                .andExpect(jsonPath("$.errors.url").value("must be an http(s) URL"));
    }
}
```

- `user(ASHA)` from Spring Security's test support makes a request run as an authenticated `AuthUser`.
- The service is a `@MockitoBean`, so these tests check only what the web layer is responsible for: authentication is required, JSON has the right shape, errors become the right status codes, validation reports each field.

## An integration test with a real database

First, a test configuration that starts PostgreSQL in Docker ([Testcontainers](info:testcontainers)), in `src/test/java/com/example/bookmarks/`:

```java
package com.example.bookmarks;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.postgresql.PostgreSQLContainer;

@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:18");
    }
}
```

Then a test that drives the API the way a client would, through HTTP Basic, with every layer real: security, validation, service, JPA, Flyway's schema and PostgreSQL:

```java
package com.example.bookmarks;

import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.httpBasic;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

@SpringBootTest
@AutoConfigureMockMvc
@Import(TestcontainersConfig.class)
class BookmarksApiIntegrationTest {

    @Autowired
    MockMvc mvc;

    @Test
    void registerSaveSearchAndIsolateUsers() throws Exception {
        register("asha@example.com");
        register("ravi@example.com");

        mvc.perform(post("/api/bookmarks").with(httpBasic("asha@example.com", "correct-horse"))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title": "Spring Boot docs", "url": "https://spring.io", "tags": ["Java", "spring"]}
                                """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.tags.length()").value(2));

        // the same URL twice is a conflict
        mvc.perform(post("/api/bookmarks").with(httpBasic("asha@example.com", "correct-horse"))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title": "Again", "url": "https://spring.io"}
                                """))
                .andExpect(status().isConflict());

        // search by tag and text
        mvc.perform(get("/api/bookmarks?tag=java&q=boot").with(httpBasic("asha@example.com", "correct-horse")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.totalItems").value(1))
                .andExpect(jsonPath("$.items[0].title").value("Spring Boot docs"));

        // another user sees nothing
        mvc.perform(get("/api/bookmarks").with(httpBasic("ravi@example.com", "correct-horse")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.totalItems").value(0));
    }

    private void register(String email) throws Exception {
        mvc.perform(post("/api/users")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"email": "%s", "password": "correct-horse", "displayName": "Test"}
                                """.formatted(email)))
                .andExpect(status().isCreated());
    }
}
```

This one test proves a lot: migrations run, Hibernate's mapping matches the schema, search works on a real database, duplicates are rejected, and one user can't see another's data.

Docker must be running for it. On a machine without Docker, this test fails while the unit and web-layer tests still pass; CI (which has Docker) runs all of them.

## Run everything

```bash
./mvnw test
```

```
[INFO] Tests run: 3, Failures: 0, Errors: 0 -- in com.example.bookmarks.bookmark.BookmarkServiceTest
[INFO] Tests run: 4, Failures: 0, Errors: 0 -- in com.example.bookmarks.bookmark.BookmarkControllerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0 -- in com.example.bookmarks.BookmarksApiIntegrationTest
[INFO] BUILD SUCCESS
```

If you kept the `BookmarksApplicationTests` class that Spring Initializr generated, add `@Import(TestcontainersConfig.class)` to it too, since it starts the full application and needs a database.

Commit:

```bash
git add . && git commit -m "Unit, web and integration tests"
```

## Summary

- Unit tests cover business rules with mocks, fast and without Spring.
- `@WebMvcTest` with the real security config checks HTTP behavior: auth, JSON, validation, errors.
- One `@SpringBootTest` with Testcontainers checks the whole stack against real PostgreSQL.
