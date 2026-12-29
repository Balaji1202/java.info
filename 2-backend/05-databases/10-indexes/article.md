# Indexes and query performance

Most slow backends are slow because of their database queries. The single most important tool for fast queries is the **index**. This article explains what indexes are, how to tell whether a query uses one, and a few other habits that keep queries fast.

## What an index is

Without an index, finding rows that match a condition means checking **every row** in the table: a **sequential scan**, O(n). With a million bookmarks, `WHERE url = ?` reads a million rows.

An index is a separate, sorted data structure (usually a **B-tree**) that maps column values to row locations, like the index at the back of a book. The database finds matching values in O(log n) steps and jumps straight to the rows.

```sql
CREATE INDEX idx_bookmarks_url ON bookmarks (url);
```

Add indexes through [Flyway migrations](info:flyway), like any other schema change.

## What to index

- **Foreign keys** used in joins and lookups: `bookmarks.user_id`. PostgreSQL does **not** index foreign keys automatically.
- **Columns in frequent `WHERE` clauses**: `email`, `status`, `url`.
- **Columns you sort by** with `LIMIT`, such as `created_at` for "latest first" and for cursor pagination.
- **Unique constraints** (`UNIQUE`) create an index automatically, and also enforce correctness:

```sql
ALTER TABLE users ADD CONSTRAINT uq_users_email UNIQUE (email);
```

### Composite indexes

An index can cover several columns. Order matters: an index on `(user_id, created_at)` serves

```sql
WHERE user_id = ? ORDER BY created_at DESC
```

perfectly, and also queries on `user_id` alone, but not queries on `created_at` alone. Put the column you filter by equality first.

### What indexes cost

Every index must be updated on each insert, update and delete, and takes disk space. Don't index every column; index for the queries you actually run.

## Seeing what the database does: EXPLAIN

Prefix a query with `EXPLAIN ANALYZE` (PostgreSQL) to see its **execution plan** and real timings:

```sql
EXPLAIN ANALYZE
SELECT * FROM bookmarks WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

Without a suitable index:

```
Limit  (actual time=95.1..95.1 rows=20)
  ->  Sort  (Sort Key: created_at DESC)
        ->  Seq Scan on bookmarks  (rows=1000000)  Filter: (user_id = 42)
Execution Time: 95.3 ms
```

After `CREATE INDEX idx_bookmarks_user_created ON bookmarks (user_id, created_at DESC);`:

```
Limit  (actual time=0.03..0.05 rows=20)
  ->  Index Scan using idx_bookmarks_user_created on bookmarks
Execution Time: 0.07 ms
```

A thousand times faster. Learn to spot `Seq Scan` on large tables in plans of frequent queries.

To find the queries worth looking at, enable SQL logging in development (`logging.level.org.hibernate.SQL=DEBUG`), and in production use the database's statistics (PostgreSQL's `pg_stat_statements` extension shows the most expensive queries).

## Queries that can't use an index

Some conditions prevent index use:

- **Functions on the column**: `WHERE LOWER(email) = ?` can't use an index on `email`. Store emails normalized, or create an index on the expression: `CREATE INDEX ON users (LOWER(email))`.
- **Leading wildcards**: `LIKE '%spring%'` must scan. Use full-text search or a trigram index for "contains" searches.
- **Type mismatches** between the column and the parameter.

## Other habits

- **Select only what you need.** Use [DTO projections](info:custom-queries) for lists instead of loading whole entities and their relationships.
- **Avoid N+1 queries.** One query with a join beats a hundred small ones. See [Lazy loading and the N+1 problem](info:lazy-loading).
- **Paginate.** Never return unbounded results. See [Pagination, filtering and sorting](info:pagination).
- **Batch writes.** Inserting thousands of rows one by one is slow; enable JDBC batching (`spring.jpa.properties.hibernate.jdbc.batch_size=50`) or use `JdbcClient` for bulk work. Hibernate can't batch inserts for entities with `IDENTITY` IDs, because it needs each generated ID right away; `SEQUENCE` IDs batch well.
- **Keep transactions short** so rows and connections aren't held for long. See [Transactions](info:transactions).

## Summary

- Indexes turn full-table scans into fast lookups; add them in migrations.
- Index foreign keys, frequently filtered columns and sort columns; mind column order in composite indexes.
- Use `EXPLAIN ANALYZE` to see whether a query uses an index.
- Functions on columns and leading `%` wildcards prevent index use.
- Select less, avoid N+1, paginate and batch.
