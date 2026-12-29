# Caching

Some data is expensive to compute or fetch but rarely changes: a product catalog, exchange rates, a user's permissions, a slow partner API's response. A **cache** keeps recent results so repeated requests skip the expensive work.

## Spring's cache abstraction

Add `spring-boot-starter-cache`, then enable caching once:

```java
@SpringBootApplication
@EnableCaching
public class BookmarksApplication { ... }
```

Then annotate methods:

```java
@Service
public class PreviewService {

    @Cacheable("previews")
    public PagePreview fetch(String url) {
        // slow: calls an external service
        return previewClient.fetch(url);
    }
}
```

The first call to `fetch("https://spring.io")` runs the method and stores the result under the key `"https://spring.io"` in the `previews` cache. Later calls with the same argument return the stored result without running the method.

By default the key is built from all method arguments. You can choose it with an expression: `@Cacheable(value = "users", key = "#email.toLowerCase()")`.

## Keeping the cache fresh

The hard part of caching is knowing when cached data is out of date.

```java
@CacheEvict(value = "bookmarks", key = "#id")
public void update(long id, UpdateBookmarkRequest req) { ... }

@CachePut(value = "bookmarks", key = "#result.id()")
public BookmarkResponse rename(long id, String title) { ... }

@CacheEvict(value = "bookmarks", allEntries = true)
public void importAll(...) { ... }
```

- `@CacheEvict` removes entries after a change.
- `@CachePut` always runs the method and stores the new result.
- A **time-to-live** (TTL) expires entries automatically, which bounds how stale data can get even if you miss an eviction.

These are proxy-based annotations, so they don't work on self-calls or private methods. See [Proxies and AOP](info:proxies-aop).

## Choosing a cache provider

The annotations work with different storage:

**In-memory, per instance: Caffeine.** Add `com.github.ben-manes.caffeine:caffeine` and configure:

```properties
spring.cache.cache-names=previews,bookmarks
spring.cache.caffeine.spec=maximumSize=10000,expireAfterWrite=10m
```

Extremely fast, but each app instance has its own copy, so after an update, other instances may serve stale data until their entries expire.

**Shared: Redis.** Add `spring-boot-starter-data-redis` (see [NoSQL: MongoDB and Redis](info:nosql)):

```properties
spring.cache.type=redis
spring.cache.redis.time-to-live=10m
```

All instances share one cache, and evictions apply everywhere. Each lookup is a network call, but still much faster than the work it saves.

Without any provider, Spring uses a simple `ConcurrentHashMap` with no size limit or expiry. That's fine for experiments, but in production an unbounded cache is a memory leak.

## What to cache, and what not to

Good candidates:

- data read far more often than it changes,
- results of slow external calls,
- expensive computations with a small set of inputs.

Be careful with:

- **data that must be exactly current**, such as account balances or stock counts,
- **per-user data** in a shared cache, where a wrong key could show one user's data to another,
- **caching too early**: first make sure the slow part isn't a missing index or an N+1 query. See [Indexes and query performance](info:indexes).

HTTP itself also caches: `Cache-Control` and `ETag` headers let browsers and CDNs reuse responses without even calling your server.

## Summary

- `@EnableCaching` plus `@Cacheable` stores method results by argument.
- Keep caches fresh with `@CacheEvict`, `@CachePut` and TTLs.
- Use Caffeine for fast per-instance caches, Redis for a cache shared by all instances.
- Always bound caches by size or time, and don't cache data that must be exactly current.
