# API documentation with OpenAPI

Other developers, including frontend and mobile teams and other services, need to know what your API offers: which endpoints exist, what to send, and what comes back. **OpenAPI** (formerly Swagger) is the standard format for describing REST APIs, and Spring Boot can generate it from your code.

## Generating the description

Add **springdoc-openapi**, the community library that integrates OpenAPI with Spring:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>${springdoc.version}</version>
</dependency>
```

Set `springdoc.version` in `<properties>` to the release that matches your Spring Boot version (springdoc's README has a compatibility table; Spring Boot 4 needs springdoc 3.x).

Start the app, and two things appear:

- `http://localhost:8080/v3/api-docs`: the OpenAPI description as JSON (add `.yaml` for YAML).
- `http://localhost:8080/swagger-ui.html`: an interactive page where you can browse every endpoint and try requests.

Springdoc builds the description by reading your controllers: paths, HTTP methods, parameters, request and response DTOs, and validation annotations like `@NotBlank` and `@Size`.

## Adding detail

The generated description is useful as is. Annotations make it clearer:

```java
@RestController
@RequestMapping("/api/bookmarks")
@Tag(name = "Bookmarks", description = "Save and organize links")
public class BookmarkController {

    @Operation(summary = "Get one bookmark")
    @ApiResponse(responseCode = "200", description = "Found")
    @ApiResponse(responseCode = "404", description = "No bookmark with this id")
    @GetMapping("/{id}")
    public BookmarkResponse get(@Parameter(description = "Bookmark id") @PathVariable long id) {
        return service.get(id);
    }
}

public record CreateBookmarkRequest(
        @Schema(description = "Shown in lists", example = "Spring docs") @NotBlank String title,
        @Schema(example = "https://spring.io") @NotBlank String url) { }
```

Keep annotations light: good names and DTOs already document most of the API.

## Global information

```java
@Bean
OpenAPI apiInfo() {
    return new OpenAPI().info(new Info()
            .title("Bookmarks API")
            .version("1.0")
            .description("Save, tag and search links."));
}
```

If the API uses JWT, declare a security scheme so Swagger UI shows an **Authorize** button:

```java
@SecurityScheme(name = "bearer", type = SecuritySchemeType.HTTP, scheme = "bearer", bearerFormat = "JWT")
```

## Using the description

The OpenAPI document is more than documentation:

- **Client generation**: tools like OpenAPI Generator create typed clients in TypeScript, Kotlin, Swift and other languages, so frontend developers don't hand-write fetch calls.
- **Contract review**: commit the generated `openapi.yaml` and review API changes in pull requests.
- **Breaking change checks**: tools can compare two versions and flag incompatible changes in CI.

## In production

Swagger UI is handy in development and staging. In production, consider disabling it, or protect it:

```properties
springdoc.swagger-ui.enabled=false
springdoc.api-docs.enabled=false
```

## Summary

- OpenAPI is the standard description format for REST APIs.
- springdoc-openapi generates it from your controllers; Swagger UI lets people explore and try the API.
- Use `@Tag`, `@Operation`, `@ApiResponse` and `@Schema` sparingly to add detail.
- Generate clients from the description, and review it like code.
