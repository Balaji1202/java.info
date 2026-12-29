# Users and security

Before users can save bookmarks, they need accounts. In this step we add registration, authentication with passwords stored as hashes, the "current user" endpoint, and one place that turns exceptions into consistent error responses.

## Shared pieces first

Two exceptions express what the service layer means, without knowing about HTTP ([Custom exceptions](info:custom-exceptions)). In `common/`:

```java
package com.example.bookmarks.common;

public class NotFoundException extends RuntimeException {
    public NotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.example.bookmarks.common;

public class ConflictException extends RuntimeException {
    public ConflictException(String message) {
        super(message);
    }
}
```

The exception handler maps them, and a few others, to [ProblemDetail](info:error-handling-api) responses. It extends Spring's `ResponseEntityExceptionHandler`, so Spring's own errors (malformed JSON, missing parameters, wrong HTTP method) use the same format. We override validation errors to list each invalid field:

```java
package com.example.bookmarks.common;

import java.util.LinkedHashMap;
import java.util.Map;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail notFound(NotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(ConflictException.class)
    public ProblemDetail conflict(ConflictException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }

    @ExceptionHandler(ObjectOptimisticLockingFailureException.class)
    public ProblemDetail concurrentUpdate(ObjectOptimisticLockingFailureException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT,
                "This item was changed by someone else. Reload it and try again.");
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ProblemDetail constraintViolation(DataIntegrityViolationException e) {
        log.warn("Constraint violation: {}", e.getMostSpecificCause().getMessage());
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "This conflicts with existing data.");
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(err -> errors.putIfAbsent(err.getField(), err.getDefaultMessage()));
        ProblemDetail problem = ex.getBody();
        problem.setProperty("errors", errors);
        return handleExceptionInternal(ex, problem, headers, status, request);
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail unexpected(Exception e) {
        log.error("Unhandled error", e);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong.");
    }
}
```

Note the two extra conflict handlers:

- `DataIntegrityViolationException` catches the rare race where two requests insert the same email at the same moment: our check passes for both, but the **unique constraint** in the database rejects the second. The database is the final safety net.
- `ObjectOptimisticLockingFailureException` is for concurrent edits, which we'll meet with bookmarks.

## The user entity and repository

In `user/` ([Entities and mapping](info:entities)):

```java
package com.example.bookmarks.user;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.time.Instant;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    @Column(name = "display_name", nullable = false, length = 100)
    private String displayName;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    protected User() { }

    public User(String email, String passwordHash, String displayName) {
        this.email = email;
        this.passwordHash = passwordHash;
        this.displayName = displayName;
        this.createdAt = Instant.now();
    }

    public Long getId() { return id; }
    public String getEmail() { return email; }
    public String getPasswordHash() { return passwordHash; }
    public String getDisplayName() { return displayName; }
    public Instant getCreatedAt() { return createdAt; }
}
```

```java
package com.example.bookmarks.user;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

## Registration

The request and response DTOs ([Request and response DTOs](info:dtos), [Validation](info:validation)):

```java
package com.example.bookmarks.user;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record RegisterRequest(
        @NotBlank @Email @Size(max = 255) String email,
        @NotBlank @Size(min = 8, max = 100) String password,
        @NotBlank @Size(max = 100) String displayName) {
}
```

```java
package com.example.bookmarks.user;

import java.time.Instant;

public record UserResponse(Long id, String email, String displayName, Instant createdAt) {

    public static UserResponse from(User user) {
        return new UserResponse(user.getId(), user.getEmail(), user.getDisplayName(), user.getCreatedAt());
    }
}
```

The response never contains the password hash.

The service normalizes the email, rejects duplicates and hashes the password:

```java
package com.example.bookmarks.user;

import com.example.bookmarks.common.ConflictException;
import com.example.bookmarks.common.NotFoundException;
import java.util.Locale;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class UserService {

    private final UserRepository users;
    private final PasswordEncoder passwordEncoder;

    public UserService(UserRepository users, PasswordEncoder passwordEncoder) {
        this.users = users;
        this.passwordEncoder = passwordEncoder;
    }

    @Transactional
    public UserResponse register(RegisterRequest request) {
        String email = request.email().strip().toLowerCase(Locale.ROOT);
        if (users.existsByEmail(email)) {
            throw new ConflictException("An account with this email already exists");
        }
        User user = new User(email, passwordEncoder.encode(request.password()), request.displayName().strip());
        return UserResponse.from(users.save(user));
    }

    @Transactional(readOnly = true)
    public UserResponse get(long id) {
        return users.findById(id)
                .map(UserResponse::from)
                .orElseThrow(() -> new NotFoundException("User " + id + " not found"));
    }
}
```

## Spring Security

Now the security setup, in `security/`. First, how Spring Security should see our users. `AuthUser` is the authenticated principal; it carries our database `id`, so controllers don't need to look the user up again:

```java
package com.example.bookmarks.security;

