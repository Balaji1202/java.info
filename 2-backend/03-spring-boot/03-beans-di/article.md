# Beans and dependency injection

The objects that Spring creates and manages are called **beans**. Understanding how beans are created and connected is the key to understanding any Spring application.

## Declaring beans with annotations

Annotate a class, and Spring creates one instance of it at startup:

| Annotation | Use for |
|---|---|
| `@Component` | any general-purpose bean |
| `@Service` | business logic |
| `@Repository` | data access (also translates database exceptions) |
| `@RestController` / `@Controller` | web endpoints |
| `@Configuration` | classes that define beans with `@Bean` methods (below) |

`@Service`, `@Repository` and `@Controller` are specialized forms of `@Component`. They behave almost identically; the different names document the role of each class.

## Injecting dependencies through the constructor

When a bean needs another bean, declare it as a constructor parameter:

```java
@Service
public class BookmarkService {
    private final BookmarkRepository repository;
    private final Clock clock;

    public BookmarkService(BookmarkRepository repository, Clock clock) {
        this.repository = repository;
        this.clock = clock;
    }
}

@RestController
public class BookmarkController {
    private final BookmarkService service;

    public BookmarkController(BookmarkService service) {
        this.service = service;
    }
}
```

At startup Spring works out the order: it creates the repository and the clock, passes them to `BookmarkService`'s constructor, then passes the service to the controller. You never write `new BookmarkService(...)`.

This is **constructor injection**, the recommended style:

- dependencies are explicit and can be `final`,
- the object is fully set up when it's created,
- in tests you can just call the constructor with fakes, no Spring needed.

You'll also see **field injection** in older code:

```java
@Autowired
private BookmarkRepository repository;   // works, but avoid
```

It hides dependencies and makes testing harder. With a single constructor, `@Autowired` isn't needed at all.

## Defining beans with @Bean

To make a bean from a class you can't annotate (because it's from a library), or that needs custom setup, write a `@Bean` method in a `@Configuration` class:

```java
@Configuration
public class AppConfig {

    @Bean
    public Clock clock() {
        return Clock.systemUTC();
    }

    @Bean   // RestClient.Builder comes from spring-boot-starter-restclient
    public RestClient paymentClient(RestClient.Builder builder) {
        return builder.baseUrl("https://payments.example.com").build();
    }
}
```

The method's return value becomes a bean, and its parameters are injected like constructor parameters.

## Singletons

By default each bean is a **singleton**: one instance shared by the whole application, including every web request. That's efficient, but it means **beans must not keep per-request state in fields**:

```java
@Service
public class CheckoutService {
    private Cart currentCart;   // BUG: shared by all users at the same time!
}
```

Keep per-request data in local variables and method parameters. Fields in beans should be other beans and configuration, set once in the constructor.

## When there's more than one candidate

If two beans implement the same interface, Spring doesn't know which to inject and fails at startup:

```
Parameter 0 of constructor in OrderService required a single bean, but 2 were found:
	- emailNotifier
	- smsNotifier
```

Resolve it by marking one as the default with `@Primary`, or by choosing explicitly with `@Qualifier("smsNotifier")` on the parameter. Or inject all of them as a `List<Notifier>`.

## Common startup errors

- **"No qualifying bean of type X"**: X isn't a bean. Did you forget `@Service`? Is the class outside the main package? Is the starter that provides it missing?
- **"The dependencies of some of the beans in the application context form a cycle"**: A needs B and B needs A. Restructure: usually a third class should hold the shared logic.

## Summary

- Beans are objects created and managed by Spring.
- Declare them with `@Component`, `@Service`, `@Repository`, `@RestController`, or `@Bean` methods.
- Use constructor injection: list dependencies as constructor parameters.
- Beans are singletons; never store per-request data in their fields.
