# Request and response DTOs

A **DTO** (Data Transfer Object) is a simple class that defines the shape of data going in or out of your API. It's separate from the classes that represent your data internally, such as database entities.

## Why not return entities directly?

In the [database section](info:entities) you'll create a `Bookmark` **entity** that maps to a table. It's tempting to return it straight from the controller. Problems follow:

- **You leak internal fields.** A `User` entity might have `passwordHash` or internal flags. Every field becomes part of your public API.
- **The API is tied to the database.** Rename a column and you've broken every client.
- **Clients can set fields they shouldn't.** Accepting an entity as `@RequestBody` lets a request set `id`, `owner` or `createdAt`.
- **Serialization surprises.** Entities with relationships can trigger extra database queries, lazy-loading errors or infinite JSON loops.

DTOs give you a deliberate, stable contract.

## Records make great DTOs

```java
public record CreateBookmarkRequest(String title, String url) { }

public record BookmarkResponse(Long id, String title, String url, Instant createdAt) {
    public static BookmarkResponse from(Bookmark bookmark) {
        return new BookmarkResponse(
                bookmark.getId(),
                bookmark.getTitle(),
                bookmark.getUrl(),
                bookmark.getCreatedAt());
    }
}
```

- `CreateBookmarkRequest` contains only what a client may send. No `id`, no `createdAt`: the server decides those.
- `BookmarkResponse` contains only what a client should see.
- The static `from` method converts an entity to a response. Keeping the conversion next to the DTO means there's one place to update when fields change. Note the dependency direction: the DTO knows about the entity, never the other way round.

Jackson turns a record into JSON using its component names:

```json
{"id": 42, "title": "Spring docs", "url": "https://spring.io", "createdAt": "2026-03-15T09:30:00Z"}
```

## Where conversion happens

The usual layering:

```
Client ⇄ Controller ⇄ Service ⇄ Repository ⇄ Database
         (DTOs)       (converts)  (entities)
```

- The **controller** accepts request DTOs and returns response DTOs.
- The **service** converts between DTOs and entities, and holds the business logic.
- The **repository** works only with entities.

```java
@Service
public class BookmarkService {
    private final BookmarkRepository repository;

    public BookmarkService(BookmarkRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public BookmarkResponse create(CreateBookmarkRequest request) {
        Bookmark saved = repository.save(new Bookmark(request.title(), request.url()));
        return BookmarkResponse.from(saved);
    }

    @Transactional(readOnly = true)
    public List<BookmarkResponse> findAll() {
        return repository.findAll().stream()
                .map(BookmarkResponse::from)
                .toList();
    }
}
```

Converting inside the service, while the transaction is still open, avoids lazy-loading problems. See [Lazy loading and the N+1 problem](info:lazy-loading).

## Separate DTOs per operation

Create and update requests often differ: maybe the URL can't be changed after creation. Separate records keep each operation's contract explicit:

```java
public record CreateBookmarkRequest(String title, String url) { }
public record UpdateBookmarkRequest(String title) { }
```

## Mapping libraries

Writing `from` methods by hand is simple and explicit. When you have many DTOs with many fields, a library like **MapStruct** can generate the mapping code. See [MapStruct](info:mapstruct).

## Summary

- DTOs define your API's input and output, separately from entities.
- They prevent leaking fields, decouple API from database, and control what clients can set.
- Use records; add a static `from(entity)` factory for responses.
- Controllers use DTOs; services convert; repositories use entities.
