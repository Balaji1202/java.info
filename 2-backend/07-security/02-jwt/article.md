# Authentication with JWT

Many APIs don't handle logins themselves. Users sign in with an **identity provider** (Keycloak, Auth0, Okta, Google, AWS Cognito…), which issues a signed **access token**. The client sends the token with every request, and the API verifies it. The most common token format is **JWT**.

## What a JWT is

A **JSON Web Token** has three Base64URL-encoded parts separated by dots: `header.payload.signature`.

```
eyJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczovL2xvZ2luLmV4YW1wbGUuY29tIiwic3ViIjoiYXNoYSIsInNjb3BlIjoiYm9va21hcmtzOnJlYWQgYm9va21hcmtzOndyaXRlIiwiZXhwIjoxNzk5OTk5OTk5fQ.Sig...
```

Decoded, the payload contains **claims**:

```json
{
  "iss": "https://login.example.com",
  "sub": "asha",
  "scope": "bookmarks:read bookmarks:write",
  "exp": 1799999999
}
```

- `iss`: who issued it; `sub`: who it's about; `exp`: when it expires; plus scopes or roles.
- The **signature** proves the identity provider created it and nobody changed it. The API checks it with the provider's public key, so it doesn't need to call the provider on every request.
- The payload is **readable by anyone**; it's signed, not encrypted. Never put secrets in it.

## A resource server in Spring Boot

An API that accepts tokens is called a **resource server** in OAuth 2 terms. Add the starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

(In Spring Boot 3 it was called `spring-boot-starter-oauth2-resource-server`.)

Tell it who issues your tokens:

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://login.example.com/realms/bookmarks
```

Boot fetches the provider's public keys from that address. Then configure the filter chain:

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(HttpMethod.GET, "/api/bookmarks/**").hasAuthority("SCOPE_bookmarks:read")
            .requestMatchers("/api/bookmarks/**").hasAuthority("SCOPE_bookmarks:write")
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable());
    return http.build();
}
```

Every request must now include `Authorization: Bearer <token>`. Spring checks the signature, issuer and expiry; scopes become authorities named `SCOPE_...`.

Read the caller's identity in a controller:

```java
@GetMapping("/api/me")
public Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
    return Map.of("user", jwt.getSubject(), "scopes", jwt.getClaimAsString("scope"));
}
```

## Don't build your own

It's tempting to issue JWTs yourself with a library and a secret key. Doing it securely (key rotation, refresh tokens, revocation, password resets, multi-factor login) is a lot of work and easy to get wrong. Prefer an identity provider, and let your API only verify tokens. For local development, **Keycloak** in Docker is a popular free option.

## Tokens in browsers

Single-page apps handle tokens differently from mobile apps and server-to-server calls. A common, safer pattern for browser apps is a **backend-for-frontend**: the browser holds only a secure session cookie, and a small server component holds the tokens. Look into this before storing tokens in `localStorage`.

## Summary

- A JWT is a signed token with claims like `sub`, `exp` and scopes; it's readable, not secret.
- Your API is a resource server: it verifies tokens using the issuer's public keys.
- Add the OAuth2 resource server starter, set `issuer-uri`, and enable `oauth2ResourceServer(...jwt...)`.
- Use an identity provider rather than building token issuing yourself.
