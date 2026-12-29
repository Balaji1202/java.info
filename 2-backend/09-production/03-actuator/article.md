# Health checks with Actuator

In production, you need to know whether your application is healthy, how it's performing, and what it's configured with. **Spring Boot Actuator** adds endpoints for all of this.

## Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

## Health

```bash
curl localhost:8080/actuator/health
# {"status":"UP"}
```

Health checks include every component Boot knows about: the database, disk space, and others. If the database is unreachable, the status becomes `DOWN` and the endpoint returns 503. Load balancers and orchestrators like Kubernetes call this endpoint to decide whether to send traffic to an instance or restart it.

Spring Boot also provides **liveness** (`/actuator/health/liveness`: is the app running at all?) and **readiness** (`/actuator/health/readiness`: is it ready for traffic?) groups, enabled by default in Boot 4. They map directly to Kubernetes probes.

To see component details while developing:

```properties
management.endpoint.health.show-details=always
```

## Other endpoints

Only `health` is exposed over HTTP by default. Expose others deliberately:

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
```

| Endpoint | Shows |
|---|---|
| `/actuator/info` | application info, such as version and git commit |
| `/actuator/metrics` | JVM memory, threads, HTTP request timings, connection pool usage… |
| `/actuator/prometheus` | metrics in Prometheus format (needs `micrometer-registry-prometheus`) |
| `/actuator/loggers` | view and change log levels at run time |
| `/actuator/env`, `/actuator/configprops` | configuration (sensitive!) |
| `/actuator/beans`, `/actuator/conditions` | beans and auto-configuration report |

```warn
Endpoints like `env`, `configprops`, `heapdump` and `loggers` reveal or change sensitive things. Don't expose them publicly. Secure them with Spring Security, or serve Actuator on a separate internal port with `management.server.port=8081`.
```

## Metrics

Actuator uses **Micrometer**, a metrics library that can send data to Prometheus, Datadog, CloudWatch and many others. Out of the box you get request counts and latencies per endpoint, JVM memory and GC, and HikariCP pool usage. You can add your own:

```java
@Service
public class BookmarkService {
    private final Counter created;

    public BookmarkService(MeterRegistry registry, BookmarkRepository repository) {
        this.created = registry.counter("bookmarks.created");
        ...
    }

    public BookmarkResponse create(CreateBookmarkRequest req) {
        ...
        created.increment();
    }
}
```

For following individual requests across services, see [Observability and distributed tracing](info:tracing).

## Summary

- `spring-boot-starter-actuator` adds operational endpoints under `/actuator`.
- `/actuator/health` (with liveness and readiness groups) tells platforms whether to route traffic or restart.
- Expose only what you need, and protect sensitive endpoints.
- Micrometer metrics cover HTTP, JVM and database pool out of the box.
