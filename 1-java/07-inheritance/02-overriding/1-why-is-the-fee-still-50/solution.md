`PremiumAccount.monthlyFee(int months)` takes a parameter, and `Account.monthlyFee()` doesn't. Different parameters mean it's an **overload**, a new, unrelated method, not an override. `account.monthlyFee()` calls the version with no parameters, which `PremiumAccount` inherited unchanged from `Account`, so it returns 50.

With `@Override` on the method, the compiler would have caught the mistake right away:

```
error: method does not override or implement a method from a supertype
```

The fix is to use exactly the same parameters as the parent, and keep `@Override` there as a safety net:

```java
public class Main {
    static class Account {
        public double monthlyFee() {
            return 50;
        }
    }

    static class PremiumAccount extends Account {
        @Override
        public double monthlyFee() {
            return 0;
        }
    }

    public static void main(String[] args) {
        Account account = new PremiumAccount();
        System.out.println(account.monthlyFee());
    }
}
```

Output:

```
0.0
```
