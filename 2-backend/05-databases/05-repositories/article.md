# Repositories and query methods

A **repository** is the part of your application that talks to the database. With Spring Data JPA, you usually write a repository as an **interface only**, and Spring generates the implementation.

## Declaring a repository

```java
public interface BookmarkRepository extends JpaRepository<Bookmark, Long> {
}
```

The two type arguments say: this repository manages `Bookmark` entities, whose `@Id` is a `Long`. At startup, Spring creates a class implementing this interface and registers it as a bean, so you can inject it anywhere:

```java
@Service
public class BookmarkService {
    private final BookmarkRepository repository;

    public BookmarkService(BookmarkRepository repository) {
        this.repository = repository;
    }
}
```

## Methods you get for free

```java
repository.save(bookmark);         // INSERT, or UPDATE if it already exists
repository.saveAll(list);
repository.findById(42L);          // Optional<Bookmark>
repository.existsById(42L);
repository.findAll();
repository.findAll(Sort.by("createdAt").descending());
repository.findAll(PageRequest.of(0, 20));   // a Page of 20 results
repository.count();
repository.deleteById(42L);
repository.delete(bookmark);
```

## Query methods: SQL from method names

Declare a method whose name follows a naming convention, and Spring writes the query:

```java
public interface BookmarkRepository extends JpaRepository<Bookmark, Long> {

    List<Bookmark> findByArchivedFalse();
    // WHERE archived = false

    Optional<Bookmark> findByUrl(String url);
    // WHERE url = ?

    boolean existsByUrl(String url);

    List<Bookmark> findByTitleContainingIgnoreCase(String text);
    // WHERE UPPER(title) LIKE UPPER('%' || ? || '%')

    List<Bookmark> findByCreatedAtAfterOrderByCreatedAtDesc(Instant since);
    // WHERE created_at > ? ORDER BY created_at DESC

    long countByArchivedTrue();

    List<Bookmark> findTop5ByOrderByCreatedAtDesc();
}
```

### How it works

At startup, Spring Data parses each method name:

1. A **prefix**: `find…By`, `exists…By`, `count…By`, `delete…By`. Between `find` and `By` you may put `First`, `Top5` or `Distinct`.
2. **Properties** of the entity: `Url`, `Title`, `CreatedAt`. They must match field names, or the app fails to start with `No property 'tittle' found for type 'Bookmark'`. A typo is caught at startup, not in production.
3. **Keywords** that become operators:

| Keyword | Meaning |
|---|---|
| `And`, `Or` | combine conditions |
| `Is`, `Equals` (optional) | `=` |
| `Not` | `<>` |
| `LessThan`, `GreaterThan`, `Between` | `<`, `>`, `BETWEEN` |
| `Before`, `After` | `<`, `>` for dates |
| `IsNull`, `IsNotNull` | `IS NULL`, `IS NOT NULL` |
| `True`, `False` | `= true`, `= false` |
| `Like`, `StartingWith`, `EndingWith`, `Containing` | `LIKE` patterns |
| `In`, `NotIn` | `IN (...)` |
| `IgnoreCase` | case-insensitive comparison |
| `OrderBy…Asc/Desc` | `ORDER BY` |

Nested properties work too: `findByOwnerEmail(String email)` follows `bookmark.owner.email`.

The idea behind this is **convention over configuration**: for the many simple lookups in an application, the method name is a precise enough description of the query.

### Don't overdo it

```java
findByOwnerIdAndArchivedFalseAndTitleContainingIgnoreCaseAndCreatedAtAfterOrderByCreatedAtDesc(...)
```

When a name gets this long, write the query yourself with `@Query`. See the [next article](info:custom-queries).

## Paging and sorting

Add a `Pageable` parameter to any query method:

```java
Page<Bookmark> findByArchivedFalse(Pageable pageable);
```

```java
Page<Bookmark> page = repository.findByArchivedFalse(
        PageRequest.of(0, 20, Sort.by("createdAt").descending()));

page.getContent();        // the 20 bookmarks
page.getTotalElements();  // total matching rows
page.getTotalPages();
```

Controllers can accept a `Pageable` parameter directly, filled from `?page=0&size=20&sort=createdAt,desc`.

## Summary

- `interface X extends JpaRepository<Entity, IdType>` gets CRUD, sorting and paging for free.
- Spring generates the implementation at startup and makes it a bean.
- Query methods derive SQL from names: `findByUrl`, `existsByUrl`, `countByArchivedTrue`.
- Property names are checked at startup.
- Use `Pageable` for paging; switch to `@Query` when names get long.
