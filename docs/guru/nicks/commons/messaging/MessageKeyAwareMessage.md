# MessageKeyAwareMessage

`guru.nicks.commons.messaging.MessageKeyAwareMessage` — module `commons-messaging-starter`.

Interface for payload classes that know which Kafka message key they should be published with. Implement it when all events sharing a value (typically a user ID) must land in the same partition and be consumed by the same consumer instance.

## Overview

- Single method: `@Nullable String getMessageKey()` — `null` means "no partitioning hint".
- The key is *not* the partition ID: Kafka computes the partition from the key's hash, so all messages with the same key go to the same partition.
- `getMessageKey()` is annotated `@JsonIgnore`, so the key never leaks into the serialized JSON payload.
- Typical key values: user ID, tenant ID, aggregate ID — anything that groups related events.

## Quick Start

```java
import guru.nicks.commons.messaging.MessageKeyAwareMessage;
import jakarta.annotation.Nullable;

public class OrderCreatedMessage implements MessageKeyAwareMessage {

    private String orderId;
    private String userId;

    @Override
    @Nullable
    public String getMessageKey() {
        // all events of the same user end up in the same partition, in key order
        return userId;
    }

    // getters / setters omitted for brevity
}
```

## Examples

### Grouping events by user

Returning the same key for related messages guarantees that the same (partitioned) consumer processes all of them — required when ordering per user matters or when the consumer keeps per-user state.

```java
import guru.nicks.commons.messaging.MessageKeyAwareMessage;
import jakarta.annotation.Nullable;

public class UserEventMessage implements MessageKeyAwareMessage {

    private String userId;
    private String eventType;

    @Override
    @Nullable
    public String getMessageKey() {
        return userId;   // null (unknown user) -> Kafka round-robins the partition
    }

    // getters / setters omitted for brevity
}
```

### Combining with a typed payload

`MessageKeyAwareMessage` composes freely with `TypeAwareMessage`, so one payload class can both carry its message type (for dispatching) and its partition key:

```java
import guru.nicks.commons.messaging.MessageKeyAwareMessage;
import guru.nicks.commons.messaging.MessageType;
import guru.nicks.commons.messaging.TypeAwareMessage;

public class OrderCreatedMessage
        implements TypeAwareMessage<OrderCreatedMessage.OrderType>, MessageKeyAwareMessage {

    private final OrderType type = OrderType.ORDER_CREATED;
    private String orderId;
    private String userId;

    public enum OrderType implements MessageType {
        ORDER_CREATED("order-created");

        private final String messageBrokerValue;

        OrderType(String messageBrokerValue) {
            this.messageBrokerValue = messageBrokerValue;
        }

        @Override
        public String getMessageBrokerValue() {
            return messageBrokerValue;
        }
    }

    @Override
    public OrderType getType() {
        return type;
    }

    @Override
    public String getMessageKey() {
        return orderId;
    }

    // getters / setters omitted for brevity
}
```

## Notes

- **Producer-side wiring:** per the interface contract, `getMessageKey()` must be configured in the Spring Cloud Stream producer config as the partition key expression `payload.partitionKey` — declaring the method alone is not enough.
- **Not used by `MessagePublisherService`:** `KafkaMessagePublisherServiceImpl` takes the message key as an explicit argument of `publish(...)` and puts it into the `KafkaHeaders.KEY` header; it never reads `getMessageKey()`. This interface targets the Spring Cloud Stream producer-config path instead.
- Returning `null` is allowed and means no partitioning hint — Kafka then picks the partition without a key.
- The `@JsonIgnore` on the interface method means implementors don't need to re-annotate the override.

## See Also

- [TypeAwareMessage](TypeAwareMessage.md) — mark payloads with a message type for consumer dispatching
- [MessageType](MessageType.md) — the type enum contract consumed by resolvers
- [MessagePublisherService](service/MessagePublisherService.md) — explicit `messageKey` argument as the alternative way to pass a key
- [Module README](../../../../../README.md)
