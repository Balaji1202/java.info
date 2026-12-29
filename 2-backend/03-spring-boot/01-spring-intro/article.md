# What are Spring and Spring Boot?

Most Java backend jobs involve **Spring**. This article explains what it is, what Spring Boot adds, and why they're so widely used.

## The problem

A web service needs to do a lot besides your business logic: listen for HTTP requests, route them to the right code, convert JSON to objects and back, validate input, talk to a database, manage transactions, handle security, read configuration, log, and report health. Writing all of that yourself would take years.

## Spring Framework

**Spring** is a large, mature framework (first released in 2003) that provides these building blocks. At its core is one idea: the **inversion of control (IoC) container**.

Normally your code creates the objects it needs:

```java
public class OrderService {
    private final PaymentClient payments = new PaymentClient("https://pay.example", 5000);
    private final OrderRepository orders = new OrderRepository(dataSource);
}
```

With Spring, you only declare what you need, and the container creates the objects and wires them together:

```java
@Service
public class OrderService {
    private final PaymentClient payments;
    private final OrderRepository orders;

    public OrderService(PaymentClient payments, OrderRepository orders) {
        this.payments = payments;
        this.orders = orders;
    }
}
```

Control over object creation is "inverted": it belongs to the framework, not your code. This is **dependency injection**, and it makes code modular and easy to test. See [Beans and dependency injection](info:beans-di).

On top of the container, Spring has many modules:

| Module | Purpose |
|---|---|
| Spring MVC | web applications and REST APIs |
| Spring Data | database access with minimal code (JPA, MongoDB, Redis…) |
| Spring Security | authentication and authorization |
| Spring Batch, Integration, Cloud… | batch jobs, messaging, distributed systems |

## Spring Boot

Plain Spring needed a lot of configuration to get started. **Spring Boot** (2014) makes it quick:

- **Starters**: one dependency per feature. `spring-boot-starter-webmvc` brings Spring MVC, an embedded web server, JSON support and logging, in compatible versions.
- **Auto-configuration**: Boot looks at what's on the classpath and configures it with sensible defaults. Add a Postgres driver and it sets up a connection pool; add Flyway and it runs migrations. See [Auto-configuration explained](info:auto-configuration).
- **Embedded server**: the web server (Tomcat by default) runs inside your application. You build one JAR and start it with `java -jar`, with no separate server to install.
- **Production features**: health checks, metrics and externalized configuration. See [Health checks with Actuator](info:actuator).

In short: **Spring is the framework, Spring Boot is the fast, opinionated way to use it.** Almost all new Spring projects use Spring Boot.

## Versions

This tutorial uses **Spring Boot 4**, built on **Spring Framework 7**. It requires at least Java 17 and fully supports Java 25. Most concepts are the same in Spring Boot 3, which you'll meet in many existing projects. The main visible differences are a few renamed starters (Boot 3's `spring-boot-starter-web` became `spring-boot-starter-webmvc`) and Jackson 3 for JSON.

## What a Spring Boot app looks like

```java
@SpringBootApplication
public class BookmarksApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookmarksApplication.class, args);
    }
}

@RestController
class HelloController {
    @GetMapping("/hello")
    String hello() {
        return "Hello from Spring Boot";
    }
}
```

That's a complete web application. Run it, open `http://localhost:8080/hello`, and you get the text back. The next article builds one step by step.

## Summary

- Spring is a framework built around an IoC container that creates and wires your objects (dependency injection).
- Spring Boot adds starters, auto-configuration and an embedded server, so apps start with almost no setup.
- This tutorial uses Spring Boot 4; Boot 3 is very similar.
