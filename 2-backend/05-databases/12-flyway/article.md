# Schema migrations with Flyway

Your database schema changes as your application grows: new tables, new columns, new indexes. Those changes must be applied the same way on every developer's machine, in testing and in production, in order, exactly once. **Flyway** manages this with versioned SQL files called **migrations**.

## Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

The second dependency adds PostgreSQL support (Flyway splits database support into modules). In Spring Boot 3 projects you'll see `flyway-core` instead of the starter.

## Writing migrations

Put SQL files in `src/main/resources/db/migration`, named `V<version>__<description>.sql` (two underscores):

```
src/main/resources/db/migration/
├── V1__create_bookmarks.sql
├── V2__add_users.sql
└── V3__add_bookmark_index.sql
```

```sql
-- V1__create_bookmarks.sql
CREATE TABLE bookmarks (
    id         BIGSERIAL PRIMARY KEY,
    title      VARCHAR(200)  NOT NULL,
    url        VARCHAR(2000) NOT NULL,
    created_at TIMESTAMPTZ   NOT NULL DEFAULT now()
);
```

```sql
-- V3__add_bookmark_index.sql
CREATE INDEX idx_bookmarks_created_at ON bookmarks (created_at DESC);
```

## What happens at startup

When the application starts, Spring Boot runs Flyway **before** Hibernate initializes:

1. Flyway creates a table `flyway_schema_history` if it doesn't exist.
2. It compares the migration files with the history table.
3. It runs every migration that hasn't been applied yet, in version order, and records each one.

So a fresh database gets all migrations; an existing one gets only the new ones. If a migration fails, startup stops, so the app never runs against a half-migrated schema.

If you also run Flyway separately (from the command line or a CI step), the app simply finds nothing new to do.

## Rules for migrations

- **Never edit a migration that has been applied** anywhere shared. Flyway stores a checksum of each file and refuses to start if one has changed (`Validate failed: Migration checksum mismatch`). To change something, write a new migration.
- **One change per migration**, with a descriptive name.
- **Migrations are code**: they're reviewed in pull requests and committed with the code that needs them.

## Flyway and entities together

The workflow for a schema change:

1. Write a new migration, for example `V4__add_bookmark_notes.sql`:

```sql
ALTER TABLE bookmarks ADD COLUMN notes TEXT;
```

2. Add the matching field to the entity:

```java
private String notes;
```

3. Start the app. Flyway applies V4, then Hibernate (with `ddl-auto=validate`) checks that the entity and table match.

Nothing flows automatically from one to the other: Flyway is the source of truth for the schema, and the entity is the Java description of it.

## Changes on live systems

On a running production system, some changes need care. Renaming a column breaks the old version of the app that's still running during a deploy. The safe pattern is **expand and contract**: add the new column, deploy code that writes both, migrate the data, deploy code that uses only the new one, then drop the old column in a later migration.

## Summary

- Flyway applies versioned SQL migrations from `db/migration`, named `V<n>__description.sql`.
- Spring Boot runs pending migrations at startup, before Hibernate.
- Never edit applied migrations; add new ones.
- Change the schema with a migration, then update the entity; `ddl-auto=validate` checks they match.
