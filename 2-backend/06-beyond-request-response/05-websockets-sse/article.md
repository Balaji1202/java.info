# WebSockets and server-sent events

In plain HTTP, the client asks and the server answers. But some features need the server to **push** updates as they happen: a notification badge, a live order status, a chat, a progress bar for a long import. Two standard technologies do this: **server-sent events** (SSE) and **WebSockets**.

## Polling, the simple baseline

The client asks every few seconds: "anything new?" It's simple, works everywhere, and is fine for updates that can be a little late. But most requests return nothing, and updates arrive with a delay.

## Server-sent events: server to client

SSE keeps one HTTP response open, and the server writes events into it whenever it has something to say. It's one-way (server → client), works over normal HTTP, and browsers reconnect automatically.

In Spring MVC, return an `SseEmitter`:

```java
@RestController
public class ImportProgressController {
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    @GetMapping(path = "/api/imports/{id}/progress", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter progress(@PathVariable String id) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(10).toMillis());
        emitters.put(id, emitter);
        emitter.onCompletion(() -> emitters.remove(id));
        emitter.onTimeout(() -> emitters.remove(id));
        return emitter;
    }

    // called by the import job as it advances
    public void report(String id, int percent) {
        SseEmitter emitter = emitters.get(id);
        if (emitter == null) return;
        try {
            emitter.send(SseEmitter.event().name("progress").data(Map.of("percent", percent)));
            if (percent == 100) emitter.complete();
        } catch (IOException e) {
            emitters.remove(id);   // the client went away
        }
    }
}
```

In the browser:

```javascript
const source = new EventSource("/api/imports/42/progress");
source.addEventListener("progress", e => {
  const { percent } = JSON.parse(e.data);
  progressBar.value = percent;
  if (percent === 100) source.close();   // otherwise the browser reconnects
});
```

SSE is the simplest good choice for notifications, feeds, progress and dashboards.

## WebSockets: both directions

A WebSocket upgrades an HTTP connection into a persistent, two-way channel. Either side can send messages at any time. Use it when the **client also sends frequently**: chat, collaborative editing, multiplayer games.

Spring supports raw WebSockets, and also **STOMP**, a small messaging protocol on top that adds destinations (like `/topic/orders`) and subscriptions:

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");               // server → subscribers
        registry.setApplicationDestinationPrefixes("/app");  // client → @MessageMapping methods
    }
}

@Controller
public class ChatController {
    @MessageMapping("/chat/{room}")          // client sends to /app/chat/general
    @SendTo("/topic/chat/{room}")            // broadcast to everyone subscribed
    public ChatMessage relay(@DestinationVariable String room, ChatMessage message) {
        return message;
    }
}
```

Anywhere in your code, push to subscribers with `SimpMessagingTemplate.convertAndSend("/topic/orders/42", update)`.

## Scaling across instances

Both approaches hold connections open on a specific server. With several instances, an update produced on instance A must reach clients connected to instance B. Solutions: route events through Redis pub/sub or a message broker that every instance subscribes to, or use STOMP with an external broker (RabbitMQ) via `enableStompBrokerRelay`.

Long-lived connections also tie up resources. With [virtual threads](info:virtual-threads) enabled, holding many open SSE connections is much cheaper.

## Which to choose?

| Need | Use |
|---|---|
| occasional updates, delay is fine | polling |
| server pushes updates to the browser | SSE |
| frequent messages in both directions | WebSockets (with STOMP in Spring) |

## Summary

- SSE (`SseEmitter`) streams events from server to client over plain HTTP, with automatic reconnects.
- WebSockets give a two-way channel; Spring's STOMP support adds topics and `@MessageMapping`.
- With several instances, fan out updates through Redis or a broker.
- Prefer SSE unless the client needs to send messages frequently too.
