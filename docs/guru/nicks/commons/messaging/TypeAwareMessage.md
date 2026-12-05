# TypeAwareMessage

`guru.nicks.commons.messaging.TypeAwareMessage` — module `commons-messaging-starter`.

Interface for payload classes that expose a message type. Each type is supposed to have a dedicated message class; the type is what `MessageTypeResolver` writes to outgoing messages and what `TypeBasedDispatchingMessageListener` uses to route incoming ones to the right `MessageConsumer`.

## Overview

- Single method: `T getType()` where `T extends MessageType`; annotated `@JsonIgnore`, so the type is rendered by a `MessageTypeResolver#writeMessageType(...)` call, not by JSON serialization.
- Supported payload classes in `MessagePublisherService#publish(...)`: `TypeAwareMessage` and `Map` — anything else throws `IllegalArgumentException`.
- `TypeBasedDispatchingMessageListener` binds consumers by the type of their payload class: it instantiates the class (even without a default constructor) at startup and calls `getType().getMessageBrokerValue()`.
- Composable with `MessageKeyAwareMessage` for Kafka partition-key semantics.

## Quick Start

```java
import guru.nicks.commons.messaging.MessageType;
import guru.nicks.commons.messaging.TypeAwareMessage;
import lombok.Getter;

public class OrderCreatedMessage implements TypeAwareMessage<OrderCreatedMessage.Type> {

    public enum Type implements MessageType {
        ORDER_CREATED("order-created");

        @Override
        public String getMessageBrokerValue() {
            return name();
        }
    }

    @Getter
    private final Type type = Type.ORDER_CREATED;

    private String orderId;

    // getters / setters omitted for brevity
}
```

## Examples

### Publishing a typed payload

The publisher converts the payload to a map and lets the resolver write the type into the header or payload, depending on the resolver implementation:

```java
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class CheckoutService {

    private final MessagePublisherService messagePublisherService;

    public void checkout(OrderCreatedMessage order) {
        messagePublisherService.publish(
                "orders",
                order,                                              // TypeAwareMessage payload
                order.getOrderId(),                                 // message key (toString()'ed)
                new HeaderBasedMessageTypeResolver("messageType", "type"));
    }
}
```

### Consuming a typed payload

The consumer's generic type argument doubles as the dispatch target: the listener derives `ORDER_CREATED`'s broker value (`"order-created"`) from this class at startup.

```java
import guru.nicks.commons.messaging.listener.MessageConsumer;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

@Component
public class OrderCreatedConsumer implements MessageConsumer<OrderCreatedMessage> {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public void accept(OrderCreatedMessage payload, MessageHeaders headers) {
        // payload already deserialized and validated by the listener
    }
}
```

## Notes

- **Type is not JSON-serialized:** `getType()` is `@JsonIgnore`; the type only travels through the resolver-written header/payload field. Don't look for a `type` JSON property unless the resolver puts it there.
- **Startup instantiation:** `TypeBasedDispatchingMessageListener` instantiates each bound payload class via `ReflectionUtils` even without a default constructor; `getType()` must not return `null`, and `getMessageBrokerValue()` must not be `null` either.
- **Payload class is the dispatch key:** two consumers of the same listener cannot use payload classes resolving to the same broker value — startup fails with `IllegalStateException`.
- A payload class that does *not* inherit from `TypeAwareMessage` cannot be bound to a `TypeBasedDispatchingMessageListener` consumer (unless the consumer declares `consumeUnknownMessageTypes()`).

## See Also

- [MessageType](MessageType.md) — the type value contract
- [MessageKeyAwareMessage](MessageKeyAwareMessage.md) — add Kafka partition-key semantics
- [MessageTypeResolver](resolver/MessageTypeResolver.md) — where the type is stored on the wire
- [TypeBasedDispatchingMessageListener](listener/TypeBasedDispatchingMessageListener.md) — type-based consumer dispatching
- [MessagePublisherService](service/MessagePublisherService.md) — publishing typed payloads
- [Module README](../../../../../README.md)
