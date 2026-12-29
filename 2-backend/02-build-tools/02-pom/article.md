# pom.xml explained

`pom.xml` (Project Object Model) describes a Maven project: its identity, its dependencies, and how to build it. Here's a typical one for a Spring Boot application, explained piece by piece.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.1</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>bookmarks</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>bookmarks</name>

    <properties>
        <java.version>25</java.version>
    </properties>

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
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## Coordinates: groupId, artifactId, version

Every Maven project and library is identified by three **coordinates**, often written `groupId:artifactId:version`:

- **groupId**: the organization or project group, usually a reversed domain: `com.example`, `org.postgresql`.
- **artifactId**: the name of this specific project or library: `bookmarks`, `postgresql`.
- **version**: e.g. `1.4.2`. A version ending in **`-SNAPSHOT`** means "work in progress"; released versions don't have it.

Your own project has coordinates too, so other projects could depend on it.

## parent

A POM can inherit settings from a **parent** POM. `spring-boot-starter-parent` provides sensible defaults: plugin configuration, encoding, and, most importantly, **a tested set of versions for hundreds of libraries**. That's why the dependencies above have no `<version>`: the parent supplies versions known to work together. This removes most "version hell".

To upgrade Spring Boot, you usually change just the parent's version.

## properties

Named values used across the POM. `java.version` tells the Spring Boot parent which Java version to compile for. Without the Boot parent, you'd set `<maven.compiler.release>25</maven.compiler.release>`.

## dependencies

Each `<dependency>` adds a library. Maven also downloads everything that library depends on (**transitive dependencies**). One starter can bring in dozens of JARs. See them all with:

```bash
mvn dependency:tree
```

`<scope>` controls when a dependency is available. See [Dependencies and scopes](info:dependencies).

## build and plugins

The `spring-boot-maven-plugin` repackages the normal JAR into an executable "fat JAR" containing all dependencies, and provides `mvn spring-boot:run`.

## Generating a POM

You rarely write a POM from scratch. **start.spring.io** (Spring Initializr), also built into IntelliJ's **New Project** wizard, generates a complete project with a POM for the dependencies you pick. You'll use it in [Your first Spring Boot app](info:first-app).

## Summary

- Coordinates `groupId:artifactId:version` identify projects and libraries.
- The Spring Boot parent POM manages versions, so dependencies usually need none.
- `<dependencies>` lists libraries; Maven adds their transitive dependencies.
- `mvn dependency:tree` shows everything that ends up on the classpath.
