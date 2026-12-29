# Controllers and routing

A **controller** receives HTTP requests and returns responses. In Spring MVC, it's a class annotated with `@RestController`, whose methods are mapped to paths and HTTP methods.

## A complete controller

For now the bookmarks are kept in memory, in a map. We'll add a real database in [Working with databases](info:jdbc).

```java
package com.example.bookmarks;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@RestController
@RequestMapping("/api/bookmarks")
public class BookmarkController {

    record Bookmark(long id, String title, String url) { }
    record NewBookmark(String title, String url) { }

    private final Map<Long, Bookmark> store = new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong();

    @GetMapping
    public List<Bookmark> list() {
        return List.copyOf(store.values());
    }

    @GetMapping("/{id}")
    public Bookmark get(@PathVariable long id) {
        Bookmark b = store.get(id);
        if (b == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "No bookmark " + id);
        }
        return b;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Bookmark create(@RequestBody NewBookmark body) {
        long id = ids.incrementAndGet();
        Bookmark b = new Bookmark(id, body.title(), body.url());
        store.put(id, b);
        return b;
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable long id) {
        store.remove(id);
    }
}
```

(`ResponseStatusException` is in `org.springframework.web.server`.)

Note the `ConcurrentHashMap` and `AtomicLong`: the controller is a singleton bean used by many request threads at once, so its shared state must be thread-safe. See [Atomic variables and concurrent collections](info:concurrent-collections).

## Mapping annotations

- `@RestController`: this class handles HTTP requests, and return values are written to the response body as JSON.
- `@RequestMapping("/api/bookmarks")` on the class: a common path prefix.
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`: map a method to an HTTP method and path.

## Reading the request

| Annotation | Reads | Example |
|---|---|---|
| `@PathVariable` | part of the path | `/bookmarks/{id}` → `long id` |
| `@RequestParam` | query parameter | `?tag=java` → `String tag` |
| `@RequestBody` | the JSON body, converted to an object | `NewBookmark body` |
| `@RequestHeader` | a header | `@RequestHeader("X-Request-Id") String rid` |

```java
@GetMapping("/search")
public List<Bookmark> search(@RequestParam String q,
                             @RequestParam(defaultValue = "20") int limit,
                             @RequestParam(required = false) String tag) {
    ...
}
```

If a required parameter is missing, or can't be converted (`?limit=abc`), Spring responds with 400 Bad Request automatically.

## Controlling the response

By default, a method returns 200 OK. Options for more control:

- `@ResponseStatus(HttpStatus.CREATED)` on the method sets a fixed status.
- Throw `ResponseStatusException` to fail with a status and message.
- Return a `ResponseEntity` to set status, headers and body explicitly:

```java
@PostMapping
public ResponseEntity<Bookmark> create(@RequestBody NewBookmark body) {
    Bookmark b = ...;
    return ResponseEntity
            .created(URI.create("/api/bookmarks/" + b.id()))   // 201 + Location header
            .body(b);
}

@GetMapping("/{id}")
public ResponseEntity<Bookmark> get(@PathVariable long id) {
    return Optional.ofNullable(store.get(id))
            .map(ResponseEntity::ok)                    // 200 with body
            .orElse(ResponseEntity.notFound().build()); // 404
}
```

## Keep controllers thin

A controller's job is translating between HTTP and Java: read the request, call a service, return a response. Business rules belong in a **service** class. In the next articles we'll move the logic out and add DTOs, validation and proper error handling.

## Summary

- `@RestController` classes handle requests; return values become JSON.
- `@GetMapping`, `@PostMapping` etc. map methods to HTTP methods and paths.
- `@PathVariable`, `@RequestParam`, `@RequestBody` read the request.
- Set statuses with `@ResponseStatus`, `ResponseStatusException` or `ResponseEntity`.
- Controllers are shared singletons: any state must be thread-safe, and better, kept out of them.
