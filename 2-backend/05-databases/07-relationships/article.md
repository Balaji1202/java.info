# Relationships between entities

Data is connected: a user has many bookmarks, a bookmark has many tags. In the database these links are **foreign keys**. In JPA, they're **relationship annotations** on entity fields.

## Many-to-one

Each bookmark belongs to one user; one user has many bookmarks. The `bookmarks` table has a `user_id` column:

```sql
CREATE TABLE users (
    id    BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);

ALTER TABLE bookmarks ADD COLUMN user_id BIGINT NOT NULL REFERENCES users(id);
```

On the entity:

```java
@Entity
@Table(name = "bookmarks")
public class Bookmark {
    ...
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id")
    private User owner;
}
```

- `@ManyToOne`: many bookmarks to one user. This side holds the foreign key.
- `@JoinColumn` names the foreign-key column.
- `fetch = FetchType.LAZY`: don't load the user until it's accessed. (`@ManyToOne` is eager by default, which tends to cause extra queries; make it lazy.)

## One-to-many

Optionally, the other side can have the collection:

```java
@Entity
@Table(name = "users")
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String email;

    @OneToMany(mappedBy = "owner")
    private List<Bookmark> bookmarks = new ArrayList<>();
}
```

`mappedBy = "owner"` says: this relationship is already defined by the `owner` field in `Bookmark`; don't create another foreign key. The `@ManyToOne` side is the **owning side**: setting `bookmark.owner` is what actually writes `user_id`.

Do you need the collection? Often not. `bookmarkRepository.findByOwnerId(userId)` does the same job, can be paged, and avoids loading thousands of bookmarks by accident. Add `@OneToMany` only when you really navigate from user to bookmarks in your code.

## Many-to-many

A bookmark has many tags; a tag belongs to many bookmarks. The database needs a **join table**:

```sql
CREATE TABLE tags (id BIGSERIAL PRIMARY KEY, name VARCHAR(50) NOT NULL UNIQUE);
CREATE TABLE bookmark_tags (
    bookmark_id BIGINT NOT NULL REFERENCES bookmarks(id) ON DELETE CASCADE,
    tag_id      BIGINT NOT NULL REFERENCES tags(id),
    PRIMARY KEY (bookmark_id, tag_id)
);
```

```java
@ManyToMany
@JoinTable(name = "bookmark_tags",
        joinColumns = @JoinColumn(name = "bookmark_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id"))
private Set<Tag> tags = new HashSet<>();
```

If the link itself needs data (for example, *when* a tag was added), model the join table as its own entity with two `@ManyToOne` fields instead.

## One-to-one

`@OneToOne` maps, for example, a user to a profile row. It's less common; often the fields can just live in the same table.

## Cascades and orphan removal

**Cascading** passes operations from a parent to its children:

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderLine> lines = new ArrayList<>();
```

Saving the order saves its lines; removing a line from the list deletes its row. Use cascades only for true parent–child ownership, where children can't exist without the parent (order lines, invoice items). Never cascade to shared things like users or tags.

## Keep both sides in sync

With a bidirectional relationship, update both sides together, ideally in one method:

```java
public void addLine(OrderLine line) {
    lines.add(line);
    line.setOrder(this);
}
```

## Summary

- `@ManyToOne` + `@JoinColumn` maps a foreign key; make it `LAZY`.
- `@OneToMany(mappedBy = ...)` is the optional inverse side; often a repository query is better.
- `@ManyToMany` + `@JoinTable` maps link tables; use an entity when the link has data.
- Cascade only within true parent–child ownership.
