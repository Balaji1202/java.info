deep: true

---

# Gradle basics

This is a deep dive: it builds on [Maven basics](info:maven) and [dependencies](info:dependencies). This tutorial uses Maven throughout, so you need Gradle only to read projects that use it. You can skip it and continue with [The Maven and Gradle wrappers](info:wrapper).

**Gradle** is the other major Java build tool. It does the same jobs as Maven (dependencies, compiling, testing, packaging) and uses the same project layout and the same Maven Central repository. The difference is the build file: instead of XML, Gradle uses code, written in Kotlin or Groovy.

## A Spring Boot build file

`build.gradle.kts` (Kotlin DSL, the default for new projects):

```groovy
plugins {
    java
    id("org.springframework.boot") version "4.2.1"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.example"
version = "0.0.1-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
}

tasks.test {
    useJUnitPlatform()
}
```

The Groovy version (`build.gradle`) looks almost the same, with single quotes and fewer parentheses:

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
}
```

## Dependency configurations

Gradle's equivalents of Maven scopes:

| Gradle | Maven scope |
|---|---|
| `implementation` | `compile` |
| `runtimeOnly` | `runtime` |
| `compileOnly` | `provided` |
| `testImplementation` | `test` |
| `annotationProcessor` | (annotation processors, like Lombok or MapStruct) |

Dependencies are written as one string: `"group:artifact:version"`.

## Tasks

Gradle's work is organized into **tasks**:

```bash
./gradlew build          # compile, test, and package
./gradlew test           # run tests
./gradlew bootRun        # start the Spring Boot app
./gradlew clean          # delete build/
./gradlew dependencies   # show the dependency tree
./gradlew tasks          # list available tasks
```

Output goes to `build/` instead of Maven's `target/`. The JAR ends up in `build/libs/`.

## Maven or Gradle?

| | Maven | Gradle |
|---|---|---|
| Build file | XML, declarative, verbose but uniform | Kotlin/Groovy code, concise, flexible |
| Speed | good | faster on large projects (incremental builds, caching) |
| Learning curve | gentler | steeper when builds get custom |
| Common in | enterprise backends | Android (required), many newer projects |

Both are excellent. The examples in this tutorial use Maven because it's more common for Spring Boot backends and easier to read, but every example works in Gradle too. If you join a team, use whatever the project uses.

## Summary

- Gradle uses the same layout and repositories as Maven, with a code-based build file.
- `implementation`, `runtimeOnly`, `compileOnly` and `testImplementation` correspond to Maven scopes.
- `./gradlew build`, `test` and `bootRun` are the everyday tasks.
