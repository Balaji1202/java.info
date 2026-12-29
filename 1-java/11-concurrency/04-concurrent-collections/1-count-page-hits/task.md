importance: 4

---

# Count page hits from many threads

A web server logs which page each request asked for. Requests are handled by several threads at once.

Write a program that counts the hits per page using four worker threads. Each page visit should be one task submitted to an `ExecutorService`. Use this list as the input:

```java
List<String> pages = List.of(
        "/home", "/cart", "/home", "/checkout",
        "/home", "/cart", "/home", "/product/42");
```

Print the counts sorted by page, like this:

```
{/cart=2, /checkout=1, /home=4, /product/42=1}
```
