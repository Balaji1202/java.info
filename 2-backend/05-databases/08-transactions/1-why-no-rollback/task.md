importance: 5

---

# Why doesn't it roll back?

This service should import a list of bookmarks all or nothing: if one URL is invalid, none of them should be saved. In testing, the bookmarks before the invalid one stay in the database. Why? How would you fix it?

```java
@Service
public class ImportService {
    private final BookmarkRepository repository;

    public ImportService(BookmarkRepository repository) {
        this.repository = repository;
    }

    public void importAll(List<CreateBookmarkRequest> requests) {
        saveAll(requests);
    }

    @Transactional
    public void saveAll(List<CreateBookmarkRequest> requests) {
        for (CreateBookmarkRequest r : requests) {
            if (!r.url().startsWith("http")) {
                throw new IllegalArgumentException("Invalid URL: " + r.url());
            }
            repository.save(new Bookmark(r.title(), r.url()));
        }
    }
}
```
