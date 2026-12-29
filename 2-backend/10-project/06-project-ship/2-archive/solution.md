1. A new migration, `V2__bookmark_archiving.sql` (never edit `V1`, see [Schema migrations with Flyway](info:flyway)):

```sql
ALTER TABLE bookmarks ADD COLUMN archived BOOLEAN NOT NULL DEFAULT FALSE;
```

2. The entity gets a field and two intention-revealing methods:

```java
private boolean archived;

public void archive() { this.archived = true; this.updatedAt = Instant.now(); }
public void unarchive() { this.archived = false; this.updatedAt = Instant.now(); }
public boolean isArchived() { return archived; }
```

3. A specification, used in `search` with a new `boolean archived` parameter:

```java
static Specification<Bookmark> archived(boolean archived) {
    return (root, query, cb) -> cb.equal(root.get("archived"), archived);
}

// in BookmarkService.search(...)
Specification<Bookmark> spec = BookmarkSpecs.ownedBy(userId).and(BookmarkSpecs.archived(archived));
```

4. Service methods that find the bookmark through `find(userId, id)` (so ownership is enforced) and call `archive()` or `unarchive()`, and controller endpoints:

```java
@PostMapping("/{id}/archive")
public BookmarkResponse archive(@AuthenticationPrincipal AuthUser user, @PathVariable long id) {
    return service.archive(user.id(), id);
}
```

with `@RequestParam(defaultValue = "false") boolean archived` added to `list`. Add `archived` to `BookmarkResponse` too.
