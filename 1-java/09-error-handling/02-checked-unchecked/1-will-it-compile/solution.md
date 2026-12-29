1. **Compiles.** `IllegalStateException` is a `RuntimeException`, so it's unchecked.
2. **Doesn't compile:** `unreported exception Exception; must be caught or declared to be thrown`. `Exception` itself is checked. Either add `throws Exception`, or, better, throw an unchecked exception such as `IllegalStateException`.
3. **Compiles.** `Files.readString` throws the checked `IOException`, and the method declares it with `throws`.
4. **Doesn't compile:** `unreported exception IOException; must be caught or declared to be thrown`. The lambda implements `Consumer.accept`, which doesn't declare any checked exceptions, and adding `throws IOException` to `printAll` doesn't help, because the exception is thrown inside the lambda. Catch it inside the lambda (for example, wrapping it in an `UncheckedIOException`), or use a plain `for` loop.
5. **Compiles.** `parseInt` can throw `NumberFormatException`, but that's unchecked.
