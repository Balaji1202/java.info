# Slice tests: @WebMvcTest and @DataJpaTest

Starting the entire application for every test is slow and drags in things you don't need. **Slice tests** start only one layer of the application.

## @WebMvcTest: the web layer

`@WebMvcTest` starts just enough to test controllers: Spring MVC, Jackson, validation, your `@RestControllerAdvice`, and security filters. Services and repositories are **not** created; you supply mocks.

```java
@WebMvcTest(BookmarkController.class)
class BookmarkControllerTest {

    @Autowired
    MockMvc mvc;

    @MockitoBean
    BookmarkService service;

    @Test
    void returnsBookmark() throws Exception {
        when(service.get(42L)).thenReturn(
                new BookmarkResponse(42L, "Spring docs", "https://spring.io", Instant.parse("2026-01-01T00:00:00Z")));

        mvc.perform(get("/api/bookmarks/42"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Spring docs"));
    }

    @Test
    void returns404WhenMissing() throws Exception {
        when(service.get(7L)).thenThrow(new BookmarkNotFoundException(7L));

        mvc.perform(get("/api/bookmarks/7"))
                .andExpect(status().isNotFound());
    }

    @Test
    void rejectsBlankTitle() throws Exception {
        mvc.perform(post("/api/bookmarks")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title": "", "url": "https://spring.io"}
                                """))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors.title").exists());
    }
}
```

- **MockMvc** sends fake HTTP requests to your controllers without starting a real server. `get`, `post`, `status` and `jsonPath` come from static imports of `MockMvcRequestBuilders` and `MockMvcResultMatchers`.
- `jsonPath("$.title")` reads a field from the JSON response.
- These tests check what only the web layer can get wrong: URLs, status codes, JSON shape, validation, error mapping.

Spring also offers `MockMvcTester`, an AssertJ-style variant of MockMvc, if you prefer `assertThat(...)` throughout.

## @DataJpaTest: the persistence layer

`@DataJpaTest` starts JPA, your entities and repositories, and Flyway, and nothing else. Each test runs in a transaction that's **rolled back** afterwards, so tests don't affect each other.

```java
@DataJpaTest
class BookmarkRepositoryTest {

    @Autowired
    BookmarkRepository repository;

    @Test
    void findsByTitleIgnoringCase() {
        repository.save(new Bookmark("Spring Docs", "https://spring.io"));
        repository.save(new Bookmark("Java API", "https://docs.oracle.com"));

        List<Bookmark> found = repository.findByTitleContainingIgnoreCase("spring");

        assertThat(found).extracting(Bookmark::getTitle).containsExactly("Spring Docs");
    }
}
```

These tests check your queries, mappings and constraints. Test the queries you wrote (derived methods with conditions, `@Query` methods), not the built-in `save` and `findById`.

By default `@DataJpaTest` tries to use an in-memory database. Different databases behave differently, so it's best to test against the same database you use in production, which is what [Testcontainers](info:testcontainers) makes easy.

## Finding the annotations

In Spring Boot 4, the slice annotations live in technology-specific modules: `@WebMvcTest` comes with `spring-boot-starter-webmvc-test`, `@DataJpaTest` with `spring-boot-starter-data-jpa-test`. Let your IDE add the imports.

## Summary

- `@WebMvcTest` tests controllers with MockMvc; mock the services with `@MockitoBean`.
- Check status codes, JSON with `jsonPath`, validation and error handling.
- `@DataJpaTest` tests repositories and mappings, rolling back after each test.
- Test the queries you wrote, against a realistic database.
