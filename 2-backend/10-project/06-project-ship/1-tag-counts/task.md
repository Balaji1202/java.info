importance: 5

---

# Tag counts

Add `GET /api/tags`, returning the current user's tags with how many bookmarks use each, most used first:

```json
[{"name": "java", "count": 12}, {"name": "spring", "count": 7}]
```

Do it with a single query.
