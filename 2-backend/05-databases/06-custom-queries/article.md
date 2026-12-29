# Custom queries with @Query

Derived query methods cover simple lookups. For anything more involved, write the query yourself with `@Query`, either in JPQL or in native SQL.

## JPQL

**JPQL** (Jakarta Persistence Query Language) looks like SQL but works on **entities and their fields**, not tables and columns:

```java
public interface BookmarkRepository extends JpaRepository<Bookmark, Long> {

    @Query("""
            SELECT b FROM Bookmark b
            WHERE b.owner.id = :ownerId
              AND b.archived = false
              AND LOWER(b.title) LIKE LOWER(CONCAT('%', :text, '%'))
            ORDER BY b.createdAt DESC
            """)
    List<Bookmark> search(@Param("ownerId") Long ownerId, @Param("text") String text);
}
```

- `Bookmark` is the entity class name; `b.createdAt` is the field name. Hibernate translates to SQL with the real table and column names.
- `:ownerId` and `:text` are named parameters, bound with `@Param`. They're sent separately from the query, so there's no risk of SQL injection.
- Text blocks keep longer queries readable.

JPQL queries are checked when the application starts. A misspelled field fails at startup, not when the query first runs.

## Selecting into DTOs

Loading whole entities just to show a few fields is wasteful. You can select directly into a record:

```java
public record BookmarkSummary(Long id, String title) { }

@Query("SELECT new com.example.bookmarks.BookmarkSummary(b.id, b.title) FROM Bookmark b WHERE b.archived = false")
List<BookmarkSummary> findSummaries();
```

Spring Data can also do this with a plain return type, as long as the record's component names match the entity's fields:

```java
List<BookmarkSummary> findSummariesByArchivedFalse();
```

Words between `find` and `By` (here, `Summaries`) are ignored by the parser, so you can use them to describe what the method returns.

## Native SQL

When you need database-specific features (full-text search, window functions, JSON operators), write real SQL:

```java
@Query(value = """
        SELECT * FROM bookmarks
        WHERE to_tsvector('english', title) @@ plainto_tsquery('english', :q)
        LIMIT 20
        """, nativeQuery = true)
List<Bookmark> fullTextSearch(@Param("q") String q);
```

Native queries are tied to one database and aren't checked at startup, so use them only where JPQL can't do the job.

## Updates and deletes

Queries that change data need `@Modifying`, and must run in a transaction:

```java
@Modifying
@Query("UPDATE Bookmark b SET b.archived = true WHERE b.createdAt < :before")
int archiveOlderThan(@Param("before") Instant before);
```

The return value is the number of rows changed. These bulk statements bypass the persistence context: entities already loaded in the same transaction won't reflect the change.

## Summary

- `@Query` with JPQL queries entities by class and field names, checked at startup.
- Use named parameters (`:name` + `@Param`); never concatenate input into queries.
- Select into records to load only the fields you need.
- Use `nativeQuery = true` for database-specific SQL; `@Modifying` for updates and deletes.
