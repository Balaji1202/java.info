importance: 5

---

# What's printed?

```java
StringBuilder a = new StringBuilder("hi");
StringBuilder b = a;
b.append("!");
a = new StringBuilder("bye");
System.out.println(a + " " + b);
```

(`StringBuilder` is a class holding text that can be changed; `append` adds to it.)
