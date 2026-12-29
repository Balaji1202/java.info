Other beans call `importAll`, which has no `@Transactional`. It then calls `saveAll` on `this`, the real object, so the call never passes through Spring's proxy and `@Transactional` on `saveAll` has no effect.

Without a surrounding transaction, each `repository.save(...)` runs in its own short transaction (Spring Data's methods are transactional on their own) and commits immediately. When the exception is thrown, the earlier bookmarks are already committed.

The simplest fix is to put `@Transactional` on the method that's called from outside the bean:

```java
@Transactional
public void importAll(List<CreateBookmarkRequest> requests) {
    saveAll(requests);
}
```

Now the whole import is one transaction, and the `IllegalArgumentException` (an unchecked exception) rolls everything back. Alternatively, move `saveAll` into a separate bean and inject it, so the call goes through that bean's proxy.
