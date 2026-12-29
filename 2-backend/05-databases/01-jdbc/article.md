# Databases and JDBC

Almost every backend stores data in a database. Most use a **relational database** such as PostgreSQL or MySQL, where data lives in tables of rows and columns, queried with **SQL**. This article shows the lowest level of how Java talks to such a database: **JDBC**.

## A quick SQL refresher

```sql
CREATE TABLE bookmarks (
    id         BIGSERIAL PRIMARY KEY,
    title      VARCHAR(200)  NOT NULL,
    url        VARCHAR(2000) NOT NULL,
    created_at TIMESTAMPTZ   NOT NULL DEFAULT now()
);

INSERT INTO bookmarks (title, url) VALUES ('Spring docs', 'https://spring.io');
SELECT id, title, url FROM bookmarks WHERE title LIKE '%Spring%' ORDER BY created_at DESC;
UPDATE bookmarks SET title = 'Spring reference' WHERE id = 1;
DELETE FROM bookmarks WHERE id = 1;
```

If SQL is new to you, spend an afternoon with a SQL tutorial. Even with the tools in the next articles, you'll read and write SQL regularly.

## Running PostgreSQL locally

The easiest way is Docker (see [Docker Compose for local development](info:compose)):

```bash
docker run --name bookmarks-db -e POSTGRES_USER=bookmarks -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=bookmarks -p 5432:5432 -d postgres:18
```

## JDBC

**JDBC** (Java Database Connectivity) is Java's standard API for talking to relational databases. Each database provides a **driver**, a library that implements JDBC for that database (for PostgreSQL: `org.postgresql:postgresql`).

The layers look like this:

```
Your code → (JPA/Hibernate) → JDBC API → PostgreSQL driver → network → PostgreSQL
```

Everything else in this section, including JPA and Spring Data, is built on JDBC.

## Plain JDBC

```java
String url = "jdbc:postgresql://localhost:5432/bookmarks";

try (Connection conn = DriverManager.getConnection(url, "bookmarks", "secret");
     PreparedStatement stmt = conn.prepareStatement(
             "SELECT id, title, url FROM bookmarks WHERE title LIKE ?")) {

    stmt.setString(1, "%Spring%");

    try (ResultSet rs = stmt.executeQuery()) {
        while (rs.next()) {
            long id = rs.getLong("id");
            String title = rs.getString("title");
            System.out.println(id + ": " + title);
        }
    }
} catch (SQLException e) {
    throw new RuntimeException("Query failed", e);
}
```

- A `Connection` is an open session with the database.
- A `PreparedStatement` is SQL with `?` placeholders, filled in with `setString`, `setLong` and so on.
- A `ResultSet` is a cursor over the returned rows; `next()` moves to the next row.
- Everything must be closed, hence try-with-resources.

## Always use placeholders

Never build SQL by joining strings with user input:

```java
// DANGEROUS
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
```

If someone enters `' OR '1'='1`, the query returns every user. This is **SQL injection**, one of the most common and damaging security holes. With `?` placeholders, the driver sends values separately from the SQL, so they can never be interpreted as SQL. Every tool in the following articles does this for you, as long as you use parameters.

## JdbcClient: JDBC without the boilerplate

Raw JDBC is verbose. Spring's `JdbcClient` keeps the SQL but removes the ceremony:

```java
@Repository
public class BookmarkJdbcRepository {
    private final JdbcClient jdbc;

    public BookmarkJdbcRepository(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    public List<BookmarkRow> search(String term) {
        return jdbc.sql("SELECT id, title, url FROM bookmarks WHERE title ILIKE :term")
                .param("term", "%" + term + "%")
                .query(BookmarkRow.class)    // maps columns to a record's components
                .list();
    }
}

record BookmarkRow(Long id, String title, String url) { }
```

`JdbcClient` comes with `spring-boot-starter-jdbc` (and with the JPA starter). It's a great choice when you want full control of your SQL.

## Summary

- Relational databases store tables of rows, queried with SQL.
- JDBC is Java's standard database API; each database provides a driver.
- Always use parameters (`?` or `:name`), never string concatenation, to prevent SQL injection.
- Spring's `JdbcClient` makes SQL-first data access concise.
