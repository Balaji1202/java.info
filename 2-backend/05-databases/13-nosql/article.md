# NoSQL: MongoDB and Redis

Relational databases are the right default for most applications. But some data fits other shapes better: documents with varying structure, fast key-value lookups, caches and counters. **NoSQL** databases cover those cases. Spring Data supports them with the same repository style you know from JPA.

## When to consider NoSQL

| Database | Data model | Good for |
|---|---|---|
| PostgreSQL, MySQL | tables, relations, SQL, strong transactions | most business data: users, orders, payments |
| **MongoDB** | JSON-like documents | data with flexible or nested structure, read as a whole |
| **Redis** | in-memory keys and values (strings, hashes, lists, sets, sorted sets) | caching, sessions, rate limits, counters, leaderboards, queues |
| Elasticsearch / OpenSearch | search indexes | full-text search, log analytics |
| Cassandra, DynamoDB | wide-column / key-value at huge scale | very high write volumes with simple access patterns |

A common setup uses PostgreSQL as the main store and Redis for caching. Choose NoSQL for a concrete reason, not because it sounds more scalable: PostgreSQL handles far more load than most applications ever need, and even stores JSON well (`jsonb` columns).

## MongoDB with Spring Data

Add `spring-boot-starter-data-mongodb` and point it at a server:

```properties
spring.mongodb.uri=mongodb://localhost:27017/bookmarks
```

A **document** class instead of an entity:

```java
@Document(collection = "reading_lists")
public record ReadingList(
        @Id String id,
        String owner,
        String name,
        List<Item> items,              // nested documents: stored inside, no join table
        Instant createdAt) {

    public record Item(String title, String url, boolean read) { }
}
```

The repository looks familiar:

```java
public interface ReadingListRepository extends MongoRepository<ReadingList, String> {
    List<ReadingList> findByOwnerOrderByCreatedAtDesc(String owner);
    List<ReadingList> findByItemsUrl(String url);   // query inside the nested list
}
```

What's different from JPA:

- **No schema to migrate** in the database; the document's shape is defined by your classes. That's convenient, but you still need a plan when the shape changes, because old documents keep their old shape.
- **Store together what you read together.** A reading list and its items are one document, read in one operation. Relationships between documents are references you follow yourself; there are no joins in the JPA sense.
- **No lazy loading, no persistence context.** Documents are plain objects; records work fine.
- **Transactions** across multiple documents exist but are less central; design documents so that one operation updates one document.

## Redis with Spring Data

Add `spring-boot-starter-data-redis`:

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

Most Redis use goes through `StringRedisTemplate` (or `RedisTemplate`) rather than repositories:

```java
@Service
public class RateLimiter {
    private final StringRedisTemplate redis;

    public RateLimiter(StringRedisTemplate redis) {
        this.redis = redis;
    }

    /** Allow at most 100 requests per user per minute. */
    public boolean allow(String userId) {
        String key = "rate:" + userId + ":" + (System.currentTimeMillis() / 60_000);
        Long count = redis.opsForValue().increment(key);
        if (count != null && count == 1) {
            redis.expire(key, Duration.ofMinutes(2));
        }
        return count != null && count <= 100;
    }
}
```

`increment` is atomic in Redis, so this works correctly across many app instances. Other common uses:

- **Caching** query results; see [Caching](info:caching).
- **Sessions** shared between instances, with Spring Session.
- **Leaderboards** with sorted sets (`opsForZSet()`).
- **Short-lived data** with automatic expiry, like password-reset codes.

Redis keeps data in memory. It can persist to disk, but treat it as a fast companion to your main database, not as the only copy of important data.

## Summary

- Default to a relational database; choose NoSQL for a specific data shape or access pattern.
- MongoDB stores documents; design them around what you read together. Spring Data gives you `MongoRepository`.
- Redis is an in-memory key-value store, great for caches, counters, rate limits and sessions; use `StringRedisTemplate`.
- Spring Data keeps the programming model familiar across stores.
