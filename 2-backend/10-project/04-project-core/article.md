# The bookmarks feature

Now the heart of the application: saving, listing, searching, updating and deleting bookmarks, each user seeing only their own. Everything goes in the `bookmark/` package.

## Entities

Tags are simple, with a unique name:

```java
package com.example.bookmarks.bookmark;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "tags")
public class Tag {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String name;

    protected Tag() { }

    public Tag(String name) {
        this.name = name;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
}
```

```java
package com.example.bookmarks.bookmark;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface TagRepository extends JpaRepository<Tag, Long> {
    Optional<Tag> findByName(String name);
}
```

The bookmark maps every column of the table from [the setup step](info:project-setup), including the owner ([many-to-one](info:relationships)), the tags ([many-to-many](info:relationships)) and a `@Version` for [optimistic locking](info:optimistic-locking):

```java
package com.example.bookmarks.bookmark;

import com.example.bookmarks.user.User;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.JoinTable;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import jakarta.persistence.Version;
import java.time.Instant;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "bookmarks")
public class Bookmark {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id")
    private User owner;

    @Column(nullable = false, length = 200)
    private String title;

    @Column(nullable = false, length = 2000)
    private String url;

    @Column(columnDefinition = "text")
    private String notes;

    @ManyToMany
    @JoinTable(name = "bookmark_tags",
            joinColumns = @JoinColumn(name = "bookmark_id"),
            inverseJoinColumns = @JoinColumn(name = "tag_id"))
    private Set<Tag> tags = new HashSet<>();

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @Version
    private long version;

    protected Bookmark() { }

    public Bookmark(User owner, String title, String url, String notes, Set<Tag> tags) {
        this.owner = owner;
        this.title = title;
        this.url = url;
        this.notes = notes;
        this.tags.addAll(tags);
        this.createdAt = Instant.now();
        this.updatedAt = this.createdAt;
    }

    public void update(String title, String notes, Set<Tag> tags) {
        this.title = title;
        this.notes = notes;
        this.tags.clear();
        this.tags.addAll(tags);
        this.updatedAt = Instant.now();
    }

    public Long getId() { return id; }
    public User getOwner() { return owner; }
    public String getTitle() { return title; }
    public String getUrl() { return url; }
    public String getNotes() { return notes; }
    public Set<Tag> getTags() { return tags; }
    public Instant getCreatedAt() { return createdAt; }
    public Instant getUpdatedAt() { return updatedAt; }
    public long getVersion() { return version; }
}
```

Some choices to notice:

- There are no setters. Changes go through `update(...)`, which also maintains `updatedAt`.
- `notes` uses `columnDefinition = "text"` so that Hibernate's schema validation matches the `TEXT` column.
- Both relationships are lazy. When we list 20 bookmarks and read their tags, the `default_batch_fetch_size=50` setting from `application.properties` loads all their tags in one extra query instead of 20 ([the N+1 problem](info:lazy-loading)).

## Repository and search

```java
package com.example.bookmarks.bookmark;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface BookmarkRepository extends JpaRepository<Bookmark, Long>, JpaSpecificationExecutor<Bookmark> {

    Optional<Bookmark> findByIdAndOwnerId(long id, long ownerId);

    boolean existsByOwnerIdAndUrl(long ownerId, String url);
}
```

- `findByIdAndOwnerId` makes ownership part of every lookup: another user's bookmark simply isn't found.
- `existsByOwnerIdAndUrl` checks for duplicates before inserting.
- `JpaSpecificationExecutor` adds `findAll(Specification, Pageable)` for searches whose filters are optional.

A **Specification** is one condition of a query. We define small ones and combine those the request needs ([Pagination, filtering and sorting](info:pagination)):

```java
package com.example.bookmarks.bookmark;

import java.util.Locale;
import org.springframework.data.jpa.domain.Specification;

/** Building blocks for bookmark searches, combined at run time. */
final class BookmarkSpecs {

    private BookmarkSpecs() { }

    static Specification<Bookmark> ownedBy(long userId) {
        return (root, query, cb) -> cb.equal(root.get("owner").get("id"), userId);
    }

    static Specification<Bookmark> taggedWith(String tagName) {
        return (root, query, cb) -> cb.equal(root.join("tags").get("name"), tagName);
    }

    static Specification<Bookmark> titleContains(String text) {
        String pattern = "%" + text.toLowerCase(Locale.ROOT) + "%";
        return (root, query, cb) -> cb.like(cb.lower(root.get("title")), pattern);
    }
}
```

The values are bound as query parameters by JPA, never concatenated into SQL.

## DTOs

