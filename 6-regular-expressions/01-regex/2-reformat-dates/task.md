importance: 4

---

# Reformat dates

A text contains dates written as day/month/year:

```
Invoice 1187 issued 15/03/2026, due 14/04/2026.
```

Write `static String toIsoDates(String text)` that rewrites every such date as year-month-day, ISO style, and leaves the rest of the text alone:

```
Invoice 1187 issued 2026-03-15, due 2026-04-14.
```

Use a single `replaceAll`. You don't need to check that the dates are valid.
