importance: 5

---

# Days until the next birthday

Write `static long daysUntilBirthday(LocalDate birthDate, LocalDate today)` that returns how many days are left until the person's next birthday. If the birthday is today, return 0.

Pass `today` as a parameter instead of calling `LocalDate.now()`, so the results are easy to check:

```java
LocalDate today = LocalDate.of(2026, 3, 15);
daysUntilBirthday(LocalDate.of(1995, 8, 15), today)   // 153
daysUntilBirthday(LocalDate.of(1990, 3, 15), today)   // 0
daysUntilBirthday(LocalDate.of(2001, 1, 10), today)   // 301
```
