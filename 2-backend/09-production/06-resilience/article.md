# Resilience: timeouts, retries and circuit breakers

Your service depends on others: a database, a payment provider, an email API, another team's service. Sooner or later, each one will be slow or down. A **resilient** service keeps working, perhaps in a reduced way, instead of failing completely or freezing.

## How one slow dependency takes everything down

Suppose the preview service usually answers in 50 ms, but today it takes 60 seconds. Every request that calls it holds a thread (and maybe a database connection) for a minute. Requests pile up, the connection pool runs dry, and soon even endpoints that never call the preview service stop responding. One slow dependency has caused a complete outage. This is a **cascading failure**, and the tools below exist to prevent it.

## 1. Timeouts

The most important rule: **every remote call needs a timeout**. Many clients wait forever by default.

- **Connect timeout**: how long to wait to establish a connection (1–2 seconds is typical).
- **Read timeout**: how long to wait for a response (based on what the dependency normally needs, plus headroom).

Configure them on HTTP clients ([Calling other APIs from Spring](info:rest-client)), on the database pool (`spring.datasource.hikari.connection-timeout`), and on any other client library. A fast failure is far better than a hung thread.

## 2. Retries

Some failures are temporary: a dropped connection, a 503 during a deployment. Retrying can turn them into successes. Spring Framework 7 includes retry support:

```java
@Configuration
@EnableResilientMethods
public class ResilienceConfig { }

@Service
public class PreviewService {

    @Retryable(includes = PreviewUnavailableException.class, maxRetries = 3, delay = 200, multiplier = 2)
    public PagePreview fetch(String url) {
        return previewClient.fetch(url);
    }
}
```

This retries up to three times, waiting 200 ms, then 400 ms, then 800 ms (**exponential backoff**). Rules for retrying:

- Retry only **temporary** errors (timeouts, 502/503/504), never 400 Bad Request or 404.
- Retry only **idempotent** operations, or ones protected by an idempotency key. Retrying "charge card" blindly can charge twice.
- Add backoff, ideally with random **jitter**, so many clients don't retry in lockstep and hammer a recovering service.
- Keep the total time bounded: retries multiply the worst-case latency.

`@Retryable` is proxy-based, like other annotations. See [Proxies and AOP](info:proxies-aop).

## 3. Circuit breakers

If a dependency is clearly down, retrying every request just wastes time and adds load. A **circuit breaker** watches failures and, past a threshold, **opens**: calls fail immediately for a while, without even trying. After a pause it lets a few test calls through; if they succeed, it **closes** again.

```
CLOSED ──(too many failures)──▶ OPEN ──(wait)──▶ HALF-OPEN ──(test calls succeed)──▶ CLOSED
                                  ▲                    │
                                  └──(test calls fail)─┘
```

The usual library is **Resilience4j**, with Spring Boot support:

```java
@CircuitBreaker(name = "previews", fallbackMethod = "noPreview")
public PagePreview fetch(String url) {
    return previewClient.fetch(url);
}

private PagePreview noPreview(String url, Throwable cause) {
    return PagePreview.unavailable(url);   // degrade gracefully
}
```

```properties
resilience4j.circuitbreaker.instances.previews.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.previews.wait-duration-in-open-state=30s
```

## 4. Fallbacks and graceful degradation

Decide in advance what happens when a dependency fails:

- show bookmarks without previews,
- serve slightly stale data from a cache,
- accept an order and send the confirmation email later,
- hide a recommendations panel.

The core of the product keeps working even when extras fail.

## 5. Bulkheads and rate limits

- A **bulkhead** limits how many concurrent calls go to one dependency (for example with a `Semaphore` or Spring's `@ConcurrencyLimit`), so a slow dependency can't consume every thread.
- **Rate limiting** protects your own service from being overwhelmed by clients; see the Redis example in [NoSQL: MongoDB and Redis](info:nosql).

## Summary

- One slow dependency can cascade into a full outage.
- Put timeouts on every remote call.
- Retry only temporary failures of idempotent operations, with backoff and jitter.
- Circuit breakers fail fast while a dependency is down; fallbacks keep the core product working.
- Limit concurrency per dependency with bulkheads.
