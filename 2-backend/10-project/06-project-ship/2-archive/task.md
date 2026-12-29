importance: 4

---

# Archiving

Users want to archive bookmarks instead of deleting them.

- `POST /api/bookmarks/{id}/archive` archives a bookmark; `POST /api/bookmarks/{id}/unarchive` restores it.
- `GET /api/bookmarks` hides archived bookmarks by default; `?archived=true` shows only archived ones.

Remember that the schema is owned by Flyway.
