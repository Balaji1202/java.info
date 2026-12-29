```java
public class Main {
    static class BankAccount {
        private final String owner;
        private double balance;

        public BankAccount(String owner, double balance) {
            this.owner = owner;
            this.balance = balance;
        }

        public String getOwner() { return owner; }
        public double getBalance() { return balance; }

        public void deposit(double amount) {
            balance += amount;
        }
    }

    static class SavingsAccount extends BankAccount {
        private final double interestRate;   // 0.04 means 4%

        public SavingsAccount(String owner, double balance, double interestRate) {
            super(owner, balance);
            this.interestRate = interestRate;
        }

        public void addInterest() {
            deposit(getBalance() * interestRate);
        }
    }

    public static void main(String[] args) {
        SavingsAccount account = new SavingsAccount("Asha", 1000, 0.04);
        account.addInterest();
        System.out.println(account.getOwner() + ": " + account.getBalance());
    }
}
```

Output:

```
Asha: 1040.0
```

The constructor passes `owner` and `balance` up to the parent with `super(owner, balance)`, and then sets its own field.

`SavingsAccount` can't touch `balance`, because it's `private` in the parent. It doesn't need to: it uses the inherited public methods `getBalance()` and `deposit(...)`. That keeps `BankAccount` in control of its own data. If `BankAccount` later starts logging every deposit, interest payments get logged too, for free.

(The classes are `static` and nested inside `Main` only so the whole program fits in one file. In a real project, each would go in its own file.)
