# Proxies and AOP

Many Spring features work just by adding an annotation: `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, `@Retryable`. There's no code in your method that starts a transaction or checks a cache, yet it happens. This article explains the mechanism, because it also explains the most common surprises.

## Cross-cutting concerns

Some behavior applies across many methods, regardless of what they do: transactions, security checks, caching, logging, metrics, retries. Writing it inside every method would bury the business logic. These are called **cross-cutting concerns**, and **AOP** (aspect-oriented programming) is the technique for adding them from the outside.

## Spring wraps beans in proxies

When a bean has a method with `@Transactional` (or a similar annotation), Spring doesn't hand out your object directly. It creates a **proxy**, a generated subclass or interface implementation, that wraps it:

```
caller ──▶ [ proxy: begin transaction ──▶ your method ──▶ commit/rollback ] 
```

Conceptually, the proxy for a transactional service looks like this:

```java
class BookmarkServiceProxy extends BookmarkService {
    private final BookmarkService target;
    private final TransactionManager tx;

    @Override
    public BookmarkResponse create(CreateBookmarkRequest req) {
        var status = tx.begin();
        try {
            BookmarkResponse result = target.create(req);
            tx.commit(status);
            return result;
        } catch (RuntimeException e) {
            tx.rollback(status);
            throw e;
        }
    }
}
```

Everyone who injects `BookmarkService` actually receives this proxy. You can see it in the debugger: the injected object's class has a name like `BookmarkService$$SpringCGLIB$$0`.

## Why self-calls don't work

The proxy only sees calls that come **through** it, from other beans. A call from one method of your class to another goes straight to `this`, the real object, skipping the proxy:

```java
@Service
public class ReportService {
    public void generateAll(List<Long> ids) {
        ids.forEach(this::generate);      // calls the real object: no transaction!
    }

    @Transactional
    public void generate(long id) { ... }
}
```

The same applies to `@Cacheable`, `@Async` and the rest. Fixes:

- move the annotated method into a different bean and inject it,
- or put the annotation on the outer method instead.

Also, the proxy can only intercept methods it can override, so annotations on **private**, **final** or **static** methods are silently ignored. Make annotated methods `public`: that's what every Spring feature supports. (Since Spring Framework 6, `@Transactional` also works on protected and package-private methods of class-based proxies, but other annotations may not.)

## Writing your own aspect

You can write aspects too, with the `spring-boot-starter-aspectj` starter (called `spring-boot-starter-aop` in Boot 3). Here's one that logs slow service calls:

```java
@Aspect
@Component
public class TimingAspect {
    private static final Logger log = LoggerFactory.getLogger(TimingAspect.class);

    @Around("within(@org.springframework.stereotype.Service *)")
    public Object time(ProceedingJoinPoint call) throws Throwable {
        long start = System.nanoTime();
        try {
            return call.proceed();                 // run the real method
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            if (ms > 200) {
                log.warn("{} took {} ms", call.getSignature().toShortString(), ms);
            }
        }
    }
}
```

- `@Aspect` marks the class as an aspect; `@Component` makes it a bean.
- The **pointcut** expression `within(@Service *)` selects which methods to wrap: here, every method of every `@Service` class.
- `@Around` **advice** runs around the call; `proceed()` invokes the original method.

Aspects are powerful but invisible when reading code, so use them sparingly, for truly cross-cutting concerns. Metrics and tracing are often better handled by Micrometer, which Spring already integrates.

## Summary

- Annotation-driven features like `@Transactional` work by wrapping beans in proxies.
- Only calls from outside the bean pass through the proxy: self-calls and private methods aren't intercepted.
- Aspects (`@Aspect`, `@Around`) let you add your own cross-cutting behavior; use them sparingly.
