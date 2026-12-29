```java
public class Main {
    public static void main(String[] args) {
        Event concert = new Event("Jazz night", 100);
        concert.sell(60);
        concert.sell(30);
        System.out.println(concert.getName() + ": " + concert.getAvailable() + " left");

        try {
            concert.sell(20);
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.println(concert.getName() + ": " + concert.getAvailable() + " left");
    }
}

class Event {
    private final String name;
    private final int capacity;
    private int sold;

    public Event(String name, int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("capacity must be positive");
        }
        this.name = name;
        this.capacity = capacity;
    }

    public void sell(int tickets) {
        if (tickets <= 0) {
            throw new IllegalArgumentException("must sell at least one ticket");
        }
        if (sold + tickets > capacity) {
            throw new IllegalStateException("only " + getAvailable() + " tickets left");
        }
        sold += tickets;
    }

    public String getName() {
        return name;
    }

    public int getAvailable() {
        return capacity - sold;
    }
}
```

Output:

```
Jazz night: 10 left
Error: only 10 tickets left
Jazz night: 10 left
```

- All fields are `private`, so other classes can't write `concert.sold = 0`.
- `sell` checks the rules before changing anything. When it throws, `sold` stays as it was, which is why the last line still shows 10.
- There's no `getSold` or `setAvailable`. The number of seats left is computed from `capacity` and `sold`, so the two can never disagree.
