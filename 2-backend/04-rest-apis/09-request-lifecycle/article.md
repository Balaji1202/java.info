# The life of a request

You've now seen every layer of a Spring Boot REST API. This article follows one request from start to finish, so you can see how the pieces fit, and where to look when something goes wrong.

## Two kinds of things

It helps to separate:

- **Layers that do work**: filters, controllers, services, repositories. They're beans that call each other.
- **Data that gets carried**: request DTOs, entities, response DTOs. They're plain objects passed between the layers.

```
Client
  ↓ HTTP request
Controller   ──calls──▶  Service  ──calls──▶  Repository  ──▶ Hibernate ──▶ DB

Client
  ↑ JSON
Controller  ◀── DTO ──  Service  ◀── Entity ──  Repository  ◀── row ──  DB
```

## At startup (once)

Before any request arrives:

1. **Build time**: Maven compiled the code and assembled the classpath from `pom.xml`.
2. **Boot**: Spring reads configuration, scans your classes, runs auto-configuration (creating the connection pool, Hibernate, Jackson…), creates your beans and injects them into each other.
3. **Flyway** runs pending database migrations; **Hibernate** checks entities against the tables (with `spring.jpa.hibernate.ddl-auto=validate`).
4. **Tomcat** starts listening on port 8080.

## A GET request: `GET /api/bookmarks/42`

1. **Tomcat** accepts the connection and hands the request to a thread.
2. **Filters** run: security checks the token, CORS headers are added, logging records the request.
3. **DispatcherServlet**, Spring MVC's front controller, finds the method mapped to `GET /api/bookmarks/{id}`.
4. Arguments are resolved: `{id}` becomes `long id = 42`.
5. The **controller** calls `bookmarkService.get(42)`.
6. The **service** starts a transaction and calls `repository.findById(42)`.
7. The **repository** (Spring Data's generated implementation) asks **Hibernate**, which generates SQL and runs it through **JDBC**, using a connection borrowed from the **HikariCP** pool.
8. **PostgreSQL** returns a row. Hibernate turns it into a `Bookmark` **entity**.
9. Back in the service, the entity is converted to a `BookmarkResponse` **DTO**. The transaction commits and the connection returns to the pool.
10. The controller returns the DTO. **Jackson** writes it as JSON.
11. The response, `200 OK` with the JSON body, goes back through the filters to the client.

## A POST request: `POST /api/bookmarks`

1–3. Same as above, mapping to the `create` method.
4. **Jackson** reads the JSON body into a `CreateBookmarkRequest`.
5. **Validation** checks `@NotBlank`, `@Size`… If anything fails, the method never runs: the exception handler returns 400.
6. The service checks business rules (is this URL already saved? → `DuplicateBookmarkException` → 409), creates a `Bookmark` entity and calls `repository.save(...)`.
7. Hibernate runs `INSERT ... RETURNING id`. At commit, any other changes to loaded entities are flushed too.
8. The service returns a `BookmarkResponse`; the controller returns **201 Created**.

## When something fails

Knowing the steps tells you where to look:

| Symptom | Likely layer |
|---|---|
| 401/403 before your code runs | security filter |
| 404 "No static resource" or 405 | routing: path or HTTP method doesn't match |
| 400 with field errors | validation of the request DTO |
| 400 "JSON parse error" | Jackson: body doesn't match the DTO |
| your own 404/409 | service: business rules |
| 500 with `LazyInitializationException` | an entity was touched outside its transaction |
| 500 with `DataIntegrityViolationException` | the database rejected the data (constraint) |
| slow responses | too many queries (N+1), missing index, or pool exhausted |

## Summary

- Startup: build → configure → scan → auto-configure → create beans → migrate → listen.
- Request: Tomcat → filters → DispatcherServlet → controller → service → repository → Hibernate → JDBC → database, and back.
- Calls go down through the layers; data comes back up as row → entity → DTO → JSON.
