# Planning the project

You've learned the pieces one at a time. In this section we put them together and build a complete application from an empty folder to a deployed service: **Bookmarks**, an API where users save links, tag them and search them.

Every step links back to the article that explains it in depth, so this section also works as a review of Part 2. Type the code yourself rather than copying it; that's where the learning happens.

## What we're building

Features:

- users can **register** and **authenticate**,
- each user **saves bookmarks**: a title, a URL, optional notes and tags,
- users **list** their bookmarks, newest first, paged, optionally filtered by tag or by words in the title,
- users can **update** and **delete** their own bookmarks, and never see anyone else's,
- the same URL can't be saved twice by the same user,
- the service exposes **health checks**, is tested automatically, and runs in a container.

## The API

| Method | Path | Purpose | Success |
|---|---|---|---|
| `POST` | `/api/users` | register (public) | 201 |
| `GET` | `/api/me` | the current user | 200 |
| `GET` | `/api/bookmarks?tag=&q=&page=&size=` | list and search | 200 |
| `POST` | `/api/bookmarks` | create | 201 |
| `GET` | `/api/bookmarks/{id}` | get one | 200 |
| `PUT` | `/api/bookmarks/{id}` | update title, notes, tags | 200 |
| `DELETE` | `/api/bookmarks/{id}` | delete | 204 |

Errors use [ProblemDetail](info:error-handling-api): 400 for invalid input, 401 when not authenticated, 404 when a bookmark doesn't exist **or belongs to someone else** (so we don't reveal what other users have), 409 for duplicates.

## The data model

```
users                      bookmarks                         tags
─────────────              ─────────────────────             ──────────
id            PK  ◀──┐     id            PK                  id    PK
email         UNIQUE  └──  user_id       FK → users          name  UNIQUE
password_hash              title                                ▲
display_name               url           UNIQUE(user_id,url)    │
created_at                 notes                                │
                           created_at          bookmark_tags    │
                           updated_at          ─────────────    │
                           version             bookmark_id FK   │
                                               tag_id      FK ──┘
```

- A user has many bookmarks ([many-to-one](info:relationships) from bookmark to user).
- Bookmarks and tags are [many-to-many](info:relationships), through `bookmark_tags`.
- `version` gives us [optimistic locking](info:optimistic-locking).
- The unique constraint on `(user_id, url)` enforces "no duplicates" in the database itself.

## Technology choices

| Concern | Choice | Why |
|---|---|---|
| Language | Java 25 | current LTS |
| Framework | Spring Boot 4, Spring MVC | the mainstream choice; virtual threads for concurrency |
| Database | PostgreSQL | reliable, feature-rich, free |
| Data access | Spring Data JPA + Hibernate | CRUD-heavy domain |
| Schema | Flyway | versioned migrations |
| Security | Spring Security, HTTP Basic, BCrypt | simple to start; can move to [JWT](info:jwt) later |
| Tests | JUnit, Mockito, MockMvc, Testcontainers | unit, slice and integration tests |
| Packaging | Docker | runs the same everywhere |

## Project structure

We'll organize code **by feature** (see [Packages and imports](info:packages)):

```
src/main/java/com/example/bookmarks/
├── BookmarksApplication.java
├── user/          User, UserRepository, UserService, UserController, DTOs
├── bookmark/      Bookmark, Tag, repositories, BookmarkService, BookmarkController, DTOs
├── security/      SecurityConfig, AuthUser, user details lookup
└── common/        exception handler, shared exceptions, PagedResponse
src/main/resources/
├── application.properties
└── db/migration/  Flyway migrations
```

## The steps

1. [Setting up the project](info:project-setup): generate it, run PostgreSQL, write the first migration.
2. [Users and security](info:project-users): registration, authentication and consistent error responses.
3. [The bookmarks feature](info:project-core): entities, repositories, service and controller, with search and paging.
4. [Testing the application](info:project-tests): unit, web-layer and full integration tests.
5. [Shipping it](info:project-ship): container image, health checks, CI and production settings.

## Summary

- We're building a bookmarks API with users, tags, search, pagination and per-user data.
- The API, data model and structure are decided up front; each later article implements one slice.
