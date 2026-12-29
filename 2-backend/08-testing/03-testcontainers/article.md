# Testcontainers

Tests that use an in-memory database (like H2) instead of your real one can pass while production fails, because databases differ in SQL dialect, types and behavior. **Testcontainers** starts real databases, message brokers and other services in Docker containers, just for your tests.

## Setup

You need Docker running locally (Docker Desktop, OrbStack, Rancher Desktop or Podman). Then add:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-postgresql</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

Spring Boot manages the versions. (Older Testcontainers versions named these modules `postgresql` and `junit-jupiter`.)

## A shared test configuration

Define the container once, as a bean:

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:18");
    }
}
```

`@ServiceConnection` tells Spring Boot to point the datasource at this container automatically: no URLs or passwords to configure. Boot starts the container before the application context and stops it at the end.

## Using it

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)   // don't swap in an in-memory DB
@Import(TestcontainersConfig.class)
class BookmarkRepositoryTest {
    ...
}

@SpringBootTest
@AutoConfigureMockMvc
@Import(TestcontainersConfig.class)
class BookmarkApiIntegrationTest {

    @Autowired
    MockMvc mvc;

    @Test
    void createThenFetch() throws Exception {
        String location = mvc.perform(post("/api/bookmarks")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title": "Spring", "url": "https://spring.io"}
                                """))
                .andExpect(status().isCreated())
                .andReturn().getResponse().getHeader("Location");

        mvc.perform(get(location))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.url").value("https://spring.io"));
    }
}
```

Flyway runs your real migrations against the container, so the tests also verify your schema.

## Running the app locally with containers

The same configuration can start your application for local development, with a database in a container and no manual setup. Create a test-side main class:

```java
public class TestBookmarksApplication {
    public static void main(String[] args) {
        SpringApplication.from(BookmarksApplication::main)
                .with(TestcontainersConfig.class)
                .run(args);
    }
}
```

Run it from the IDE, and the app starts with a fresh PostgreSQL. (Spring Boot can alternatively start services from a `compose.yaml` file; see [Docker Compose for local development](info:compose).)

## Speed

Starting a container takes a few seconds. Spring caches application contexts between test classes that share the same configuration, so the container is usually started once per test run. Keep test configurations consistent to benefit.

## Summary

- Testcontainers runs real services, like PostgreSQL, in Docker for tests.
- Declare the container as a `@Bean` with `@ServiceConnection`; Boot wires the connection.
- Use it with `@DataJpaTest` (with `replace = NONE`) and `@SpringBootTest`.
- The same configuration can run the app locally via `SpringApplication.from(...)`.
