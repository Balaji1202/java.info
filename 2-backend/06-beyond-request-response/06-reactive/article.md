deep: true

---

# Reactive programming and WebFlux

This is a deep dive: it builds on [CompletableFuture](info:completable-future), [virtual threads](info:virtual-threads) and [WebSockets and server-sent events](info:websockets-sse). Everything else in this tutorial uses Spring MVC. You can skip it and continue with [Spring Security basics](info:spring-security).

Spring has two web stacks. Everything in this tutorial so far uses **Spring MVC**, where each request is handled by a thread that may block while waiting for the database or another service. The other is **Spring WebFlux**, built on **reactive programming**: nothing blocks, and a small number of threads handle many requests by reacting to events as data arrives.

You'll meet WebFlux in job listings and existing projects, so it's worth knowing what it is and when it makes sense.

## What reactive code looks like

WebFlux uses the **Reactor** library's two types:

- `Mono<T>`: zero or one value, arriving later.
- `Flux<T>`: zero or more values, arriving over time.

```java
@RestController
@RequestMapping("/api/bookmarks")
public class BookmarkController {
    private final BookmarkRepository repository;   // a reactive repository

    public BookmarkController(BookmarkRepository repository) {
        this.repository = repository;
    }

    @GetMapping("/{id}")
    public Mono<BookmarkResponse> get(@PathVariable long id) {
        return repository.findById(id)
                .map(BookmarkResponse::from)
                .switchIfEmpty(Mono.error(new BookmarkNotFoundException(id)));
    }

    @GetMapping
    public Flux<BookmarkResponse> list() {
        return repository.findAll().map(BookmarkResponse::from);
    }
}
```

The methods return **immediately**, with a description of the work to do. The framework subscribes, and the steps run as results become available. No thread waits.

The catch: **everything must be non-blocking**, all the way down. Reactive database drivers (R2DBC instead of JDBC/JPA), `WebClient` instead of `RestClient`, reactive Redis and Kafka clients. One blocking call inside a reactive pipeline stalls a thread that's supposed to serve many requests.

## Why it existed

Classic threads are expensive, so a blocking server could only handle as many concurrent waiting requests as it had threads (a few hundred). Reactive code solved that by never waiting on a thread.

## Virtual threads changed the picture

Since Java 21, [virtual threads](info:virtual-threads) make blocking cheap: you can have a million of them. Spring MVC with `spring.threads.virtual.enabled=true` handles very high concurrency with ordinary, readable, debuggable code, and works with JPA, JDBC and every blocking library.

So for most new applications:

- **Use Spring MVC with virtual threads.** Simpler code, simpler debugging and stack traces, and the whole ecosystem of blocking libraries.
- **Consider WebFlux when** you're streaming data continuously (large event streams, backpressure between fast producers and slow consumers), building gateways and proxies that mostly shuffle bytes between connections, or joining a team that already uses it.

Reactive types are still useful in MVC applications in places: `WebClient` for composing many parallel calls, or streaming responses.

## Learning curve

Reactive code is a different way of thinking: operators like `flatMap`, `zip` and `onErrorResume`, no `try`/`catch` around blocking calls, and stack traces that don't show where the problem started. If you do work with WebFlux, invest time in Reactor's documentation, and use its debugging tools (`Hooks.onOperatorDebug()`, `checkpoint()`).

## Summary

- WebFlux is Spring's non-blocking web stack, using `Mono` and `Flux` from Reactor.
- Everything in a reactive app must be non-blocking: R2DBC, `WebClient`, reactive drivers.
- With virtual threads, Spring MVC handles high concurrency with simpler code; prefer it for most applications.
- Choose WebFlux for streaming-heavy systems, gateways, or teams already invested in it.
