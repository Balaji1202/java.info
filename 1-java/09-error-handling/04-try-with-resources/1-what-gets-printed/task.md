importance: 4

---

# What gets printed?

What does this program print, and in which order?

```java
public class Main {
    static class Resource implements AutoCloseable {
        private final String name;

        Resource(String name) {
            this.name = name;
            System.out.println("open " + name);
        }

        @Override
        public void close() {
            System.out.println("close " + name);
        }
    }

    public static void main(String[] args) {
        try (Resource db = new Resource("database");
             Resource file = new Resource("file")) {
            System.out.println("working");
            throw new IllegalStateException("disk full");
        } catch (IllegalStateException e) {
            System.out.println("caught: " + e.getMessage());
        } finally {
            System.out.println("finally");
        }
    }
}
```
