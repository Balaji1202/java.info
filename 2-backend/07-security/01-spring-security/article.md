# Spring Security basics

Most APIs need to know **who** is calling (authentication) and **what they're allowed to do** (authorization). Spring Security handles both. It's powerful and has a reputation for being confusing, mostly because it does a lot automatically. This article explains what it does and how to configure it.

## Adding it

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Restart the app and every endpoint now returns **401 Unauthorized**. Spring Boot's defaults:

- all endpoints require authentication,
- there's one user named `user`, with a random password printed in the log at startup,
- HTTP Basic and a login form are enabled.

These defaults are "secure by default", not what you'll ship. You replace them with your own configuration.

## The filter chain

Spring Security works as a chain of **filters** that run before your controllers (see [The life of a request](info:request-lifecycle)). Each filter does one job: read a token, check a session, enforce access rules, handle CORS. If a filter rejects the request, it never reaches your code.

## Configuring access rules

Define a `SecurityFilterChain` bean:

```java
@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health", "/api/public/**").permitAll()
                .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }
}
```

- Rules are checked **top to bottom**; the first match wins. Put specific rules first and `anyRequest()` last.
- `permitAll()`: anyone; `authenticated()`: any logged-in user; `hasRole("ADMIN")`: users with that role.
- `csrf` protection guards browser sessions that use cookies. A stateless API that uses tokens in the `Authorization` header can disable it. If your API uses cookies for login, keep it on.
- `STATELESS`: don't create HTTP sessions; every request carries its own credentials.

## Users and passwords

For a quick start, users can be defined in memory:

```java
@Bean
UserDetailsService users(PasswordEncoder encoder) {
    return new InMemoryUserDetailsManager(
            User.withUsername("asha").password(encoder.encode("change-me")).roles("USER").build(),
            User.withUsername("admin").password(encoder.encode("change-me-too")).roles("USER", "ADMIN").build());
}

@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

In a real application, users come from your database (implement `UserDetailsService` with a repository) or, more often today, from an external identity provider (see [Authentication with JWT](info:jwt)).

**Never store plain passwords.** A `PasswordEncoder` hashes them with a slow, salted algorithm (bcrypt by default), so even a leaked database doesn't reveal them.

## Who is calling?

In a controller, get the current user with `@AuthenticationPrincipal` or a `Principal` parameter:

```java
@GetMapping("/api/me")
public Map<String, String> me(Principal principal) {
    return Map.of("name", principal.getName());
}
```

## Method security

Rules can also live on service methods:

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig { ... }

@Service
public class BookmarkService {
    @PreAuthorize("hasRole('ADMIN') or #ownerId == authentication.name")
    public void deleteAllFor(String ownerId) { ... }
}
```

Still check ownership in your business logic: "may this user edit **this** bookmark?" is easy to forget and one of the most common security bugs (often called broken object-level authorization).

## 401 vs 403

- **401 Unauthorized**: we don't know who you are (missing or invalid credentials).
- **403 Forbidden**: we know who you are, and you're not allowed to do this.

## Summary

- Adding Spring Security locks every endpoint by default.
- It works as a chain of filters in front of your controllers.
- Configure rules in a `SecurityFilterChain` bean: `permitAll`, `authenticated`, `hasRole`.
- Store passwords only as hashes, via a `PasswordEncoder`.
- Always check that the user may act on the specific object, not just the endpoint.
