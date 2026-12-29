A record for the result, and a JPQL query that selects straight into it ([Custom queries with @Query](info:custom-queries)):

```java
public record TagCount(String name, long count) { }
```

```java
public interface BookmarkRepository extends JpaRepository<Bookmark, Long>, JpaSpecificationExecutor<Bookmark> {
    // ...existing methods...

    @Query("""
            SELECT new com.example.bookmarks.bookmark.TagCount(t.name, COUNT(b))
            FROM Bookmark b JOIN b.tags t
            WHERE b.owner.id = :ownerId
            GROUP BY t.name
            ORDER BY COUNT(b) DESC, t.name
            """)
    List<TagCount> countTags(@Param("ownerId") long ownerId);
}
```

```java
// BookmarkService
@Transactional(readOnly = true)
public List<TagCount> tags(long userId) {
    return bookmarks.countTags(userId);
}

// a small controller, or a method in BookmarkController mapped to "/api/tags"
@GetMapping("/api/tags")
public List<TagCount> tags(@AuthenticationPrincipal AuthUser user) {
    return service.tags(user.id());
}
```

One query, grouped in the database, no entities loaded. Add a test in `BookmarksApiIntegrationTest` that saves two bookmarks with overlapping tags and checks the counts.