```java
package com.example.bookmarks.bookmark;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;
import java.util.Set;

public record CreateBookmarkRequest(
        @NotBlank @Size(max = 200) String title,
        @NotBlank @Size(max = 2000) @Pattern(regexp = "https?://.+", message = "must be an http(s) URL") String url,
        @Size(max = 5000) String notes,
        @Size(max = 10) Set<@NotBlank @Size(max = 50) String> tags) {
}
```

```java
package com.example.bookmarks.bookmark;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import java.util.Set;

public record UpdateBookmarkRequest(
        @NotBlank @Size(max = 200) String title,
        @Size(max = 5000) String notes,
        @Size(max = 10) Set<@NotBlank @Size(max = 50) String> tags,
        long version) {
}
```

The update request carries the `version` the client last saw, so a stale edit is detected instead of silently overwriting someone else's change.

```java
package com.example.bookmarks.bookmark;

import java.time.Instant;
import java.util.List;

public record BookmarkResponse(
        Long id, String title, String url, String notes, List<String> tags,
        Instant createdAt, Instant updatedAt, long version) {

    public static BookmarkResponse from(Bookmark b) {
        List<String> tagNames = b.getTags().stream().map(Tag::getName).sorted().toList();
        return new BookmarkResponse(b.getId(), b.getTitle(), b.getUrl(), b.getNotes(), tagNames,
                b.getCreatedAt(), b.getUpdatedAt(), b.getVersion());
    }
}
```

## A page of results

