# MessageType

`guru.nicks.commons.messaging.MessageType` — module `commons-messaging-starter`.

Contract for message type values carried by `TypeAwareMessage` payloads. Implement it (usually as an enum) so that `MessageTypeResolver` implementations can stringify the type for the wire format via `getMessageBrokerValue()`.

## Overview

- Single method: `String getMessageBrokerValue()` — the stable string stored in the message header or payload by a `MessageTypeResolver`, and used by `TypeBasedDispatchingMessageListener` to bind consumers to types.
- Annotated `@JsonIgnore`: the broker value is rendered by the resolver, never by JSON serialization.
- Better semantics than `Object#toString()` — the Javadoc explicitly prefers it for broker representation.
- Consumer payloads must expose a non-null type whose `getMessageBrokerValue()` is also non-null (checked at listener startup).

## Quick Start

```java
import guru.nicks.commons.messaging.MessageType;

public enum OrderMessageType implements MessageType {

    ORDER_CREATED("order-created"),
    ORDER_PAID("order-paid");

    private final String messageBrokerValue;

    OrderMessageType(String messageBrokerValue) {
        this.messageBrokerValue = messageBrokerValue;
    }

    @Override
    public String getMessageBrokerValue() {
        return messageBrokerValue;
    }
}
```

## Examples

### Enum type consumed by a payload class

The enum value is returned from `TypeAwareMessage#getType()`; `HeaderBasedMessageTypeResolver` / `PayloadBasedMessageTypeResolver` stringify it with `getMessageBrokerValue()` when writing the outgoing message, and `TypeBasedDispatchingMessageListener` reads it back to select the consumer.

```java
import guru.nicks.commons.messaging.MessageType;
import guru.nicks.commons.messaging.TypeAwareMessage;
import lombok.Getter;

public class OrderPaidMessage implements TypeAwareMessage<OrderMessageType> {

    @Getter
    private final OrderMessageType type = OrderMessageType.ORDER_PAID;

    private String orderId;

    // getters / setters omitted for brevity
}
```

Published with `MessagePublisherService#publish(String, Object, Object, MessageTypeResolver)`, this message ends up with the broker value `"order-paid"` in the configured header/payload field — whatever the chosen resolver writes.

### Constant-type payload class

A concrete class (instead of an enum) also works as long as `getMessageBrokerValue()` returns a stable non-null value:

```java
import guru.nicks.commons.messaging.MessageType;

public class AuditMessageType implements MessageType {

    @Override
    public String getMessageBrokerValue() {
        return "audit";
    }
}
```

## Notes

- **Never `null`:** `TypeBasedDispatchingMessageListener#getExpectedMessageType(MessageConsumer)` fails with an exception at startup if `getType()` or `getMessageBrokerValue()` returns `null` for a bound consumer's payload class.
- **Stability matters:** the broker value is the dispatch key on both ends (write by the resolver on publish, read on consume) — changing it orphans in-flight messages.
- **Empty string is reserved:** `MessageTypeResolver.UNKNOWN_MESSAGE_TYPE` is `""`; avoid using it as a real type's broker value, because consumers bound to it receive *all* unrecognized messages.
- `@JsonIgnore` on the interface method applies to implementors too — no re-annotation needed.

## See Also

- [TypeAwareMessage](TypeAwareMessage.md) — payloads exposing a `MessageType`
- [MessageTypeResolver](resolver/MessageTypeResolver.md) — reads/writes the broker value on the wire
- [MessageConsumer](listener/MessageConsumer.md) — consumers bound to these types
- [Module README](../../../../../README.md)
