# Error handling in APIs

When something goes wrong, an API should return the right status code and a clear, consistent error body, never a raw stack trace. Spring gives you one central place to do this: a `@RestControllerAdvice` class.

## The default

Without any setup, an exception thrown from a controller or service becomes a 500 Internal Server Error with a generic body. That's wrong for "bookmark not found" (should be 404) or "URL already saved" (should be 409).

## Domain exceptions

Start with meaningful exceptions in your service layer (see [Custom exceptions](info:custom-exceptions)):

```java
public class BookmarkNotFoundException extends RuntimeException {
    public BookmarkNotFoundException(long id) {
        super("Bookmark " + id + " not found");
    }
}

public class DuplicateBookmarkException extends RuntimeException {
    public DuplicateBookmarkException(String url) {
        super("You already saved " + url);
    }
}
```

```java
@Transactional(readOnly = true)
public BookmarkResponse get(long id) {
    return repository.findById(id)
            .map(BookmarkResponse::from)
            .orElseThrow(() -> new BookmarkNotFoundException(id));
}
```

The service doesn't know about HTTP. It just says what went wrong.

## A central handler

```java
import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(BookmarkNotFoundException.class)
    public ProblemDetail notFound(BookmarkNotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(DuplicateBookmarkException.class)
    public ProblemDetail conflict(DuplicateBookmarkException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail invalid(MethodArgumentNotValidException e) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Invalid request content.");
        Map<String, String> errors = new LinkedHashMap<>();
        e.getBindingResult().getFieldErrors()
                .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        problem.setProperty("errors", errors);
        return problem;
    }
}
```

`@RestControllerAdvice` applies to all controllers. Each `@ExceptionHandler` method handles one exception type and decides the response.

## ProblemDetail: a standard error format

`ProblemDetail` follows **RFC 9457** ("Problem Details for HTTP APIs"), a standard JSON format for errors that many clients understand:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Bookmark 42 not found",
  "instance": "/api/bookmarks/42"
}
```

Using a standard format means every error from your API looks the same, which makes life easier for the people writing clients. Set `spring.mvc.problemdetails.enabled=true` and Spring's own errors (bad JSON, missing parameters, unsupported methods) use this format too.

## Unexpected errors

For bugs, you want a generic 500 response for the client, and the full details in your logs:

```java
private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

@ExceptionHandler(Exception.class)
public ProblemDetail unexpected(Exception e) {
    log.error("Unhandled error", e);
    return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong.");
}
```

Never send stack traces, SQL or internal class names to clients. They help attackers and confuse users.

## Mapping a whole family

If your exceptions share a parent, one handler can cover many. Or put the status on the exception class itself:

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class NotFoundException extends RuntimeException { ... }
```

## Summary

- Services throw meaningful exceptions; they don't know about HTTP.
- A `@RestControllerAdvice` class maps exceptions to status codes in one place.
- Return `ProblemDetail` for a standard error format (RFC 9457).
- Log unexpected errors fully, but send clients only a generic message.