A small, stable page shape for every list endpoint, in `common/` (Spring's own `Page` type makes a poor API contract):

```java
package com.example.bookmarks.common;

import java.util.List;
import java.util.function.Function;
import org.springframework.data.domain.Page;

public record PagedResponse<T>(List<T> items, int page, int size, long totalItems, int totalPages) {

    public static <E, T> PagedResponse<T> from(Page<E> page, Function<E, T> mapper) {
        return new PagedResponse<>(
                page.getContent().stream().map(mapper).toList(),
                page.getNumber(),
                page.getSize(),
                page.getTotalElements(),
                page.getTotalPages());
    }
}
```

## The service

All business rules live here, and every method is a [transaction](info:transactions):

```java
package com.example.bookmarks.bookmark;

import com.example.bookmarks.common.ConflictException;
import com.example.bookmarks.common.NotFoundException;
import com.example.bookmarks.common.PagedResponse;
import com.example.bookmarks.user.UserRepository;
import java.util.HashSet;
import java.util.Locale;
import java.util.Set;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BookmarkService {

    private final BookmarkRepository bookmarks;
    private final TagRepository tags;
    private final UserRepository users;

    public BookmarkService(BookmarkRepository bookmarks, TagRepository tags, UserRepository users) {
        this.bookmarks = bookmarks;
        this.tags = tags;
        this.users = users;
    }

    @Transactional
    public BookmarkResponse create(long userId, CreateBookmarkRequest request) {
        String url = request.url().strip();
        if (bookmarks.existsByOwnerIdAndUrl(userId, url)) {
            throw new ConflictException("You already saved " + url);
        }
        Bookmark bookmark = new Bookmark(
                users.getReferenceById(userId),
                request.title().strip(),
                url,
                request.notes(),
                resolveTags(request.tags()));
        return BookmarkResponse.from(bookmarks.save(bookmark));
    }

    @Transactional(readOnly = true)
    public BookmarkResponse get(long userId, long id) {
        return BookmarkResponse.from(find(userId, id));
    }

    @Transactional(readOnly = true)
    public PagedResponse<BookmarkResponse> search(long userId, String tag, String text, Pageable pageable) {
        Specification<Bookmark> spec = BookmarkSpecs.ownedBy(userId);
        if (tag != null && !tag.isBlank()) {
            spec = spec.and(BookmarkSpecs.taggedWith(normalizeTag(tag)));
        }
        if (text != null && !text.isBlank()) {
            spec = spec.and(BookmarkSpecs.titleContains(text.strip()));
        }
        return PagedResponse.from(bookmarks.findAll(spec, pageable), BookmarkResponse::from);
    }

    @Transactional
    public BookmarkResponse update(long userId, long id, UpdateBookmarkRequest request) {
        Bookmark bookmark = find(userId, id);
        if (bookmark.getVersion() != request.version()) {
            throw new ConflictException("This bookmark was changed by someone else. Reload it and try again.");
        }
        bookmark.update(request.title().strip(), request.notes(), resolveTags(request.tags()));
        return BookmarkResponse.from(bookmarks.saveAndFlush(bookmark));   // flush so the new version is returned
    }

    @Transactional
    public void delete(long userId, long id) {
        bookmarks.delete(find(userId, id));
    }

    private Bookmark find(long userId, long id) {
        // Someone else's bookmark is "not found" too: don't reveal that it exists.
        return bookmarks.findByIdAndOwnerId(id, userId)
                .orElseThrow(() -> new NotFoundException("Bookmark " + id + " not found"));
    }

    private Set<Tag> resolveTags(Set<String> names) {
        Set<Tag> result = new HashSet<>();
        if (names == null) {
            return result;
        }
        for (String raw : names) {
            String name = normalizeTag(raw);
            result.add(tags.findByName(name).orElseGet(() -> tags.save(new Tag(name))));
        }
        return result;
    }

    private static String normalizeTag(String tag) {
        return tag.strip().toLowerCase(Locale.ROOT);
    }
}
```

Walk through the rules:

- **Ownership**: every read and write goes through `find(userId, id)`.
- **No duplicates**: checked before saving, and guaranteed by the unique constraint for the rare concurrent case.
- **Tags** are normalized (trimmed, lower case), and existing tags are reused.
- **Stale updates** are rejected with 409. `saveAndFlush` writes the change immediately so the response contains the new version number.
- Entities are converted to DTOs **inside** the transaction, so lazy relationships load safely.
- `users.getReferenceById(userId)` gives Hibernate a reference to the owner without querying the users table.

## The controller

```java
package com.example.bookmarks.bookmark;

import com.example.bookmarks.common.PagedResponse;
import com.example.bookmarks.security.AuthUser;
import jakarta.validation.Valid;
import java.net.URI;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/bookmarks")
public class BookmarkController {

    private final BookmarkService service;

    public BookmarkController(BookmarkService service) {
        this.service = service;
    }

    @GetMapping
    public PagedResponse<BookmarkResponse> list(
            @AuthenticationPrincipal AuthUser user,
            @RequestParam(required = false) String tag,
            @RequestParam(required = false) String q,
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
        return service.search(user.id(), tag, q, pageable);
    }

    @PostMapping
    public ResponseEntity<BookmarkResponse> create(@AuthenticationPrincipal AuthUser user,
                                                   @Valid @RequestBody CreateBookmarkRequest request) {
        BookmarkResponse created = service.create(user.id(), request);
        return ResponseEntity.created(URI.create("/api/bookmarks/" + created.id())).body(created);
    }

    @GetMapping("/{id}")
    public BookmarkResponse get(@AuthenticationPrincipal AuthUser user, @PathVariable long id) {
        return service.get(user.id(), id);
    }

    @PutMapping("/{id}")
    public BookmarkResponse update(@AuthenticationPrincipal AuthUser user, @PathVariable long id,
                                   @Valid @RequestBody UpdateBookmarkRequest request) {
        return service.update(user.id(), id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@AuthenticationPrincipal AuthUser user, @PathVariable long id) {
        service.delete(user.id(), id);
    }
}
```

Thin, as a controller should be ([Controllers and routing](info:controllers)): it reads the request, passes the current user's id to the service, and shapes the HTTP response.

## Try it

```bash
AUTH=asha@example.com:correct-horse

curl -u $AUTH -X POST localhost:8080/api/bookmarks -H 'Content-Type: application/json' \
  -d '{"title":"Spring Boot reference","url":"https://docs.spring.io/spring-boot/","tags":["Java","Spring"]}'
# 201 {"id":1,"title":"Spring Boot reference",...,"tags":["java","spring"],"version":0}

curl -u $AUTH -X POST localhost:8080/api/bookmarks -H 'Content-Type: application/json' \
  -d '{"title":"Java API","url":"https://docs.oracle.com/en/java/javase/25/docs/api/","tags":["java"]}'

curl -u $AUTH "localhost:8080/api/bookmarks?tag=java&q=boot"
# {"items":[{"id":1,"title":"Spring Boot reference",...}],"page":0,"size":20,"totalItems":1,"totalPages":1}

curl -u $AUTH -X PUT localhost:8080/api/bookmarks/1 -H 'Content-Type: application/json' \
  -d '{"title":"Spring Boot docs","tags":["spring"],"version":0}'
# 200 {..."version":1}

# the same request again uses an old version
curl -i -u $AUTH -X PUT localhost:8080/api/bookmarks/1 -H 'Content-Type: application/json' \
  -d '{"title":"Something else","version":0}'
# HTTP/1.1 409

curl -i -u $AUTH -X DELETE localhost:8080/api/bookmarks/2
# HTTP/1.1 204
```

Watch the SQL log while you do this; it's a good way to see what JPA does for each request.

Commit:

```bash
git add . && git commit -m "Bookmarks with tags, search, paging and optimistic locking"
```

## Summary

- `Bookmark` maps owner, tags and a version; changes go through intention-revealing methods.
- Ownership is enforced in every lookup with `findByIdAndOwnerId`.
- Specifications combine optional search filters; results come back as a stable page DTO.
- The service holds the rules: duplicates, tag normalization, stale updates.
