# Your first Spring Boot app

Let's create and run a real Spring Boot application. We'll build on it throughout Part 2: a small **bookmarks** service where users save links.

## 1. Generate the project

Go to **start.spring.io** (or in IntelliJ: **New Project → Spring Boot**) and choose:

- **Project**: Maven
- **Language**: Java
- **Spring Boot**: the latest 4.x release
- **Group**: `com.example`; **Artifact**: `bookmarks`
- **Packaging**: Jar; **Java**: 25
- **Dependencies**: **Spring Web**

Click **Generate**, unzip the download, and open the folder in IntelliJ.

## 2. Look around

```
bookmarks/
├── mvnw, mvnw.cmd, .mvn/            Maven wrapper
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/bookmarks/
    │   │   └── BookmarksApplication.java
    │   └── resources/
    │       └── application.properties
    └── test/java/com/example/bookmarks/
        └── BookmarksApplicationTests.java
```

`BookmarksApplication.java`:

```java
package com.example.bookmarks;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BookmarksApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookmarksApplication.class, args);
    }
}
```

- `main` is an ordinary Java entry point.
- `SpringApplication.run` starts Spring: it creates the container, scans for your classes, applies auto-configuration and starts the web server.
- `@SpringBootApplication` turns on component scanning (from this package downward) and auto-configuration.

```warn header="Keep your classes under the main package"
Spring only scans the package of the `@SpringBootApplication` class and its sub-packages. A controller in `com.example.other` won't be found. Put everything under `com.example.bookmarks`.
```

## 3. Add an endpoint

Create `src/main/java/com/example/bookmarks/HelloController.java`:

```java
package com.example.bookmarks;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello(@RequestParam(defaultValue = "world") String name) {
        return "Hello, " + name + "!";
    }
}
```

## 4. Run it

Click ▶ next to `main`, or in a terminal:

```bash
./mvnw spring-boot:run
```

The log ends with something like:

```
Tomcat started on port 8080 (http) with context path '/'
Started BookmarksApplication in 1.3 seconds
```

Now try it:

```bash
curl http://localhost:8080/hello
# Hello, world!

curl "http://localhost:8080/hello?name=Asha"
# Hello, Asha!
```

Or open the URL in a browser.

## 5. Return JSON

Return an object instead of a string, and Spring converts it to JSON automatically:

```java
public record Greeting(String message, java.time.Instant at) { }

@GetMapping("/greeting")
public Greeting greeting(@RequestParam(defaultValue = "world") String name) {
    return new Greeting("Hello, " + name, java.time.Instant.now());
}
```

```bash
curl "http://localhost:8080/greeting?name=Asha"
# {"message":"Hello, Asha","at":"2026-03-15T09:30:12.345Z"}
```

## 6. Build a JAR

```bash
./mvnw clean package
java -jar target/bookmarks-0.0.1-SNAPSHOT.jar
```

That single JAR contains your code, Spring, Tomcat and every other dependency. It runs anywhere with Java 25 installed.

## Changing the port

If 8080 is taken ("Port 8080 was already in use"), set another in `application.properties`:

```properties
server.port=8081
```

## Summary

- Generate projects with start.spring.io or IntelliJ's Spring Boot wizard.
- `@SpringBootApplication` + `SpringApplication.run` starts everything.
- `@RestController` + `@GetMapping` define endpoints; returned objects become JSON.
- `./mvnw spring-boot:run` runs the app; `./mvnw package` builds an executable JAR.
