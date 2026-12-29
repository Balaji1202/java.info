importance: 5

---

# Batch inserts

You need to save 10 orders, with IDs 101 to 110, to a database that accepts at most 4 rows per insert.

Write a stream that prints one line per batch:

```
INSERT [101, 102, 103, 104]
INSERT [105, 106, 107, 108]
INSERT [109, 110]
```
