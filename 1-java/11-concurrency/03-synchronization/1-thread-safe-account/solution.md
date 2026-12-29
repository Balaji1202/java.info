`balance += amount` is a read–modify–write: read the balance, add, write it back. When both threads read the same old value before either writes, one deposit is lost.

Make both methods `synchronized`:

```java
public class Main {
    static class Account {
        private long balance = 0;

        public synchronized void deposit(long amount) {
            balance += amount;
        }

        public synchronized long balance() {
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

Output, on every run:

```
200000
```

Only one thread at a time can run a `synchronized` method on the same `Account` object, so deposits no longer overlap.

`balance()` is synchronized too. Without that, a thread reading the balance might not see the latest deposits. Here `join()` already makes the final value visible to `main`, but in real code other threads may read the balance while deposits are still happening.

An `AtomicLong` with `addAndGet` would also work, see [Atomic variables and concurrent collections](info:concurrent-collections).