import java.util.Collection;
import java.util.List;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

/** The authenticated user, as Spring Security sees it. Carries our database id. */
public record AuthUser(long id, String email, String passwordHash) implements UserDetails {

    @Override
    public String getUsername() {
        return email;
    }

    @Override
    public String getPassword() {
        return passwordHash;
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_USER"));
    }
}
```

Spring Security asks a `UserDetailsService` to load users by name during login. Ours reads the database:

```java
package com.example.bookmarks.security;

import com.example.bookmarks.user.UserRepository;
import java.util.Locale;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

@Service
public class DatabaseUserDetailsService implements UserDetailsService {

    private final UserRepository users;

    public DatabaseUserDetailsService(UserRepository users) {
        this.users = users;
    }

    @Override
    public UserDetails loadUserByUsername(String email) {
        return users.findByEmail(email.strip().toLowerCase(Locale.ROOT))
                .map(u -> new AuthUser(u.getId(), u.getEmail(), u.getPasswordHash()))
                .orElseThrow(() -> new UsernameNotFoundException("No user with this email"));
    }
}
```

And the filter chain ([Spring Security basics](info:spring-security)):

```java
package com.example.bookmarks.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.POST, "/api/users").permitAll()
                .requestMatchers("/actuator/health/**", "/error").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

- Registration and health checks are public; everything else requires authentication.
- **HTTP Basic** sends the email and password with each request, which is simple to start with and easy to test with curl. It must only ever be used over HTTPS.
- The `PasswordEncoder` hashes with bcrypt. Because Spring Boot finds our `UserDetailsService` and `PasswordEncoder` beans, it wires them into HTTP Basic authentication automatically.

```smart header="A deliberate simplification"
bcrypt is intentionally slow, so checking a password on every request costs real CPU time. Real applications authenticate once and then use a session or a token. The usual next step is an identity provider issuing JWTs, which only changes `SecurityConfig` (see [Authentication with JWT](info:jwt)). Everything else in the project stays the same.
```

## The controller

```java
package com.example.bookmarks.user;

import com.example.bookmarks.security.AuthUser;
import jakarta.validation.Valid;
import java.net.URI;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class UserController {

    private final UserService users;

    public UserController(UserService users) {
        this.users = users;
    }

    @PostMapping("/api/users")
    public ResponseEntity<UserResponse> register(@Valid @RequestBody RegisterRequest request) {
        UserResponse created = users.register(request);
        return ResponseEntity.created(URI.create("/api/me")).body(created);
    }

    @GetMapping("/api/me")
    public UserResponse me(@AuthenticationPrincipal AuthUser user) {
        return users.get(user.id());
    }
}
```

`@AuthenticationPrincipal` injects the logged-in `AuthUser`.

## Try it

Run the application, then:

```bash
# register
curl -i -X POST localhost:8080/api/users \
  -H 'Content-Type: application/json' \
  -d '{"email":"asha@example.com","password":"correct-horse","displayName":"Asha"}'
# HTTP/1.1 201
# {"id":1,"email":"asha@example.com","displayName":"Asha","createdAt":"..."}

# who am I?
curl -u asha@example.com:correct-horse localhost:8080/api/me
# {"id":1,"email":"asha@example.com","displayName":"Asha","createdAt":"..."}

# wrong password
curl -i -u asha@example.com:wrong localhost:8080/api/me
# HTTP/1.1 401

# invalid input
curl -X POST localhost:8080/api/users -H 'Content-Type: application/json' \
  -d '{"email":"nope","password":"short","displayName":""}'
# {"status":400,"title":"Bad Request","detail":"Invalid request content.",
#  "errors":{"email":"must be a well-formed email address","password":"size must be between 8 and 100", ...}}
```

`/actuator/health` now answers too. Commit:

```bash
git add . && git commit -m "Users, registration and authentication"
```

## Summary

- `NotFoundException` and `ConflictException` express failures; one `@RestControllerAdvice` maps them to ProblemDetail responses.
- Registration normalizes emails, rejects duplicates, and stores only bcrypt hashes.
- A `UserDetailsService` loads users for Spring Security; `AuthUser` carries the user's id into controllers.
- HTTP Basic keeps this step simple; swapping in JWT later only touches the security configuration.
