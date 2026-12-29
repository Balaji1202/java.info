importance: 3

---

# Describe any record

Write a method `static String describe(Object obj)` that uses reflection to list a record's components and their values, for **any** record type. For an object that isn't a record, it should say so.

```java
record Order(long id, String customer, double total) { }
record Point(int x, int y) { }

System.out.println(describe(new Order(7, "Asha", 249.5)));
System.out.println(describe(new Point(3, 4)));
System.out.println(describe("hello"));
```

should print:

```
Order:
  id = 7
  customer = Asha
  total = 249.5
Point:
  x = 3
  y = 4
String (not a record)
```

Hint: look at `Class.isRecord()` and `Class.getRecordComponents()`.
