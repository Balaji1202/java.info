importance: 5

---

# Books by ISBN

Two `Book` objects describe the same book when they have the same ISBN, even if the titles are written differently.

```java
class Book {
    private final String isbn;
    private final String title;

    Book(String isbn, String title) {
        this.isbn = isbn;
        this.title = title;
    }
}

Set<Book> library = new HashSet<>();
library.add(new Book("978-0134685991", "Effective Java"));
library.add(new Book("978-0134685991", "Effective Java (3rd edition)"));
System.out.println(library.size());                                   // 2, should be 1
System.out.println(library.contains(new Book("978-0134685991", "?"))); // false, should be true
```

Add what's missing to `Book` so the set treats books with the same ISBN as equal.
