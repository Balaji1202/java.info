importance: 5

---

# A thread-safe bank account

Two threads each deposit 1 rupee 100,000 times into the same account:

```java
public class Main {
    static class Account {
        private long balance = 0;

        public void deposit(long amount) {
            balance += amount;
        }

        public long balance() {
            return balance;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Account account = new Account();
        Runnable task = () -> {
            for (int i = 0; i < 100_000; i++) {
                account.deposit(1);
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println(account.balance());
    }
}
```

The balance should be 200000, but it's usually less, and different on every run. Explain why, and fix `Account` so it always prints 200000.
