# Validation

Never trust input. Clients send missing fields, empty strings, absurd numbers and malformed URLs, sometimes by mistake and sometimes on purpose. **Bean Validation** lets you declare the rules on your DTOs, and Spring checks them before your code runs.

## Setup

Add the validation starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

## Declaring rules

Annotate the DTO's components:

```java
import jakarta.validation.constraints.*;

public record CreateBookmarkRequest(
        @NotBlank @Size(max = 200) String title,
        @NotBlank @Size(max = 2000) @Pattern(regexp = "https?://.+", message = "must be an http(s) URL") String url,
        @Size(max = 10) List<@NotBlank String> tags
) { }
```

Common constraints:

| Annotation | Checks |
|---|---|
| `@NotNull` | not null |
| `@NotBlank` | string not null and not only whitespace |
| `@NotEmpty` | string/collection not null and not empty |
| `@Size(min, max)` | length of a string or size of a collection |
| `@Min`, `@Max`, `@Positive`, `@PositiveOrZero` | number ranges |
| `@Email` | looks like an email address |
| `@Pattern(regexp)` | matches a regular expression |
| `@Past`, `@Future` | dates relative to now |

## Triggering validation

Add `@Valid` to the request body parameter:

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
public BookmarkResponse create(@Valid @RequestBody CreateBookmarkRequest request) {
    return service.create(request);
}
```

If any rule fails, the method is **not called**. Spring responds with 400 Bad Request. In the [next article](info:error-handling-api) you'll make that response list exactly which fields were wrong:

```json
{
  "status": 400,
  "title": "Bad Request",
  "detail": "Invalid request content.",
  "errors": {
    "title": "must not be blank",
    "url": "must be an http(s) URL"
  }
}
```

## Validating parameters

To validate path variables and query parameters, add constraints directly to the parameters:

```java
@RestController
public class BookmarkController {
    @GetMapping
    public List<BookmarkResponse> list(@RequestParam(defaultValue = "20") @Min(1) @Max(100) int size) { ... }
}
```

Since Spring Framework 6.1, Spring MVC checks these constraints by itself and answers 400 Bad Request when one fails (the exception is `HandlerMethodValidationException`). Older code puts `@Validated` on the controller class for this. Don't add it in new code: it switches to a different mechanism that throws `ConstraintViolationException`, which becomes a 500 unless you handle it yourself.

## Validation vs business rules

Annotations are perfect for **shape** checks: required, length, format, range. Rules that need data or context belong in the service:

- "a user can have at most 500 bookmarks"
- "this URL is already bookmarked"
- "only the owner can delete a bookmark"

Those throw your own exceptions (see [Custom exceptions](info:custom-exceptions)), which become 409 Conflict, 403 Forbidden and so on.

## Validate at the edges, protect in the core

Validation on DTOs protects the API boundary. The database should still have its own constraints (`NOT NULL`, length limits, unique indexes) as a final safety net. See [Schema migrations with Flyway](info:flyway).

## Summary

- Add `spring-boot-starter-validation` and annotate DTO fields with constraints like `@NotBlank` and `@Size`.
- Put `@Valid` on `@RequestBody` parameters; invalid requests get 400 before your code runs.
- Put constraints directly on `@PathVariable` and `@RequestParam` parameters to validate them too.
- Keep business rules in services, and back everything with database constraints.
