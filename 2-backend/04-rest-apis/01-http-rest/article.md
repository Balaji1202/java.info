# HTTP and REST basics

Backend services talk to browsers, mobile apps and other services over **HTTP**. Most of them follow a style called **REST**. Before writing controllers, let's get the vocabulary straight.

## An HTTP request

A client sends a request with:

- a **method** (also called verb): what to do,
- a **path**: which resource,
- **headers**: extra information, such as the content type or credentials,
- optionally a **body**, usually JSON.

```
POST /api/bookmarks HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...

{"title": "Spring docs", "url": "https://spring.io"}
```

## An HTTP response

The server replies with a **status code**, headers, and usually a body:

```
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/bookmarks/42

{"id": 42, "title": "Spring docs", "url": "https://spring.io", "createdAt": "2026-03-15T09:30:00Z"}
```

## REST in a nutshell

REST organizes an API around **resources** (bookmarks, users, orders), each with a URL, and uses HTTP methods for the operations:

| Method | Path | Meaning | Success status |
|---|---|---|---|
| `GET` | `/api/bookmarks` | list bookmarks | 200 OK |
| `GET` | `/api/bookmarks/42` | get one bookmark | 200 OK |
| `POST` | `/api/bookmarks` | create a bookmark | 201 Created |
| `PUT` | `/api/bookmarks/42` | replace bookmark 42 | 200 OK |
| `PATCH` | `/api/bookmarks/42` | change some fields | 200 OK |
| `DELETE` | `/api/bookmarks/42` | delete bookmark 42 | 204 No Content |

Conventions:

- Use **nouns** in paths, plural: `/bookmarks`, not `/getBookmarks`.
- Nest for relationships: `/users/7/bookmarks`.
- Use **query parameters** for filtering, sorting and paging: `/bookmarks?tag=java&sort=createdAt,desc&page=0&size=20`.
- `GET` must not change anything. `PUT` and `DELETE` should be **idempotent**: doing them twice has the same effect as once.

## Status codes

| Range | Meaning | Common codes |
|---|---|---|
| 2xx | success | 200 OK, 201 Created, 204 No Content |
| 3xx | redirection | 301, 302, 304 Not Modified |
| 4xx | **client** error: the request was wrong | 400 Bad Request, 401 Unauthorized (not logged in), 403 Forbidden (not allowed), 404 Not Found, 409 Conflict, 422 Unprocessable Content |
| 5xx | **server** error: our fault | 500 Internal Server Error, 503 Service Unavailable |

Returning accurate codes matters: clients make decisions based on them, and monitoring counts 5xx errors as outages.

## JSON

Request and response bodies are usually **JSON**:

```json
{
  "id": 42,
  "title": "Spring docs",
  "tags": ["java", "spring"],
  "archived": false,
  "owner": { "id": 7, "name": "Asha" }
}
```

In Spring Boot, the **Jackson** library converts between JSON and Java objects automatically.

## Trying APIs

You'll want a way to send requests while developing:

- **curl** on the command line: `curl -X POST localhost:8080/api/bookmarks -H 'Content-Type: application/json' -d '{"title":"x","url":"https://x.io"}'`
- **HTTP client files** in IntelliJ: write requests in a `.http` file and run them with a click.
- GUI tools such as **Postman**, **Insomnia** or **Bruno**.

## Summary

- HTTP requests have a method, path, headers and optional body; responses have a status code.
- REST models resources as URLs and uses GET, POST, PUT, PATCH and DELETE for operations.
- Status codes: 2xx success, 4xx client mistakes, 5xx server failures.
- JSON is the usual body format; Jackson handles it in Spring.
