# CORS

If a web page from `https://app.example.com` calls your API at `https://api.example.com`, the browser blocks the response unless the API explicitly allows it. This is **CORS** (Cross-Origin Resource Sharing). It's a common surprise when a frontend first talks to a new backend.

## Why browsers block it

An **origin** is the scheme, host and port of a page: `https://app.example.com`. Browsers enforce the **same-origin policy**: a page's scripts can't read responses from other origins. Otherwise, any website you visit could read your bank's API using your logged-in cookies.

CORS is how a server says "these other origins may call me". It's enforced **by the browser**. Tools like curl and Postman, and other servers, ignore it, which is why an API can work in Postman but fail from a web page.

The error appears in the browser console, something like:

```
Access to fetch at 'http://localhost:8080/api/bookmarks' from origin 'http://localhost:5173'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present.
```

## Preflight requests

For anything beyond simple requests (for example, with a JSON body or an `Authorization` header), the browser first sends an `OPTIONS` **preflight** request asking permission. Your server must answer with headers like:

```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
```

Only then does the browser send the real request.

## Configuring CORS in Spring

With Spring Security, configure CORS in the filter chain, so preflight requests are answered before authentication:

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.cors(Customizer.withDefaults());
    // ... other configuration
    return http.build();
}

@Bean
CorsConfigurationSource corsConfigurationSource(@Value("${app.cors.allowed-origins}") List<String> origins) {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(origins);
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setMaxAge(3600L);   // browsers may cache the preflight answer for an hour

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

```properties
app.cors.allowed-origins=http://localhost:5173,https://app.example.com
```

Without Spring Security, `@CrossOrigin(origins = "http://localhost:5173")` on a controller, or a `WebMvcConfigurer`, does the same.

## Rules of thumb

- List exact origins. Avoid `*` for APIs that use credentials; browsers reject `*` together with cookies anyway.
- Keep the list in configuration, so each environment can differ.
- During local development, a frontend dev-server **proxy** (for example in Vite) avoids CORS entirely by serving the API from the same origin.

## Summary

- Browsers block cross-origin responses unless the server allows the origin: that's CORS.
- Non-browser clients ignore CORS, so "works in Postman" doesn't mean the browser will work.
- Configure allowed origins, methods and headers; with Spring Security, enable `http.cors(...)`.
- List exact origins per environment.
