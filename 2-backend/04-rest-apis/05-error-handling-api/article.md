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
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(BookmarkNotFoundException.class)
    public ProblemDetail notFound(BookmarkNotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(DuplicateBookmarkException.class)
    public ProblemDetail conflict(DuplicateBookmarkException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException e, HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        ProblemDetail problem = e.getBody();   // already 400 with "Invalid request content."
        Map<String, String> errors = new LinkedHashMap<>();
        e.getBindingResult().getFieldErrors()
                .forEach(err -> errors.putIfAbsent(err.getField(), err.getDefaultMessage()));
        problem.setProperty("errors", errors);
        return handleExceptionInternal(e, problem, headers, status, request);
    }
}
```

`@RestControllerAdvice` applies to all controllers. Each `@ExceptionHandler` method handles one exception type and decides the response.

Extending Spring's `ResponseEntityExceptionHandler` adds ready-made handlers for Spring's own exceptions: malformed JSON, missing parameters, unsupported methods, failed validation and more. Each gets the right 4xx status. To customize one of them, override its method instead of writing a new `@ExceptionHandler` for the same type (that would fail at startup as ambiguous). Here we override `handleMethodArgumentNotValid` to list each invalid field.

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

Using a standard format means every error from your API looks the same, which makes life easier for the people writing clients. Because our handler extends `ResponseEntityExceptionHandler`, Spring's own errors use this format too. (Without a handler of your own, setting `spring.mvc.problemdetails.enabled=true` gives the same result for Spring's errors.)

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

```warn header="A catch-all handler catches everything"
`@ExceptionHandler(Exception.class)` matches every exception that no more specific handler in the same class covers. That's why extending `ResponseEntityExceptionHandler` matters: without it, a malformed JSON body or a missing parameter would end up here and become a 500 instead of a 400.
```

## Mapping a whole family

If your exceptions share a parent, one handler can cover many:

```java
@ExceptionHandler(NotFoundException.class)   // also handles every subclass of NotFoundException
public ProblemDetail notFound(NotFoundException e) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
}
```

You may also see the status put on the exception class itself, with `@ResponseStatus(HttpStatus.NOT_FOUND)`. That works only when no `@ExceptionHandler` catches the exception first, so it doesn't mix well with a catch-all handler like the one above.

## Summary

- Services throw meaningful exceptions; they don't know about HTTP.
- A `@RestControllerAdvice` class maps exceptions to status codes in one place; extend `ResponseEntityExceptionHandler` so Spring's own errors keep their 4xx statuses.
- Return `ProblemDetail` for a standard error format (RFC 9457).
- Log unexpected errors fully, but send clients only a generic message.
