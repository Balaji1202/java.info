# JSON with Jackson

JSON is the standard format for web APIs, configuration and data exchange. Java doesn't have JSON support built into the language; the de facto standard library is **Jackson**. Spring Boot uses it automatically for every `@RequestBody` and response, so most of the time you never call it yourself. This article shows how to use it directly and how to control the JSON it produces.

## Versions

Spring Boot 4 uses **Jackson 3**, whose packages start with `tools.jackson` (for example `tools.jackson.databind.json.JsonMapper`). Spring Boot 3 and many existing projects use **Jackson 2**, with packages under `com.fasterxml.jackson`. The annotations, such as `@JsonProperty`, kept their `com.fasterxml.jackson.annotation` package in both. The concepts are the same.

## Objects to JSON and back

```java
import tools.jackson.databind.json.JsonMapper;

record Book(String title, int year, List<String> authors) { }

JsonMapper mapper = JsonMapper.builder().build();

String json = mapper.writeValueAsString(new Book("Effective Java", 2018, List.of("Joshua Bloch")));
// {"title":"Effective Java","year":2018,"authors":["Joshua Bloch"]}

Book book = mapper.readValue(json, Book.class);
```

If the JSON doesn't fit the class, these methods throw a `JacksonException`. In Jackson 3 it's unchecked; in Jackson 2 the methods throw the checked `JsonProcessingException` (or `IOException`), so older code wraps them in `try`/`catch`.

In Spring, don't create your own mapper: inject the one Boot configured, so your settings apply everywhere (`JsonMapper` in Boot 4, `ObjectMapper` in Boot 3).

Jackson maps JSON fields to record components or to getters and setters by name.

## Lists and generic types

Generic type arguments are checked by the compiler and then thrown away: at run time a `List<Book>` is just a `List`. This is called **type erasure** (the deep dive [Type erasure](info:type-erasure) has the details). So `List<Book>.class` doesn't exist, and Jackson can't learn the element type from the class alone. Use a `TypeReference`, an empty anonymous subclass (the `{ }`) that records the full type where Jackson can read it:

```java
List<Book> books = mapper.readValue(jsonArray, new TypeReference<List<Book>>() { });
```

## Working without classes

For quick inspection of arbitrary JSON, read it as a tree:

```java
JsonNode root = mapper.readTree(json);
String title = root.get("title").asString();
int year = root.path("year").asInt();
```

## Controlling the output with annotations

```java
public record UserResponse(
        @JsonProperty("user_id") Long id,              // rename the field in JSON
        String name,
        @JsonIgnore String internalNote,               // leave it out
        @JsonInclude(JsonInclude.Include.NON_NULL) String nickname   // omit when null
) { }
```

| Annotation | Effect |
|---|---|
| `@JsonProperty("x")` | use a different name in JSON |
| `@JsonIgnore` | skip the field |
| `@JsonInclude(NON_NULL)` | omit null values |
| `@JsonFormat(pattern = "...")` | format dates as a pattern |
| `@JsonIgnoreProperties(ignoreUnknown = true)` | don't fail on unknown fields when reading |

Often, though, the better solution is a dedicated DTO with exactly the fields you want, rather than annotating an existing class heavily.

## Global settings in Spring Boot

```properties
# snake_case for all field names
spring.jackson.property-naming-strategy=SNAKE_CASE
# omit null fields everywhere
spring.jackson.default-property-inclusion=non_null
```

## Dates

`java.time` types are supported out of the box, and written as ISO-8601 strings like `"2026-03-15T09:30:00Z"` and `"2026-03-15"`. That's the format most APIs expect. Keep it unless a client needs something else.

## Unknown fields

Data from other services may gain new fields at any time, so your code should tolerate fields it doesn't know about. Jackson 3 ignores unknown fields by default, and so does the mapper Spring Boot configures. A plain Jackson 2 `ObjectMapper` fails instead (`UnrecognizedPropertyException`); there, add `@JsonIgnoreProperties(ignoreUnknown = true)` or turn off `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES`.

Missing fields are the opposite case. They become `null`, except that Jackson 3 refuses to put `null` into a primitive such as `int` and throws an exception. Use a wrapper type like `Integer` for fields that may be absent.

## Summary

- Jackson converts between JSON and Java objects; Spring Boot uses it automatically.
- Boot 4 uses Jackson 3 (`tools.jackson`); Boot 3 uses Jackson 2 (`com.fasterxml.jackson`).
- `writeValueAsString` and `readValue` convert; use `TypeReference` for generic types and `readTree` for ad-hoc JSON.
- Annotations rename, skip and format fields; global settings go in `spring.jackson.*`.
