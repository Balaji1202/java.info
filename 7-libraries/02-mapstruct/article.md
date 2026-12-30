deep: true

---

# MapStruct

This is a deep dive: it builds on [Request and response DTOs](info:dtos). You can skip it and continue with [Keep learning](info:keep-learning).

As an application grows, you write a lot of code that copies fields from entities to DTOs and back. **MapStruct** generates that mapping code at compile time from an interface you declare.

## Setup

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>${mapstruct.version}</version>
</dependency>
```

MapStruct also needs its annotation processor configured in the Maven compiler plugin (`mapstruct-processor`); its documentation has the exact snippet. Set `mapstruct.version` in `<properties>` to the latest release.

## A mapper

```java
@Mapper(componentModel = "spring")
public interface BookmarkMapper {

    BookmarkResponse toResponse(Bookmark bookmark);

    List<BookmarkResponse> toResponses(List<Bookmark> bookmarks);

    @Mapping(target = "ownerEmail", source = "owner.email")
    BookmarkDetails toDetails(Bookmark bookmark);
}
```

At compile time, MapStruct writes a `BookmarkMapperImpl` class with plain Java getter and constructor calls. `componentModel = "spring"` makes it a Spring bean, so you inject it like any other:

```java
@Service
public class BookmarkService {
    private final BookmarkRepository repository;
    private final BookmarkMapper mapper;

    public BookmarkService(BookmarkRepository repository, BookmarkMapper mapper) {
        this.repository = repository;
        this.mapper = mapper;
    }

    @Transactional(readOnly = true)
    public List<BookmarkResponse> list() {
        return mapper.toResponses(repository.findAll());
    }
}
```

- Fields with the same name are mapped automatically; records are supported.
- `@Mapping` handles different names and nested sources like `owner.email`.
- If a target field has no source, MapStruct warns at compile time, so you don't silently forget fields.

## Hand-written or generated?

Hand-written mapping, like a static `from` method on a record (see [Request and response DTOs](info:dtos)), is explicit and needs no setup. It's ideal for small projects and a handful of DTOs. MapStruct pays off with many DTOs and larger objects. Unlike reflection-based mappers, the generated code is plain Java: fast, debuggable, and checked by the compiler.

## Summary

- MapStruct generates mapping code from a `@Mapper` interface at compile time.
- `componentModel = "spring"` makes the mapper an injectable bean.
- Use `@Mapping` for renamed or nested fields; unmapped targets produce warnings.
- Hand-written `from` methods are fine for small projects.
