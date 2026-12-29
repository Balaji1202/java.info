importance: 5

---

# Error report

An application writes a log file where each line starts with a level:

```
2026-03-15 09:30:01 INFO  Server started
2026-03-15 09:31:12 ERROR Payment service timed out
2026-03-15 09:31:40 WARN  Slow query: 2.3 s
2026-03-15 09:32:05 ERROR Order 1187 could not be saved
```

Write `static long extractErrors(Path log, Path report)` that writes only the `ERROR` lines to `report` and returns how many there were. The log can be several gigabytes, so don't read it into memory all at once.
