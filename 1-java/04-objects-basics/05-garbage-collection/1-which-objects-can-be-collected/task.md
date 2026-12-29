importance: 4

---

# Which objects can be collected?

`BankAccount` is the class from this section. Look at this code:

```java
BankAccount a = new BankAccount("Asha", 100);
BankAccount b = new BankAccount("Ravi", 50);
BankAccount c = a;
a = new BankAccount("Meera", 70);
b = null;
// point 1
c = a;
// point 2
```

Which account objects are unreachable, and so can be collected, at point 1? And at point 2?
