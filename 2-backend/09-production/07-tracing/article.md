# Observability and distributed tracing

When something goes wrong in production, you need to answer: *what happened, where, and why?* **Observability** is the ability to answer such questions from the outside, using three kinds of data:

| Signal | Answers | Covered in |
|---|---|---|
| **Logs** | what happened in detail, event by event | [Logging](info:logging) |
| **Metrics** | how much, how often, how fast, over time | [Health checks with Actuator](info:actuator) |
| **Traces** | where the time went in one request, across services | this article |

## The problem traces solve

A user reports that checkout is slow. The request touched the gateway, the order service, the payment service, the database three times, and Kafka. Each service has its own logs. Which step was slow?

A **trace** follows one request through every service. It's made of **spans**, one per unit of work (an HTTP call, a query), each with a start time, duration and parent:

```
checkout (gateway)                       ████████████████████████  840 ms
 └─ POST /orders (order-service)          ██████████████████████   800 ms
     ├─ SELECT cart (database)            █                         12 ms
     ├─ POST /charge (payment-service)       ████████████████      690 ms   ← here
     │   └─ call to card network                ███████████████    650 ms
     └─ INSERT order (database)                                 █   9 ms
```

Every span carries the same **trace ID**. Services pass it to each other in request headers (the W3C `traceparent` header), so the pieces join up.

## Tracing in Spring Boot

Spring Boot uses **Micrometer Tracing**, and exports traces using **OpenTelemetry**, the vendor-neutral standard:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

```properties
management.tracing.sampling.probability=1.0
management.opentelemetry.tracing.export.otlp.endpoint=http://localhost:4318/v1/traces
```

That's enough for Spring to create spans for incoming requests, `RestClient` calls, JDBC queries, Kafka messages and more, and to send them to a tracing backend such as **Jaeger**, **Grafana Tempo**, or a commercial observability service. (Property names vary a little between Boot versions; IntelliJ's auto-completion shows the current ones.)

In production, `sampling.probability` is usually lower (say `0.1`), recording only some traces to reduce overhead and cost.

## Connecting logs and traces

With tracing enabled, Spring Boot adds the trace and span IDs to every log line:

```
INFO 4321 --- [bookmarks] [nio-8080-exec-1] [6f9c2a1b8e4d3c7a9b0c1d2e3f4a5b6c-1a2b3c4d5e6f7a8b] c.e.b.BookmarkService : Creating bookmark
```

When a trace shows a slow or failed span, you search the logs for that trace ID and see exactly what each service logged for that one request. With [structured JSON logs](info:logging), these IDs become fields your log system can filter on.

## Custom spans

To see the time spent in your own code, wrap it in an **observation**:

```java
@Observed(name = "bookmarks.import", contextualName = "import-csv")
public ImportResult importCsv(InputStream in) { ... }
```

Each `@Observed` method produces both a span and a timing metric. It's an annotation-based aspect, so it needs the `spring-boot-starter-aspectj` starter, and it must be switched on with `management.observations.annotations.enabled=true`.

## Observability in practice

- **Dashboards** for key metrics: request rate, error rate and latency (the "RED" metrics) per endpoint, plus JVM memory and connection pool usage.
- **Alerts** on symptoms users feel (error rate up, latency up), not on every internal detail.
- **Correlation**: from an alert to a dashboard, to traces of slow requests, to the logs of one trace.

## Summary

- Observability combines logs, metrics and traces.
- A trace follows one request across services as a tree of timed spans sharing a trace ID.
- Spring Boot creates spans automatically with Micrometer Tracing and exports them via OpenTelemetry.
- Trace IDs in logs connect all three signals; sample traces in production.
