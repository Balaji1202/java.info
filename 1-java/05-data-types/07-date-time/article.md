# Date and time

Dates and times are surprisingly tricky: time zones, daylight saving, months of different lengths, leap years. Java's `java.time` package (Java 8+) handles all of it with clear, immutable classes.

```warn header="Avoid the old classes"
Older code uses `java.util.Date`, `Calendar` and `SimpleDateFormat`. They're confusing, mutable and not thread-safe. Use `java.time` for everything new.
```

## The main classes

| Class | Represents | Example |
|---|---|---|
| `LocalDate` | a date without a time or zone | 2026-03-15 |
| `LocalTime` | a time of day | 14:30 |
| `LocalDateTime` | date and time, no zone | 2026-03-15T14:30 |
| `ZonedDateTime` | date and time in a specific time zone | 2026-03-15T14:30+05:30[Asia/Kolkata] |
| `Instant` | an exact moment on the global timeline, in UTC | 2026-03-15T09:00:00Z |
| `Duration` | an amount of time in seconds/nanoseconds | PT2H30M |
| `Period` | an amount of time in years/months/days | P1Y2M |

"Local" means "as written on a calendar or clock", without saying where in the world.

## Creating values

```java
import java.time.*;

LocalDate today = LocalDate.now();
LocalDate birthday = LocalDate.of(1995, 8, 15);
LocalTime lunch = LocalTime.of(13, 0);
LocalDateTime meeting = LocalDateTime.of(2026, 3, 15, 14, 30);
Instant now = Instant.now();

LocalDate parsed = LocalDate.parse("2026-03-15");     // ISO format
```

Months are numbered 1–12 (unlike some older APIs that started at 0). There's also an enum: `Month.AUGUST`.

## Reading parts

```java
birthday.getYear()          // 1995
birthday.getMonth()         // AUGUST
birthday.getMonthValue()    // 8
birthday.getDayOfMonth()    // 15
birthday.getDayOfWeek()     // TUESDAY
birthday.isLeapYear()       // false
```

## Doing arithmetic

All `java.time` objects are immutable. Methods return new values:

```java
LocalDate due = today.plusDays(30);
LocalDate lastMonth = today.minusMonths(1);
LocalDateTime later = meeting.plusHours(2).plusMinutes(15);

today.isBefore(due)                 // true
today.isAfter(due)                  // false
today.equals(LocalDate.now())       // true
```

Month arithmetic is smart: `LocalDate.of(2026, 1, 31).plusMonths(1)` gives `2026-02-28`.

## Measuring differences

```java
// Calendar-based: years, months, days
Period age = Period.between(birthday, today);
System.out.println(age.getYears() + " years");

// Count a single unit (ChronoUnit is in java.time.temporal)
long days = ChronoUnit.DAYS.between(today, due);   // 30

// Time-based: hours, minutes, seconds
Duration d = Duration.between(start, end);         // start, end are Instants or LocalDateTimes
System.out.println(d.toMinutes() + " minutes");
```

## Time zones

The same moment has different local times around the world:

```java
Instant moment = Instant.now();
ZonedDateTime india = moment.atZone(ZoneId.of("Asia/Kolkata"));
ZonedDateTime london = moment.atZone(ZoneId.of("Europe/London"));
```

Rule of thumb for applications:

- **Store and transmit moments as `Instant`** (UTC). Timestamps in databases and APIs should be unambiguous.
- **Convert to a `ZonedDateTime` only when showing** the time to a person, in their zone.
- Use `LocalDate` for things that really are zone-free, like a birthday or a holiday.

## Formatting and parsing

```java
import java.time.format.DateTimeFormatter;

DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd MMM yyyy");
String s = birthday.format(fmt);                    // "15 Aug 1995"
LocalDate back = LocalDate.parse("15 Aug 1995", fmt);

DateTimeFormatter withTime = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
meeting.format(withTime);                           // "15/03/2026 14:30"
```

Month and day names like `Aug` follow your computer's language settings, so on a German system `MMM` gives `Aug.`. To get the same result everywhere, pass a locale: `DateTimeFormatter.ofPattern("dd MMM yyyy", Locale.ENGLISH)`.

Common pattern letters: `yyyy` year, `MM` month number, `MMM` short month name, `dd` day, `HH` hour (0–23), `mm` minutes, `ss` seconds.

```warn
`MM` is month and `mm` is minutes. Mixing them up is a classic bug.
```

`toString()` of all these classes produces ISO-8601 format (`2026-03-15T14:30`), which is what JSON APIs usually use.

## Summary

- Use `java.time`: `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `Instant`.
- Everything is immutable: `plusDays` returns a new value.
- `Period` and `ChronoUnit` measure date differences; `Duration` measures time.
- Store moments as `Instant` (UTC); convert to a zone for display.
- Format with `DateTimeFormatter.ofPattern(...)`.
