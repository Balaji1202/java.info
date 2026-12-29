# JPA and Hibernate

Writing SQL for every insert, update and lookup, and copying columns into objects by hand, gets repetitive. An **ORM** (object-relational mapper) does that translation for you: you work with Java objects, and it generates the SQL.

## Three names

| Name | What it is |
|---|---|
| **JPA / Jakarta Persistence** | a **specification**: standard interfaces and annotations (`@Entity`, `@Id`, `EntityManager`) for ORM in Java. It contains no implementation. |
| **Hibernate** | the most popular **implementation** of JPA. It actually generates and runs the SQL. |
| **Spring Data JPA** | a Spring layer on top of JPA that generates repository code for you. |

The relationship is like an interface and its implementing class. Your code uses JPA's annotations and Spring Data's repositories; Hibernate does the work underneath.

JPA was originally part of Java EE, under the package `javax.persistence`. When Java EE moved to the Eclipse Foundation and became **Jakarta EE**, the package was renamed to `jakarta.persistence`. Spring Boot 3 and 4 use `jakarta.*`. If you see `javax.persistence` in a tutorial, it was written for Spring Boot 2 or earlier.

## Setup

One starter brings in all three:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

Don't add `jakarta.persistence-api` or `hibernate-core` separately: the starter provides them, in versions that match.

## The idea in one example

```java
@Entity
@Table(name = "bookmarks")
public class Bookmark {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String url;
    // constructors, getters...
}

public interface BookmarkRepository extends JpaRepository<Bookmark, Long> { }
```

```java
Bookmark b = repository.save(new Bookmark("Spring docs", "https://spring.io"));
// INSERT INTO bookmarks (title, url) VALUES (?, ?)

Optional<Bookmark> found = repository.findById(b.getId());
// SELECT id, title, url FROM bookmarks WHERE id = ?
```

No SQL written, no columns copied by hand.

## The persistence context

Hibernate keeps track of the entities it has loaded within a transaction, in what JPA calls the **persistence context**. This has consequences you need to know:

- **Dirty checking**: if you change a loaded entity inside a transaction, Hibernate notices and issues an `UPDATE` at commit, even if you never call `save`.
- **One object per row**: loading the same row twice in a transaction gives you the same Java object.
- **Lazy loading**: related entities can be loaded only when first accessed, which works only while the persistence context is open.

```java
@Transactional
public void rename(long id, String title) {
    Bookmark b = repository.findById(id).orElseThrow();
    b.setTitle(title);
    // no save() needed: UPDATE happens at commit
}
```

## When to use JPA

JPA is the default for Spring Boot applications with typical **CRUD** data: users, orders, products and their relationships. It saves a great deal of code.

Consider plain SQL (`JdbcClient`, or libraries like jOOQ or MyBatis) when:

- queries are complex reports and aggregations,
- you're doing bulk operations on many rows,
- you want full control over every SQL statement.

Many applications use both: JPA for everyday entities, SQL for the few complex queries.

## Summary

- JPA (Jakarta Persistence) is the standard ORM specification; Hibernate implements it; Spring Data JPA adds generated repositories.
- Add `spring-boot-starter-data-jpa` and a driver; use `jakarta.persistence` imports.
- Hibernate tracks loaded entities: changes in a transaction are saved automatically.
- Use JPA for CRUD-style data; use SQL for complex queries and bulk work.
