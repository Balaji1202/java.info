deep: true

---

# Structural patterns: adapter, decorator, facade, proxy

This is a deep dive: it builds on [SOLID](info:solid) and [interfaces](info:interfaces). You can skip it and continue with [Nested, inner and anonymous classes](info:nested-classes).

Structural patterns are about **combining objects** to get the behavior you need without changing the classes involved.

## Adapter

An **adapter** makes a class with one interface usable where a different interface is expected, like a travel plug adapter.

Suppose your code works with this interface:

```java
public interface SmsSender {
    void send(String phone, String text);
}
```

and you sign up with a provider whose library looks completely different:

```java
public class AcmeTelecomClient {
    public AcmeResponse dispatch(AcmeMessage message) { ... }
}
```

Write an adapter that implements your interface and translates calls:

```java
public class AcmeSmsAdapter implements SmsSender {
    private final AcmeTelecomClient client;

    public AcmeSmsAdapter(AcmeTelecomClient client) {
        this.client = client;
    }

    @Override
    public void send(String phone, String text) {
        AcmeResponse res = client.dispatch(new AcmeMessage(phone, text, "TRANSACTIONAL"));
        if (!res.ok()) {
            throw new SmsFailedException(res.errorCode());
        }
    }
}
```

The rest of your application never sees Acme's types. Switching providers means writing one new adapter. This is one of the most useful patterns in backend code: wrap every external service behind an interface you own.

## Decorator

A **decorator** wraps an object that implements an interface, and adds behavior around its calls, while implementing the same interface:

```java
public class LoggingSmsSender implements SmsSender {
    private static final Logger log = LoggerFactory.getLogger(LoggingSmsSender.class);
    private final SmsSender inner;

    public LoggingSmsSender(SmsSender inner) {
        this.inner = inner;
    }

    @Override
    public void send(String phone, String text) {
        log.info("Sending SMS to {}", mask(phone));
        inner.send(phone, text);
    }
}

public class RetryingSmsSender implements SmsSender {
    private final SmsSender inner;
    public RetryingSmsSender(SmsSender inner) { this.inner = inner; }

    @Override
    public void send(String phone, String text) {
        try {
            inner.send(phone, text);
        } catch (SmsFailedException e) {
            inner.send(phone, text);   // one retry
        }
    }
}

SmsSender sender = new LoggingSmsSender(new RetryingSmsSender(new AcmeSmsAdapter(client)));
```

Each layer does one thing, and you can stack them in any order. Java's I/O classes are built this way: `new BufferedReader(new InputStreamReader(inputStream))`.

## Facade

A **facade** gives a simple interface to a complicated set of classes:

```java
public class CheckoutFacade {
    private final CartService carts;
    private final PricingService pricing;
    private final PaymentService payments;
    private final OrderService orders;
    private final NotificationService notifications;

    // constructor omitted

    public OrderConfirmation checkout(long cartId, PaymentDetails payment) {
        Cart cart = carts.get(cartId);
        Price price = pricing.calculate(cart);
        Receipt receipt = payments.charge(payment, price);
        Order order = orders.create(cart, receipt);
        notifications.orderPlaced(order);
        return new OrderConfirmation(order.id(), price.total());
    }
}
```

The controller calls one method instead of orchestrating five services. Service classes in a layered application often play this role.

## Proxy

A **proxy** stands in for another object with the same interface, and controls access to it: loading it lazily, checking permissions, caching, or adding transactions.

You use proxies constantly in Spring and JPA, usually without noticing:

- `@Transactional`, `@Cacheable` and `@Async` work because Spring wraps your bean in a proxy that runs extra code around each call. See [Proxies and AOP](info:proxies-aop).
- Lazy-loaded JPA relationships are proxies that query the database on first use. See [Lazy loading and the N+1 problem](info:lazy-loading).

A decorator and a proxy look alike in code. The difference is intent: a decorator adds behavior; a proxy controls access to the real object.

## Summary

- **Adapter**: translate between your interface and someone else's. Wrap every external service this way.
- **Decorator**: wrap an object to add behavior, keeping the same interface; layers can be stacked.
- **Facade**: one simple entry point to a complex set of classes.
- **Proxy**: a stand-in that controls access; Spring and JPA use proxies extensively.
