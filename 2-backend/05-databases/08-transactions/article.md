# Transactions

A **transaction** groups several database operations so that they either **all succeed or all fail**. Transferring money means taking from one account and adding to another; if the second step fails, the first must be undone.

## ACID in one paragraph

Databases guarantee four properties for transactions: **Atomicity** (all or nothing), **Consistency** (constraints hold before and after), **Isolation** (concurrent transactions don't see each other's half-finished work), **Durability** (once committed, data survives a crash).

## @Transactional

In Spring, mark a method `@Transactional`. Spring starts a transaction before the method, commits it when the method returns, and rolls it back if an unchecked exception escapes:

```java
@Service
public class TransferService {
    private final AccountRepository accounts;

    public TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    public void transfer(long fromId, long toId, BigDecimal amount) {
        Account from = accounts.findById(fromId).orElseThrow();
        Account to = accounts.findById(toId).orElseThrow();
        from.withdraw(amount);   // throws if insufficient funds → everything rolls back
        to.deposit(amount);
        // no save() calls: dirty checking writes both changes at commit
    }
}
```

## Where to put it

Put `@Transactional` on **service methods**: one business operation, one transaction. Not on controllers (too broad) and usually not on individual repository calls (too narrow: Spring Data's methods are already transactional on their own).

For read-only operations, use:

```java
@Transactional(readOnly = true)
public List<BookmarkResponse> list() { ... }
```

It lets Hibernate skip dirty checking, and some databases optimize read-only transactions.

## Rollback rules

By default Spring rolls back on **unchecked** exceptions (`RuntimeException` and `Error`) but **commits** on checked exceptions. That surprises people. To roll back on a checked exception too:

```java
@Transactional(rollbackFor = Exception.class)
```

Using unchecked exceptions for business errors, as recommended earlier, avoids the issue.

## The self-invocation trap

`@Transactional` works through a **proxy**: Spring wraps your bean in another object that starts and ends the transaction around each call **from outside**. A call from one method to another **in the same class** doesn't go through the proxy:

```java
@Service
public class ReportService {
    public void generateAll(List<Long> ids) {
        for (long id : ids) {
            generate(id);        // NOT transactional: this is a direct call on "this"
        }
    }

    @Transactional
    public void generate(long id) { ... }
}
```

Fix it by putting the transactional method in another bean, or by making the outer method transactional. The same applies to other annotation-driven features like `@Async` and `@Cacheable`. Also, `@Transactional` is ignored on `private` methods, because the proxy can't override them. Make transactional methods `public` and call them from other beans.

## Keep transactions short

A transaction holds a database connection the whole time. Don't call slow external services (payment gateways, emails, other APIs) inside one:

```java
@Transactional
public void placeOrder(Order order) {
    repository.save(order);
    paymentClient.charge(order);   // a 3-second HTTP call while holding a connection
    emailClient.sendConfirmation(order);
}
```

Under load, this exhausts the connection pool. Do the database work in a short transaction, and the external calls outside it (or after commit, for example with [events](info:events)).

## Propagation

If a transactional method calls another transactional method on a different bean, by default the inner one **joins** the existing transaction (`Propagation.REQUIRED`). Occasionally you want an independent transaction, for example to save an audit record even if the main operation fails: `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

## Summary

- `@Transactional` makes a method all-or-nothing: commit on success, rollback on unchecked exceptions.
- Put it on service methods; use `readOnly = true` for reads.
- Calls within the same class bypass the proxy and aren't transactional.
- Keep transactions short; don't make slow external calls inside them.
