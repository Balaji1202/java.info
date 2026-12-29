# Optimistic locking and concurrent updates

Two users open the same bookmark, edit it, and save. Without precautions, the second save silently overwrites the first one's changes. This is the **lost update** problem, and every application that lets several people (or several requests) change the same data must handle it.

## The lost update

```
Time  Asha                               Ravi
 1    loads bookmark (title "Spring")
 2                                       loads bookmark (title "Spring")
 3    changes title to "Spring docs"
 4    saves ✔
 5                                       changes notes, saves ✔
                                         → overwrites the whole row,
                                           title is back to "Spring"
```

Transactions alone don't prevent this, because the two edits happen in separate transactions, possibly minutes apart.

## Optimistic locking with @Version

The common solution is **optimistic locking**: assume conflicts are rare, but detect them when they happen. Add a version column:

```sql
ALTER TABLE bookmarks ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

```java
@Entity
@Table(name = "bookmarks")
public class Bookmark {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private long version;

    // other fields...
}
```

Now every update Hibernate issues includes the version it read, and increments it:

```sql
UPDATE bookmarks SET title = ?, version = 6 WHERE id = ? AND version = 5
```

If someone else updated the row in the meantime, the version is no longer 5, the `UPDATE` changes zero rows, and Hibernate throws an `OptimisticLockException` (wrapped by Spring as `ObjectOptimisticLockingFailureException`). The second writer's change is rejected instead of silently winning.

## Across HTTP requests

Within one request, `@Version` protects you automatically. But in the scenario above, Asha and Ravi loaded the bookmark in **earlier** requests. To detect that, the client must send back the version it saw:

```java
public record BookmarkResponse(Long id, String title, String url, long version) { }
public record UpdateBookmarkRequest(@NotBlank String title, long version) { }
```

```java
@Transactional
public BookmarkResponse update(long id, UpdateBookmarkRequest req) {
    Bookmark b = repository.findById(id).orElseThrow(() -> new BookmarkNotFoundException(id));
    if (b.getVersion() != req.version()) {
        throw new ConflictException("Bookmark was changed by someone else. Reload and try again.");
    }
    b.rename(req.title());
    return BookmarkResponse.from(b);
}
```

Map both this exception and `ObjectOptimisticLockingFailureException` to **409 Conflict** in your [exception handler](info:error-handling-api). The client can then reload, show the user what changed, and let them retry.

HTTP has a standard for this too: the server sends the version as an `ETag` header, and the client sends it back in `If-Match`. A mismatch returns **412 Precondition Failed**.

## Pessimistic locking

Sometimes conflicts are frequent, or retrying is expensive, such as decrementing stock for a popular product during a sale. Then **lock the row** while you work on it:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Product p WHERE p.id = :id")
Optional<Product> findByIdForUpdate(@Param("id") long id);
```

This issues `SELECT ... FOR UPDATE`: other transactions trying to lock the same row wait until yours commits. Keep such transactions very short, and always lock rows in a consistent order to avoid deadlocks.

## Atomic updates

For simple counters, the cleanest fix is to let the database do the arithmetic in one statement, so there's nothing to conflict:

```java
@Modifying
@Query("UPDATE Product p SET p.stock = p.stock - :qty WHERE p.id = :id AND p.stock >= :qty")
int reserve(@Param("id") long id, @Param("qty") int qty);
```

If it returns 0, there wasn't enough stock. No read-modify-write, no race.

## Which to use?

| Situation | Approach |
|---|---|
| users editing records (forms, documents) | optimistic locking with `@Version`, version sent by the client |
| counters, stock, balances | atomic `UPDATE ... SET x = x - ?` |
| high contention, short critical work | pessimistic `FOR UPDATE` |
| uniqueness (one account per email) | a `UNIQUE` constraint, never a check-then-insert |

## Summary

- Concurrent edits can silently overwrite each other: the lost update problem.
- `@Version` makes Hibernate detect conflicting updates and throw instead of overwriting.
- Send the version to clients and back, and answer conflicts with 409.
- Use atomic updates for counters, pessimistic locks for hot rows, and unique constraints for uniqueness.
