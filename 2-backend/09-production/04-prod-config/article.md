# Configuration and secrets in production

The same application image moves from your laptop to testing to production. What changes between them is **configuration**: database addresses, credentials, feature switches, log levels. Getting this right keeps deployments predictable and secrets safe.

## Configuration comes from the environment

Build the artifact once, and configure it per environment from outside. Spring Boot's ordering helps: environment variables override properties files (see [Configuration and profiles](info:configuration)).

```bash
SPRING_PROFILES_ACTIVE=prod
SPRING_DATASOURCE_URL=jdbc:postgresql://db.internal:5432/bookmarks
SPRING_DATASOURCE_USERNAME=bookmarks_app
SPRING_DATASOURCE_PASSWORD=...        # injected by the platform, never committed
```

Keep `application.properties` for defaults that are safe everywhere, and environment-specific values in the environment.

## Secrets

Passwords, API keys, signing keys and tokens are **secrets**. Rules:

- **Never commit secrets to Git**, not even in a private repository, and not "temporarily". Git history keeps them forever. If one is committed, treat it as leaked: rotate it.
- Add `.env` and local secret files to `.gitignore`.
- In production, store secrets in your platform's secret store (Kubernetes Secrets, AWS Secrets Manager, Azure Key Vault, HashiCorp Vault…) and inject them as environment variables or mounted files.
- Spring Boot can read mounted secret files with `spring.config.import=configtree:/run/secrets/`.
- Give each environment its own credentials, with only the permissions it needs.

## A production checklist

- **Profile**: run with `SPRING_PROFILES_ACTIVE=prod` (or equivalent settings).
- **Database**: `spring.jpa.hibernate.ddl-auto=validate`; schema changes go through Flyway.
- **Logging**: `INFO` or `WARN` by default; no SQL logging; no secrets or personal data in logs; console output in JSON for log collectors.
- **Errors**: no stack traces in API responses (see [Error handling in APIs](info:error-handling-api)).
- **Actuator**: only `health` (and maybe `info`, `prometheus`) exposed; the rest secured or on an internal port.
- **Memory**: set `-XX:MaxRAMPercentage` or explicit heap limits that fit the container.
- **Graceful shutdown**: `server.shutdown=graceful` (the default) lets in-flight requests finish when the platform stops a container.
- **Timeouts**: set connection and read timeouts on HTTP clients and the connection pool, so one slow dependency can't hang everything.
- **Health probes**: point liveness and readiness probes at `/actuator/health/liveness` and `/readiness`.

## Feature switches

Simple on/off switches can be properties:

```properties
bookmarks.preview.enabled=false
```

```java
@Bean
@ConditionalOnProperty(name = "bookmarks.preview.enabled", havingValue = "true")
PreviewService previewService() { ... }
```

Flipping them per environment lets you ship code before turning the feature on.

## Summary

- Build once; configure each environment from outside, mostly with environment variables.
- Never commit secrets; inject them from a secret store; rotate anything that leaks.
- Use a production checklist: profile, `ddl-auto=validate`, safe logging, protected Actuator, memory limits, timeouts.
