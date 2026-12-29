# Pagination, filtering and sorting

An endpoint that returns *all* bookmarks works fine with ten rows and falls over with ten million. Every list endpoint needs **pagination**, and usually filtering and sorting too.

## Page-based pagination with Spring Data

Spring Data repositories accept a `Pageable` and return a `Page` (see [Repositories and query methods](info:repositories)). The controller can receive the `Pageable` straight from query parameters:

```java
@GetMapping
public PagedResponse<BookmarkResponse> list(
        @RequestParam(required = false) String tag,
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
    return service.list(tag, pageable);
}
```

A request like

```
GET /api/bookmarks?tag=java&page=2&size=20&sort=title,asc
```

fills `pageable` with page 2 (pages start at 0), 20 items per page, sorted by title.

Protect yourself from clients asking for a million rows at once:

```properties
spring.data.web.pageable.max-page-size=100
```

## Don't return Page directly

Spring's `Page` object serializes into a large, implementation-specific JSON structure, and Spring warns against exposing it. Return your own small, stable shape:

```java
public record PagedResponse<T>(List<T> items, int page, int size, long totalItems, int totalPages) {
    public static <E, T> PagedResponse<T> from(Page<E> page, Function<E, T> mapper) {
        return new PagedResponse<>(
                page.getContent().stream().map(mapper).toList(),
                page.getNumber(), page.getSize(),
                page.getTotalElements(), page.getTotalPages());
    }
}
```

```java
@Transactional(readOnly = true)
public PagedResponse<BookmarkResponse> list(String tag, Pageable pageable) {
    Page<Bookmark> page = (tag == null)
            ? repository.findAll(pageable)
            : repository.findByTagsName(tag, pageable);
    return PagedResponse.from(page, BookmarkResponse::from);
}
```

```json
{
  "items": [ { "id": 41, "title": "..." } ],
  "page": 2,
  "size": 20,
  "totalItems": 1543,
  "totalPages": 78
}
```

Alternatively, `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)` makes Spring serialize pages in a stable format for you.

## Sorting safely

Only allow sorting on fields you've indexed and are happy to expose. Otherwise a client can sort on an unindexed column and make the database scan everything. Check `pageable.getSort()` against an allow-list, or map public sort names to properties yourself.

## Offset vs cursor pagination

Page numbers translate to SQL `OFFSET`:

```sql
SELECT ... ORDER BY created_at DESC LIMIT 20 OFFSET 40000
```

The database still has to walk past the first 40,000 rows, so deep pages get slow. Results can also shift if rows are inserted while a user pages through.

**Cursor** (or keyset) pagination instead says "give me the 20 items after this one":

```sql
SELECT ... WHERE created_at < :lastSeenCreatedAt ORDER BY created_at DESC LIMIT 20
```

With an index on `created_at`, it's fast at any depth, and stable under inserts. The response includes a cursor for the next page:

```json
{ "items": [...], "nextCursor": "2026-03-01T10:15:00Z" }
```

Spring Data supports this with `ScrollPosition` and `Window<T>`:

```java
Window<Bookmark> findFirst20ByOrderByCreatedAtDesc(ScrollPosition position);
```

Use page numbers for admin tables where people jump to page 7; use cursors for feeds, infinite scrolling and APIs that export large data sets.

## Filtering

Simple filters map to query parameters and query methods (`?tag=java`, `?archived=false`). When many optional filters combine, writing a query method for every combination doesn't scale. Options:

- **Specifications** (`JpaSpecificationExecutor`): build a query from optional conditions at run time.
- **Query by Example**: filter by the non-null fields of an example entity.
- A hand-written query with `JdbcClient` for complex search screens.
- A search engine (Elasticsearch, OpenSearch) for full-text search over large data.

## Summary

- Every list endpoint needs pagination; accept a `Pageable` and cap the page size.
- Return your own page DTO rather than Spring's `Page`.
- Allow sorting only on safe, indexed fields.
- Offset pagination is simple; cursor pagination stays fast at any depth and is stable.
- Use Specifications or custom queries when filters combine freely.
