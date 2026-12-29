# Docker Compose for local development

An application rarely runs alone: it needs a database, maybe a cache or a message broker. **Docker Compose** describes several containers in one file and starts them together with one command.

## A compose file

`compose.yaml` in the project root:

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_DB: bookmarks
      POSTGRES_USER: bookmarks
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql

volumes:
  db-data:
```

```bash
docker compose up -d     # start in the background
docker compose ps        # see what's running
docker compose logs db   # see the database's output
docker compose down      # stop (data in the volume is kept)
docker compose down -v   # stop and delete the data
```

The **volume** keeps the database's data between restarts.

## Connecting the app

If the app runs on your machine (from the IDE), it reaches the database through the published port, on `localhost`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bookmarks
spring.datasource.username=bookmarks
spring.datasource.password=secret
```

If the app also runs as a Compose service, it reaches the database by its **service name**, because Compose puts the services on a shared network:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookmarks
      SPRING_DATASOURCE_USERNAME: bookmarks
      SPRING_DATASOURCE_PASSWORD: secret
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: bookmarks
      POSTGRES_USER: bookmarks
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookmarks"]
      interval: 5s
      retries: 10
```

`localhost` inside a container means the container itself, which is why `db` is needed here. Getting this wrong is a very common cause of "Connection refused".

## Spring Boot's Compose support

Spring Boot can start `compose.yaml` services for you and configure the connection automatically. Add:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-docker-compose</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Now when you run the app from the IDE, Boot runs `docker compose up`, waits for the services, and sets `spring.datasource.*` from the Postgres container, with no properties needed. It's only active during development, not in tests or packaged JARs.

## Summary

- `compose.yaml` defines the services your app needs; `docker compose up -d` starts them.
- Use volumes to keep data; `down -v` removes it.
- From your machine, connect via `localhost`; from another container, via the service name.
- `spring-boot-docker-compose` starts services and configures connections automatically during development.
