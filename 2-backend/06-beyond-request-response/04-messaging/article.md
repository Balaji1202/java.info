# Messaging with Kafka

When systems grow into several services, they need to tell each other what happened: an order was placed, a payment succeeded, a user deleted their account. Calling every interested service directly over HTTP couples them tightly: if the email service is down, does checkout fail? A **message broker** sits in between. Producers publish messages; consumers process them in their own time.

## Why messaging

- **Decoupling**: the order service publishes `OrderPlaced` and doesn't know who consumes it. New consumers can be added without changing it.
- **Resilience**: if a consumer is down, messages wait in the broker until it's back.
- **Load leveling**: a burst of 10,000 orders is queued and processed at a steady rate.
- **Fan-out**: many services can react to the same message.

The price is complexity: processing is eventual, not immediate, and you have to think about duplicates, ordering and failures.

## Kafka in a few concepts

**Apache Kafka** is the most widely used broker for this kind of event streaming. (RabbitMQ is a popular alternative, more of a classic queue; Spring supports both.)

- A **topic** is a named stream of messages, like `orders`.
- Topics are split into **partitions**. Messages with the same **key** (say, an order ID) always go to the same partition, and order is preserved within a partition.
- Messages are **stored** for a retention period (days, or forever), not deleted when read. Consumers track their position, the **offset**.
- A **consumer group** is a set of instances of one service sharing the work: each partition is read by one instance in the group. Different services use different groups, so each gets every message.

## Running Kafka locally

```yaml
# compose.yaml
services:
  kafka:
    image: apache/kafka:latest
    ports:
      - "9092:9092"
```

## Producing messages with Spring

Add `spring-boot-starter-kafka` (Spring Boot 3 projects use the `spring-kafka` dependency directly) and configure:

```properties
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JacksonJsonSerializer
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JacksonJsonDeserializer
spring.kafka.consumer.properties.spring.json.trusted.packages=com.example.*
```

The `JacksonJson...` serializers use Jackson 3. In Spring Boot 3 projects (Spring for Apache Kafka 3.x) they're called `JsonSerializer` and `JsonDeserializer`.

```java
public record OrderPlaced(String orderId, String customerId, BigDecimal total, Instant at) { }

@Service
public class OrderEvents {
    private final KafkaTemplate<String, OrderPlaced> kafka;

    public OrderEvents(KafkaTemplate<String, OrderPlaced> kafka) {
        this.kafka = kafka;
    }

    public void orderPlaced(Order order) {
        var event = new OrderPlaced(order.id(), order.customerId(), order.total(), Instant.now());
        kafka.send("orders", order.id(), event);   // topic, key, value
    }
}
```

## Consuming messages

```java
@Component
public class ConfirmationEmailConsumer {

    @KafkaListener(topics = "orders", groupId = "email-service")
    public void onOrderPlaced(OrderPlaced event) {
        emails.sendOrderConfirmation(event.customerId(), event.orderId());
    }
}
```

Spring polls Kafka, converts the JSON into `OrderPlaced`, calls your method, and commits the offset when it returns. If the method throws, Spring retries according to its error handler, and can send repeatedly failing messages to a **dead-letter topic** for later inspection.

## The hard parts

- **Duplicates happen.** Retries and rebalances mean a consumer can see the same message twice. Make consumers **idempotent**: processing a message twice must have the same effect as once. A common technique is to record processed message IDs, or use natural keys with unique constraints.
- **Database + message consistency.** Saving an order and then publishing can fail halfway: the order is saved but the event is lost, or the event is sent but the transaction rolls back. The **transactional outbox** pattern fixes this: write the event to an `outbox` table in the same database transaction, and have a separate process publish it to Kafka.
- **Schema changes.** Consumers in other services depend on your message format. Add fields compatibly, and never remove or rename fields without a migration plan.
- **Ordering** is only guaranteed within a partition, so choose keys accordingly.

## When not to use it

A single application with one database rarely needs Kafka; [application events](info:events) and an outbox table go a long way. Introduce a broker when several independently deployed services need to react to each other's events.

## Summary

- A message broker decouples producers from consumers, absorbs load and survives outages.
- Kafka: topics, partitions keyed for ordering, stored messages, consumer groups.
- Spring: `KafkaTemplate.send(topic, key, value)` to produce; `@KafkaListener` to consume.
- Design consumers to be idempotent, use an outbox for reliable publishing, and evolve message formats compatibly.
