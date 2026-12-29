# Scheduled and asynchronous tasks

Not all work happens because a request arrived. Some runs on a schedule: nightly cleanup, hourly reports, checking for expired subscriptions. And some work triggered by a request shouldn't make the user wait: sending an email, resizing an image, calling a slow API.

## Scheduled tasks

Enable scheduling, then annotate methods on any bean:

```java
@SpringBootApplication
@EnableScheduling
public class BookmarksApplication { ... }

@Component
public class CleanupJobs {
    private static final Logger log = LoggerFactory.getLogger(CleanupJobs.class);
    private final BookmarkRepository repository;

    public CleanupJobs(BookmarkRepository repository) {
        this.repository = repository;
    }

    @Scheduled(cron = "0 0 3 * * *", zone = "Asia/Kolkata")   // every day at 03:00
    @Transactional
    public void deleteOldArchived() {
        int deleted = repository.deleteArchivedBefore(Instant.now().minus(Duration.ofDays(365)));
        log.info("Deleted {} old archived bookmarks", deleted);
    }

    @Scheduled(fixedDelay = 60_000)   // one minute after the previous run finished
    public void refreshPreviews() { ... }
}
```

Ways to schedule:

| Attribute | Meaning |
|---|---|
| `fixedDelay = 60000` | wait this long after each run **finishes** |
| `fixedRate = 60000` | start every 60 seconds, regardless of duration |
| `cron = "0 */15 * * * *"` | a cron expression: second, minute, hour, day, month, weekday |
| `initialDelay` | wait before the first run |

Values can come from configuration: `@Scheduled(cron = "${jobs.cleanup.cron}")`.

### Several instances

If your application runs on three servers, each one runs every scheduled job, so the nightly cleanup runs three times. Options:

- make the job safe to run concurrently (idempotent),
- use a lock so only one instance runs it; the **ShedLock** library does this with a database table,
- run scheduled work in a separate, single-instance deployment, or with your platform's scheduler (a Kubernetes CronJob, for example).

## Asynchronous methods

`@Async` runs a method on a background thread and returns to the caller immediately:

```java
@SpringBootApplication
@EnableAsync
public class BookmarksApplication { ... }

@Service
public class WelcomeEmails {
    @Async
    public void send(String email) {
        mailClient.send(email, "Welcome!", "...");   // runs in the background
    }
}
```

```java
@PostMapping("/api/users")
@ResponseStatus(HttpStatus.CREATED)
public UserResponse register(@Valid @RequestBody RegisterRequest req) {
    UserResponse user = users.register(req);
    welcomeEmails.send(user.email());   // returns immediately
    return user;
}
```

An `@Async` method can return `void`, or a `CompletableFuture<T>` if the caller needs the result later.

Things to know:

- It's proxy-based: calling an `@Async` method from the same class runs it synchronously. See [Proxies and AOP](info:proxies-aop).
- Exceptions in `void` async methods don't reach the caller. Log them, or configure an `AsyncUncaughtExceptionHandler`.
- Spring Boot configures the thread pool; with `spring.threads.virtual.enabled=true`, async tasks run on virtual threads.

## When the work must not be lost

`@Async` work lives only in memory. If the application restarts while the email is still being sent, it's gone, and nobody knows. For work that must happen:

- save a record of it in the database in the same transaction as the main change (for example an `outbox` table), and have a scheduled job process pending records,
- or put it on a message broker. See [Messaging with Kafka](info:messaging).

## Summary

- `@EnableScheduling` + `@Scheduled(cron = ..., fixedDelay = ...)` runs recurring jobs.
- With several instances, prevent duplicate runs with idempotent jobs, ShedLock or a single scheduler.
- `@EnableAsync` + `@Async` runs work in the background so the caller doesn't wait.
- In-memory async work can be lost on restart; use an outbox table or a message broker for work that must happen.
