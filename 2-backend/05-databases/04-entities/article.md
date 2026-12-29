# Entities and mapping

An **entity** is a Java class that maps to a database table: each instance represents one row. This article shows how to write entities that match your schema.

## The table

Assume Flyway has created this table (see [Schema migrations with Flyway](info:flyway)):

```sql
CREATE TABLE bookmarks (
    id         BIGSERIAL PRIMARY KEY,
    title      VARCHAR(200)  NOT NULL,
    url        VARCHAR(2000) NOT NULL,
    archived   BOOLEAN       NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ   NOT NULL
);
```

## The entity

```java
package com.example.bookmarks;

import jakarta.persistence.*;
import java.time.Instant;

@Entity
@Table(name = "bookmarks")
public class Bookmark {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String title;

    @Column(nullable = false, length = 2000)
    private String url;

    private boolean archived;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    protected Bookmark() { }   // required by JPA

    public Bookmark(String title, String url) {
        this.title = title;
        this.url = url;
        this.createdAt = Instant.now();
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getUrl() { return url; }
    public boolean isArchived() { return archived; }
    public Instant getCreatedAt() { return createdAt; }

    public void rename(String title) { this.title = title; }
    public void archive() { this.archived = true; }
}
```

## The rules

- `@Entity` marks the class. `@Table(name = ...)` names the table.
- Every entity needs an `@Id`.
- JPA needs a **no-argument constructor** to create objects from rows. It may be `protected`, so your own code must use the real constructor.
- Entities must be regular classes, not records or final classes, because Hibernate creates subclasses (proxies) for lazy loading.

## Mapping names

By default, Spring Boot maps camelCase fields to snake_case columns: `createdAt` → `created_at`. So the `@Column(name = "created_at")` above is optional, but being explicit doesn't hurt.

```warn header="Reserved table names"
Without `@Table`, the table name comes from the class name. A class named `User` would map to `user`, which is a reserved word in PostgreSQL and many other databases. Always set `@Table(name = "users")` for such names.
```

## Generating IDs

| Strategy | How | Fits |
|---|---|---|
| `IDENTITY` | the database generates the ID on insert | `BIGSERIAL` / `GENERATED ... AS IDENTITY` columns |
| `SEQUENCE` | Hibernate fetches IDs from a database sequence, possibly in batches | PostgreSQL, Oracle; best for bulk inserts |
| `UUID` | a random UUID (`@GeneratedValue(strategy = GenerationType.UUID)` with a `UUID id`) | IDs that are hard to guess, or generated in many places |

Choose the one matching how your migration defines the column.

## Common types

| Java | Column |
|---|---|
| `String` | `VARCHAR`, `TEXT` |
| `int`, `long`, `Integer`, `Long` | `INTEGER`, `BIGINT` |
| `boolean` | `BOOLEAN` |
| `BigDecimal` | `NUMERIC(…)`: use for money |
| `Instant`, `LocalDate`, `LocalDateTime` | `TIMESTAMPTZ`, `DATE`, `TIMESTAMP` |
| `UUID` | `UUID` |
| an enum | `VARCHAR` with `@Enumerated(EnumType.STRING)` |

```java
@Enumerated(EnumType.STRING)   // stores "ACTIVE", not 0
private Status status;
```

Always use `EnumType.STRING`; the default stores the enum's position, which breaks if the order changes.

## Who owns the schema?

Hibernate can create tables from your entities (`spring.jpa.hibernate.ddl-auto=create` or `update`). That's handy for quick experiments, but dangerous for real data: `update` can't do renames or data migrations, and its changes aren't reviewed or versioned.

In real projects, **Flyway owns the schema, and the entity describes it**. Tell Hibernate only to check that they agree:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

With `validate`, startup fails with a clear message if a table or column is missing or has the wrong type, and Hibernate never changes the database.

## Entity design tips

- Prefer **methods that express intent** (`archive()`, `rename()`) over a setter for every field.
- Don't expose entities from your API; use [DTOs](info:dtos).
- For `equals`/`hashCode` on entities, the safest simple choice is to not override them at all, or to compare by `id` only when it's non-null. Don't use all fields.

## Summary

- `@Entity` classes map to tables; each needs an `@Id` and a no-argument constructor.
- Use `@Table` and `@Column` to match names; avoid reserved table names like `user`.
- Choose an ID strategy that matches the column definition.
- Store enums as strings.
- Let Flyway own the schema and set `ddl-auto=validate`.
