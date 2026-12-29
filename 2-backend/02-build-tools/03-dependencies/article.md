# Dependencies and scopes

Adding a library to a Maven project means adding a `<dependency>` to `pom.xml`. This article covers how to find the right one, how scopes work, and how to fix common problems.

## Adding a dependency

1. Find the library's coordinates, from its documentation or by searching **central.sonatype.com** (Maven Central).
2. Add it to `<dependencies>`:

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.18.0</version>
</dependency>
```

3. Reload the Maven project in your IDE (or just run `mvn compile`).

If the library is managed by the Spring Boot parent (most popular ones are), leave out `<version>` and let Boot choose.

```warn header="Don't use IDE-only classpath fixes"
When an import is red, IntelliJ may offer to "Add library to classpath" or "Add Maven dependency". The first only changes IntelliJ's own settings, so the project compiles in the IDE but fails with `mvn`, on CI, and on teammates' machines. Always make the change in `pom.xml`. In a Spring Boot project, prefer the matching **starter**: for JPA, add `spring-boot-starter-data-jpa` rather than the bare `jakarta.persistence-api` jar.
```

## Scopes

A dependency's `<scope>` decides when it's on the classpath:

| Scope | Compile | Tests | Run time / packaged | Example |
|---|---|---|---|---|
| `compile` (default) | ✓ | ✓ | ✓ | Spring, Jackson |
| `runtime` | | ✓ | ✓ | database drivers: your code doesn't reference them directly |
| `test` | | ✓ (tests only) | | JUnit, Mockito, Testcontainers |
| `provided` | ✓ | ✓ | | APIs supplied by the environment at run time, like the Servlet API in a server such as Tomcat; also used for compile-only tools like Lombok |

Using `test` scope keeps test libraries out of your production JAR. Using `runtime` for drivers stops you from accidentally coding against driver-specific classes.

## Transitive dependencies and conflicts

If your project uses library A, and A uses library C version 1.0, you get C too. If library B needs C version 2.0, Maven has to pick one. Its rule: **the version closest to your project in the dependency tree wins** (and the first one declared, on a tie).

Picking the wrong one can cause `NoSuchMethodError` or `ClassNotFoundException` at run time. To investigate:

```bash
mvn dependency:tree -Dincludes=tools.jackson.core
```

To fix it, declare the version you need, or exclude the unwanted one:

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>some-library</artifactId>
    <version>1.2.0</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

With Spring Boot's parent managing versions, conflicts are much rarer.

## BOMs

A **BOM** (Bill of Materials) is a POM that only lists recommended versions for a family of libraries. Importing it lets you leave out versions for that family:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>${testcontainers.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Here the version comes from a property, `<testcontainers.version>`, defined in `<properties>`. Spring Boot's parent is essentially a big BOM plus build settings, and it already manages Testcontainers' version, so in a Boot project you wouldn't need this block at all.

## Keeping dependencies up to date

Outdated libraries are a major source of security vulnerabilities. Tools like GitHub's **Dependabot** or **Renovate** open pull requests when new versions appear. Locally, `mvn versions:display-dependency-updates` lists available updates.

## Summary

- Add libraries as `<dependency>` entries in `pom.xml`, never through IDE-only quick fixes.
- Scopes: `compile` (default), `runtime`, `test`, `provided`.
- Maven resolves version conflicts by nearest-wins; inspect with `mvn dependency:tree`, fix with explicit versions or exclusions.
- BOMs and the Spring Boot parent manage compatible versions for you.
