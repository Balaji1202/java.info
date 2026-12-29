importance: 5

---

# Why is the fee still 50?

Premium accounts should have no monthly fee. But this program prints `50.0`:

```java
public class Main {
    static class Account {
        public double monthlyFee() {
            return 50;
        }
    }

    static class PremiumAccount extends Account {
        public double monthlyFee(int months) {
            return 0;
        }
    }

    public static void main(String[] args) {
        Account account = new PremiumAccount();
        System.out.println(account.monthlyFee());
    }
}
```

Why? How would `@Override` have helped? Fix it so that it prints `0.0`.
