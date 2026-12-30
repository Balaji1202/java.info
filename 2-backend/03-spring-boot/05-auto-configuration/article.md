deep: true

---

# Auto-configuration explained

This is a deep dive: it builds on [beans and dependency injection](info:beans-di) and [configuration](info:configuration), and shows how Boot decides which beans to create for you. You can skip it and continue with [Logging](info:logging).

Spring Boot seems to do a lot by magic: add a dependency, and suddenly there's a database connection pool, a JSON converter or a security filter. That magic is **auto-configuration**, and it follows simple rules.

## What happens at startup

When the application starts, roughly in this order:

1. **Read configuration** from properties files, environment variables and arguments.
2. **Component scan**: find your `@Component`, `@Service`, `@RestController`, `@Configuration` classes in the main package and below.
3. **Auto-configuration**: run Boot's built-in configuration classes. Each one checks some conditions and, if they're met, defines beans.
4. **Create beans** and inject them into each other.
5. **Start the embedded web server** and begin accepting requests.

## Conditions

Each auto-configuration class is guarded by conditions. Simplified, the data source configuration says:

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)            // only if JDBC classes are on the classpath
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(DataSource.class)  // only if you didn't define your own
    DataSource dataSource(DataSourceProperties props) {
        // build a HikariCP pool from spring.datasource.* properties
    }
}
```

Three common conditions:

- `@ConditionalOnClass`: is a certain library on the classpath? That's why **adding a dependency** switches a feature on.
- `@ConditionalOnMissingBean`: did you already define this bean yourself? That's why **your own beans always win**: define a `DataSource` and Boot's steps aside.
- `@ConditionalOnProperty`: is a certain property set? That's how many features are turned on or off in `application.properties`.

## So the classpath drives it

This explains a lot of Spring Boot behavior:

- Add `spring-boot-starter-data-jpa` → JPA classes appear → Boot configures Hibernate and an `EntityManager`.
- Add a JDBC or JPA starter plus a Postgres driver, and set `spring.datasource.url` → Boot builds a connection pool.
- Add `spring-boot-starter-flyway` → Boot runs your migrations at startup.
- Add `spring-boot-starter-security` → every endpoint suddenly requires a login.

And it explains a classic error. If you add JPA but don't configure a database:

```
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.
```

Boot saw JPA on the classpath and tried to set it up, but had no database to connect to.

## Seeing what was configured

Start the app with `--debug` (or set `debug=true`) to print the **conditions evaluation report**: which auto-configurations matched, and why others didn't. It's the best tool for "why is this bean (not) there?".

With Actuator, the `/actuator/conditions` and `/actuator/beans` endpoints show the same information at run time.

## Turning things off

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
```

or with a property, `spring.autoconfigure.exclude=...`. Usually, though, it's cleaner to just remove the dependency you don't need.

## Summary

- Auto-configuration classes define beans when their conditions are met.
- Conditions depend on the classpath, your own beans and properties.
- Adding a dependency switches features on; defining your own bean overrides Boot's.
- Run with `--debug` to see the conditions report.
