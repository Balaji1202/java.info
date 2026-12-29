importance: 5

---

# A savings account

Here is a simple bank account:

```java
public class BankAccount {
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
```

Write a class `SavingsAccount` that extends `BankAccount`. It has an extra field, the yearly interest rate (`0.04` means 4%), passed to its constructor, and a method `addInterest()` that adds one year of interest to the balance.

This code:

```java
SavingsAccount account = new SavingsAccount("Asha", 1000, 0.04);
account.addInterest();
System.out.println(account.getOwner() + ": " + account.getBalance());
```

should print:

```
Asha: 1040.0
```

`balance` is `private` in `BankAccount`, so don't try to change it directly.
