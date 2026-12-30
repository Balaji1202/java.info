# Application events

When something important happens, several unrelated things often need to react: a new user registers, so send a welcome email, create default settings, and notify analytics. Putting all of those calls into `UserService.register` ties it to every feature that cares. **Application events** decouple them: the service announces what happened, and listeners react.

This is the **observer pattern**, built into Spring: one object (the publisher) announces changes, and any number of other objects (the observers, here called listeners) register to be told about them, without the publisher knowing who they are. The deep dive [Behavioral patterns](info:behavioral-patterns) shows the pattern in plain Java.

## Publishing an event

An event is any object; a record is ideal:

```java
public record UserRegistered(long userId, String email, Instant at) { }
```

Publish it with `ApplicationEventPublisher`:

```java
@Service
public class UserService {
    private final UserRepository users;
    private final ApplicationEventPublisher events;

    public UserService(UserRepository users, ApplicationEventPublisher events) {
        this.users = users;
        this.events = events;
    }

    @Transactional
    public UserResponse register(RegisterRequest req) {
        User user = users.save(new User(req.email(), req.name()));
        events.publishEvent(new UserRegistered(user.getId(), user.getEmail(), Instant.now()));
        return UserResponse.from(user);
    }
}
```

`UserService` doesn't know who listens. Adding a new reaction never touches it.

## Listening

```java
@Component
public class OnboardingListeners {

    @EventListener
    public void createDefaults(UserRegistered event) {
        settings.createDefaultsFor(event.userId());
    }
}
```

A plain `@EventListener` runs **synchronously, in the same thread and transaction** as the publisher. If it throws, the registration fails and rolls back. That's right for steps that must succeed together.

## After the transaction commits

Sending an email *inside* the transaction is a mistake: if the transaction later rolls back, the user got a welcome email for an account that doesn't exist. Use `@TransactionalEventListener`, which waits for the commit:

```java
@Component
public class WelcomeEmailListener {

    @TransactionalEventListener   // default phase: AFTER_COMMIT
    @Async
    public void sendWelcome(UserRegistered event) {
        mail.sendWelcome(event.email());
    }
}
```

- It runs only if the transaction commits, so no emails for rolled-back registrations.
- With `@Async`, it also doesn't slow down the request (see [Scheduled and asynchronous tasks](info:scheduling-async)).
- Other phases exist: `AFTER_ROLLBACK`, `AFTER_COMPLETION`, `BEFORE_COMMIT`.

## Reliability

Events published this way live in memory. If the application crashes right after the commit, the listener never runs. For side effects that must happen exactly once (charging a card, notifying another system), store the event durably in the same transaction, for example in an **outbox** table, and process it afterwards. **Spring Modulith** offers an event publication registry that does this for you, and can forward events to a message broker.

## Events inside an app vs across services

Application events connect parts of **one application**. When other **services** need to react, the same idea moves to a message broker such as Kafka, covered next in [Messaging with Kafka](info:messaging).

## Summary

- Publish events with `ApplicationEventPublisher`; listen with `@EventListener`.
- Plain listeners run synchronously, in the publisher's transaction.
- `@TransactionalEventListener` runs after commit: use it for emails and other external side effects, often with `@Async`.
- For guaranteed delivery, persist events (an outbox, or Spring Modulith's registry).
