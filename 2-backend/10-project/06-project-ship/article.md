# Shipping it

The application works and is tested. In this last step we prepare it for real use: health checks, a container image, continuous integration, and production configuration.

## Health checks

Actuator is already included, and `SecurityConfig` allows `/actuator/health/**` without login. Expose only what's needed ([Health checks with Actuator](info:actuator)). Add to `application.properties`:

```properties
management.endpoints.web.exposure.include=health,info
```

```bash
curl localhost:8080/actuator/health
# {"status":"UP","groups":["liveness","readiness"]}
```

The health check includes the database: if PostgreSQL is unreachable, the status is `DOWN` and the endpoint returns 503, so a load balancer stops sending traffic to this instance.

## A container image

`Dockerfile` in the project root ([Docker for Java applications](info:docker)):

```dockerfile
FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
RUN useradd --system --uid 1001 app
USER app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

And `.dockerignore`:

```
target/
.git/
.idea/
```

(Alternatively, `./mvnw spring-boot:build-image` builds a good image without a Dockerfile.)

## Running the full stack

To run the app itself in a container next to the database, extend `compose.yaml`. The app reaches the database by its service name, `db` ([Docker Compose for local development](info:compose)):

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookmarks
      SPRING_DATASOURCE_USERNAME: bookmarks
      SPRING_DATASOURCE_PASSWORD: bookmarks
      LOGGING_LEVEL_ORG_HIBERNATE_SQL: INFO
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: bookmarks
      POSTGRES_USER: bookmarks
      POSTGRES_PASSWORD: bookmarks
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookmarks"]
      interval: 5s
      retries: 10

volumes:
  db-data:
```

```bash
docker compose up --build
```

Spring Boot's Docker Compose support is a development-only dependency and isn't included in the packaged JAR, so inside the container, the environment variables provide the connection.

## Continuous integration

`.github/workflows/ci.yml` ([Continuous integration with GitHub Actions](info:ci)):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "25"
          cache: maven
      - run: ./mvnw --batch-mode verify
```

GitHub's runners have Docker, so the Testcontainers integration test runs there too. Protect `main` so pull requests need a green build before merging.

## Production configuration

In production, configuration comes from the environment, never from files in the repository ([Configuration and secrets in production](info:prod-config)):

| Setting | Example |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://db.internal:5432/bookmarks` |
| `SPRING_DATASOURCE_USERNAME` | `bookmarks_app` |
| `SPRING_DATASOURCE_PASSWORD` | from your platform's secret store |
| `LOGGING_LEVEL_ORG_HIBERNATE_SQL` | `INFO` (turn off SQL logging) |
| `LOGGING_STRUCTURED_FORMAT_CONSOLE` | `ecs` (JSON logs for log collection) |

Checklist before the first real users:

- HTTPS in front of the app (from your platform or a reverse proxy); HTTP Basic must never travel over plain HTTP.
- `ddl-auto=validate` and Flyway (already done).
- Database backups, and a restore you've actually tested.
- Alerts on error rate and latency.

## Where to go from here

You've built a complete, tested, deployable service using almost everything in Part 2. Good next steps, each building on an article you've read:

- Replace HTTP Basic with JWTs from an identity provider such as Keycloak ([Authentication with JWT](info:jwt)).
- Add an OpenAPI description and Swagger UI ([API documentation with OpenAPI](info:openapi)).
- Fetch page titles automatically when a bookmark is saved, with a timeout and a fallback ([Calling other APIs from Spring](info:rest-client), [Resilience](info:resilience)).
- Import bookmarks from a CSV upload (the deep dive [File uploads and downloads](info:file-uploads)).
- Add metrics and tracing ([Observability and distributed tracing](info:tracing)).

The tasks below suggest a few smaller extensions to practice on.

## Summary

- Actuator health checks with liveness and readiness tell the platform when to route traffic.
- A multi-stage Dockerfile builds a small, non-root image; Compose runs the full stack.
- CI runs every test, including the Testcontainers one, on each change.
- Production settings come from environment variables and secret stores.
