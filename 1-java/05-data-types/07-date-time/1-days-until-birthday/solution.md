```java
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

public class Main {
    static long daysUntilBirthday(LocalDate birthDate, LocalDate today) {
        LocalDate next = birthDate.withYear(today.getYear());
        if (next.isBefore(today)) {
            next = next.plusYears(1);
        }
        return ChronoUnit.DAYS.between(today, next);
    }

    public static void main(String[] args) {
        LocalDate today = LocalDate.of(2026, 3, 15);
        System.out.println(daysUntilBirthday(LocalDate.of(1995, 8, 15), today));
        System.out.println(daysUntilBirthday(LocalDate.of(1990, 3, 15), today));
        System.out.println(daysUntilBirthday(LocalDate.of(2001, 1, 10), today));
    }
}
```

Output:

```
153
0
301
```

- `withYear` moves the birthday into the current year. Like every `java.time` method, it returns a new date.
- If that date has already passed this year, the next birthday is a year later.
- `ChronoUnit.DAYS.between` counts the days, taking month lengths and leap years into account.

For someone born on 29 February, `withYear` picks 28 February in years that aren't leap years, which is a sensible answer.

Taking `today` as a parameter is a useful habit: code that calls `now()` inside gives a different answer every day, which makes it hard to test.
