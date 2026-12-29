Override both `equals` and `hashCode`, using only the ISBN:

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Set<Book> library = new HashSet<>();
        library.add(new Book("978-0134685991", "Effective Java"));
        library.add(new Book("978-0134685991", "Effective Java (3rd edition)"));

        System.out.println(library.size());
        System.out.println(library.contains(new Book("978-0134685991", "?")));
    }
}

class Book {
    private final String isbn;
    private final String title;

    Book(String isbn, String title) {
        this.isbn = isbn;
        this.title = title;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Book other)) return false;
        return isbn.equals(other.isbn);
    }

    @Override
    public int hashCode() {
        return Objects.hash(isbn);
    }
}
```

Output:

```
1
true
```

- `equals` compares only `isbn`, because that's what makes two books "the same" here. The title is left out on purpose.
- `hashCode` uses the same field. With `equals` alone, the two books would usually get different hash codes, the set would look in the wrong place, and it would still hold 2 books.
- The second `add` returns `false`, and the set keeps the first book.

A record isn't the right fit here: `record Book(String isbn, String title)` would compare the titles too.
