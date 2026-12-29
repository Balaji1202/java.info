# Lazy loading and the N+1 problem

JPA makes database access look like simple method calls on objects. That convenience hides how many queries actually run, and the two most common JPA problems come from exactly that.

## Lazy loading

With `fetch = FetchType.LAZY`, a related entity or collection isn't loaded until you touch it:

```java
Bookmark b = repository.findById(42L).orElseThrow();   // SELECT ... FROM bookmarks WHERE id = 42
String email = b.getOwner().getEmail();                // now: SELECT ... FROM users WHERE id = ?
```

Until then, `getOwner()` returns a **proxy**, a placeholder that loads the real data on first use. This avoids loading data you never use.

## LazyInitializationException

A proxy can only load data while its persistence context, the transaction, is still open. Touch it afterwards and you get the most famous JPA error:

```
org.hibernate.LazyInitializationException: could not initialize proxy [com.example.User#7] - no Session
```

Typically this happens when an entity leaves the service and something later reads a lazy field: the controller, or Jackson serializing an entity to JSON.

The fix is to **convert entities to DTOs inside the transactional service method**, loading what's needed while the transaction is open:

```java
@Transactional(readOnly = true)
public BookmarkResponse get(long id) {
    Bookmark b = repository.findById(id).orElseThrow(...);
    return new BookmarkResponse(b.getId(), b.getTitle(), b.getOwner().getEmail());  // loaded here, safely
}
```

```warn header="Open Session in View"
Spring Boot enables `spring.jpa.open-in-view` by default, which keeps the persistence context open until the response is written, so lazy loading "just works" in controllers. It also hides inefficient queries and holds connections longer. Boot logs a warning about it at startup. Many teams set `spring.jpa.open-in-view=false` and load data deliberately in services.
```

## The N+1 problem

Listing 50 bookmarks with their owners' emails:

```java
List<Bookmark> bookmarks = repository.findAll();               // 1 query
for (Bookmark b : bookmarks) {
    System.out.println(b.getOwner().getEmail());               // 1 query per bookmark!
}
```

That's **1 + N** queries: one for the list, and one for each owner. With 50 bookmarks it's 51 queries; with 5,000 it's 5,001. Each is fast, but together they make pages slow and load the database. It's the most common JPA performance problem.

### Seeing it

Turn on SQL logging while developing:

```properties
logging.level.org.hibernate.SQL=DEBUG
```

If one request prints a long run of near-identical `SELECT`s, you've found an N+1.

### Fixing it: fetch what you need in one query

**Fetch join** in JPQL:

```java
@Query("SELECT b FROM Bookmark b JOIN FETCH b.owner WHERE b.archived = false")
List<Bookmark> findActiveWithOwner();
```

**Entity graph**, which does the same declaratively:

```java
@EntityGraph(attributePaths = "owner")
List<Bookmark> findByArchivedFalse();
```

**DTO projection**, which selects just the columns you need with a join:

```java
@Query("""
        SELECT new com.example.bookmarks.BookmarkWithOwner(b.id, b.title, o.email)
        FROM Bookmark b JOIN b.owner o
        """)
List<BookmarkWithOwner> findAllWithOwnerEmail();
```

**Batch fetching** as a safety net, so lazy loads of many items are grouped into fewer queries:

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=50
```

## Summary

- Lazy relationships load on first access, only while the transaction is open.
- `LazyInitializationException` means you touched lazy data too late: build DTOs inside the service.
- N+1: one query for a list plus one per item. Spot it with SQL logging.
- Fix with `JOIN FETCH`, `@EntityGraph`, DTO projections or batch fetching.
