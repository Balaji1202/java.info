# Datasources and connection pools

Opening a database connection is slow: a network handshake, authentication, session setup. Doing it for every request would waste most of the request's time. A **connection pool** keeps a set of open connections and lends them out.

## How a pool works

```
request A ──borrow──▶ [conn1] ──return──▶ pool
request B ──borrow──▶ [conn2] ──return──▶ pool
request C ──wait...                      (all connections busy)
```

1. At startup, the pool opens a number of connections.
2. When code needs the database, it **borrows** a connection.
3. When it's done, it **returns** it, still open, for the next caller.

The `DataSource` interface represents "somewhere to get connections from". A pool is a `DataSource`.

## HikariCP in Spring Boot

Spring Boot uses **HikariCP**, a fast pool, by default. Configure it with standard properties:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bookmarks
spring.datasource.username=bookmarks
spring.datasource.password=secret

# optional tuning
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.connection-timeout=5000
```

That's all. Boot sees the driver and the URL, creates the pool, and every database tool (JPA, `JdbcClient`, Flyway) uses it. Spring borrows and returns connections automatically, usually once per transaction.

The JDBC URL format is `jdbc:<database>://<host>:<port>/<database-name>`. If Postgres runs in Docker on your machine, the host is `localhost`. If your app itself runs in a Docker Compose service, use the database's **service name** instead: `jdbc:postgresql://db:5432/bookmarks`.

## Pool size

Bigger isn't better. A database can only do so much work at once, and each connection uses memory on the database server. A pool of about 10 connections handles a surprising amount of traffic, because each request usually holds a connection for only a few milliseconds.

When all connections are busy, new requests wait. If they wait longer than `connection-timeout`, they fail with:

```
Connection is not available, request timed out after 5000ms (total=10, active=10, idle=0, waiting=12)
```

That usually means connections are held too long: slow queries, a transaction that also calls a slow external API, or a leak. Check those before increasing the pool size.

## Summary

- Opening connections is expensive, so a pool keeps them open and lends them out.
- Spring Boot configures HikariCP from `spring.datasource.*` properties.
- Keep pools modest (around 10); fix slow queries and long transactions before growing them.
