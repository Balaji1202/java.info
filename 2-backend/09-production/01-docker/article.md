# Docker for Java applications

**Docker** packages an application with everything it needs to run (the right Java version, files, settings) into an **image**. The same image runs on your laptop, in testing and in production. Most Java services today are deployed as container images.

## Two terms

- An **image** is a packaged, read-only template: your app plus a Java runtime plus a minimal operating system.
- A **container** is a running instance of an image.

## Option 1: Spring Boot builds the image

Spring Boot can build an optimized image without a Dockerfile, using Cloud Native Buildpacks:

```bash
./mvnw spring-boot:build-image
docker run -p 8080:8080 bookmarks:0.0.1-SNAPSHOT
```

It picks a suitable JDK, sets sensible memory options, and layers the image so that rebuilds after code changes are fast. It's a good default.

## Option 2: a Dockerfile

For full control, write a `Dockerfile`. A **multi-stage** build compiles in one stage and copies only the result into a small runtime image:

```dockerfile
# Stage 1: build
FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

# Stage 2: run
FROM eclipse-temurin:25-jre
WORKDIR /app
RUN useradd --system --uid 1001 app
USER app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

Why it's written this way:

- **Two stages**: the final image contains a JRE and your JAR, not Maven, sources or build caches. It's smaller and has less to attack.
- **Dependencies first**: copying `pom.xml` and downloading dependencies before copying `src` lets Docker cache that slow step. Changing code doesn't re-download libraries.
- **Non-root user**: if the app is compromised, the attacker doesn't get root inside the container.
- **`MaxRAMPercentage`**: the JVM sizes its heap from the container's memory limit, but by default uses only 25% of it. 75% gives the heap most of the memory while leaving room for the JVM's other needs.

Build and run:

```bash
docker build -t bookmarks .
docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE=prod bookmarks
```

`-p 8080:8080` maps the container's port to your machine. `-e` sets environment variables, which is how configuration reaches the app (see [Configuration and profiles](info:configuration)).

## .dockerignore

Keep the build context small and avoid leaking files into the image:

```
target/
.git/
.idea/
*.log
.env
```

## Summary

- An image packages the app with its runtime; a container is a running image.
- `./mvnw spring-boot:build-image` builds a good image without a Dockerfile.
- In a Dockerfile, use a multi-stage build, cache dependencies, run as non-root, and size the heap with `MaxRAMPercentage`.
- Pass configuration with environment variables.
