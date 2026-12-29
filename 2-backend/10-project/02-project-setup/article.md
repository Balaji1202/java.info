# Setting up the project

In this step we create the project, start a database, and define the schema. At the end, the application starts and connects to PostgreSQL, with all tables in place.

## 1. Generate the project

On **start.spring.io** (or IntelliJ's **New Project → Spring Boot**), choose Maven, Java 25, the latest Spring Boot 4 release, group `com.example`, artifact `bookmarks`, and these dependencies:

- Spring Web
- Spring Data JPA
- PostgreSQL Driver
- Flyway Migration
- Validation
- Spring Security
- Spring Boot Actuator
- Testcontainers
- Docker Compose Support

Open the project in IntelliJ. The `pom.xml` should contain these dependencies (Initializr adds the matching test starters too):

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-flyway</artifactId>
    </dependency>
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-database-postgresql</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-docker-compose</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>

    <!-- tests -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers-postgresql</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers-junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

If any is missing, add it to `pom.xml` and reload Maven. Don't add libraries through IDE quick fixes (see [Dependencies and scopes](info:dependencies)).

## 2. Start PostgreSQL

Create `compose.yaml` in the project root (see [Docker Compose for local development](info:compose)):

```yaml
services:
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

volumes:
  db-data:
```

Because the project includes **Docker Compose Support**, Spring Boot starts this database automatically when you run the app from the IDE, and configures the connection for you. (You can also start it yourself with `docker compose up -d`.)

## 3. Configure the application

`src/main/resources/application.properties`:

```properties
spring.application.name=bookmarks

# Flyway owns the schema; Hibernate only checks it
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
spring.jpa.properties.hibernate.default_batch_fetch_size=50

# Virtual threads for request handling
spring.threads.virtual.enabled=true

# Standard error format, and sensible paging limits
spring.mvc.problemdetails.enabled=true
spring.data.web.pageable.max-page-size=100

# Development convenience: see the SQL
logging.level.org.hibernate.SQL=DEBUG
```

Each line was explained earlier: [Entities and mapping](info:entities) (`validate`), [Lazy loading](info:lazy-loading) (open-in-view, batch fetching), [Virtual threads](info:virtual-threads), [Error handling](info:error-handling-api), [Pagination](info:pagination).

There's no `spring.datasource.url` here: during development, Docker Compose Support provides it. In production, it comes from environment variables (see [Shipping it](info:project-ship)).

## 4. The first migration

Create `src/main/resources/db/migration/V1__initial_schema.sql`:

```sql
CREATE TABLE users (
    id            BIGSERIAL     PRIMARY KEY,
    email         VARCHAR(255)  NOT NULL,
    password_hash VARCHAR(255)  NOT NULL,
    display_name  VARCHAR(100)  NOT NULL,
    created_at    TIMESTAMPTZ   NOT NULL,
    CONSTRAINT uq_users_email UNIQUE (email)
);

CREATE TABLE bookmarks (
    id         BIGSERIAL     PRIMARY KEY,
    user_id    BIGINT        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    title      VARCHAR(200)  NOT NULL,
    url        VARCHAR(2000) NOT NULL,
    notes      TEXT,
    created_at TIMESTAMPTZ   NOT NULL,
    updated_at TIMESTAMPTZ   NOT NULL,
    version    BIGINT        NOT NULL DEFAULT 0,
    CONSTRAINT uq_bookmarks_user_url UNIQUE (user_id, url)
);

CREATE INDEX idx_bookmarks_user_created ON bookmarks (user_id, created_at DESC);

CREATE TABLE tags (
    id   BIGSERIAL   PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    CONSTRAINT uq_tags_name UNIQUE (name)
);

CREATE TABLE bookmark_tags (
    bookmark_id BIGINT NOT NULL REFERENCES bookmarks (id) ON DELETE CASCADE,
    tag_id      BIGINT NOT NULL REFERENCES tags (id),
    PRIMARY KEY (bookmark_id, tag_id)
);

CREATE INDEX idx_bookmark_tags_tag ON bookmark_tags (tag_id);
```

Notice the decisions in the schema itself:

- **Unique constraints** guarantee no duplicate emails or duplicate URLs per user, even under concurrent requests.
- The **composite index** `(user_id, created_at DESC)` serves our main query, "this user's bookmarks, newest first" ([Indexes](info:indexes)).
- `ON DELETE CASCADE` removes a user's bookmarks with the user.

## 5. Run it

Run `BookmarksApplication` from the IDE. In the log you should see Docker Compose starting PostgreSQL, then:

```
Migrating schema "public" to version "1 - initial schema"
Successfully applied 1 migration to schema "public"
Started BookmarksApplication in 3.2 seconds
```

Visit `http://localhost:8080/actuator/health`. Spring Security is on and we haven't configured it yet, so the browser shows Spring Security's login page (and `curl` gets a 401). That's expected, and we'll configure it in [Users and security](info:project-users).

Commit your work:

```bash
git init
git add .
git commit -m "Project setup with schema"
```

## Summary

- The project is generated with web, JPA, PostgreSQL, Flyway, validation, security, actuator and testing support.
- Docker Compose Support starts PostgreSQL and wires the connection during development.
- The schema, with constraints and indexes, lives in a Flyway migration; Hibernate only validates it.
