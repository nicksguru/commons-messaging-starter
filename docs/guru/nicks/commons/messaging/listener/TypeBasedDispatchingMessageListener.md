# TypeBasedDispatchingMessageListener

`guru.nicks.commons.messaging.listener.TypeBasedDispatchingMessageListener` — module `commons-messaging-starter`.

Ready-made `DispatchingMessageListener` that routes messages to consumers by their message type, detected with a `MessageTypeResolver`. Implement the message-type enum + payload classes, register `MessageConsumer` beans, and this listener binds everything at startup — no per-message routing code needed.

## Overview

- Extends `DispatchingMessageListener` and implements `MessageTypeResolver` — it both reads incoming types and can write types for outgoing messages, delegating to the injected resolver.
- Constructor: `TypeBasedDispatchingMessageListener(String appName, List<MessageConsumer> allMessageConsumers, MessageTypeResolver messageTypeResolver, AnnotationValidator annotationValidator, ObjectMapper objectMapper)`.
- At startup, builds a sorted, immutable map of message type → consumer from all consumers whose `getMessageListenerId()` equals `getId()`; duplicate type bindings fail fast with `IllegalStateException`.
- `findMessageConsumer(Message)` looks up the consumer by `readMessageType(Message)`; unknown/unbound types fall back to the consumer registered under `MessageTypeResolver.UNKNOWN_MESSAGE_TYPE` (i.e. one with `consumeUnknownMessageTypes()` = `true`).
- Dispatch keys come from each consumer's payload class: `TypeAwareMessage#getType().getMessageBrokerValue()`, extracted by instantiating the class (even without a default constructor).
- Registered bindings are logged at startup in a readable `type → consumer[payload: Class]` format.

## Quick Start

```java
import guru.nicks.commons.messaging.listener.MessageConsumer;
import guru.nicks.commons.messaging.listener.TypeBasedDispatchingMessageListener;
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import guru.nicks.commons.validation.AnnotationValidator;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class OrderListener extends TypeBasedDispatchingMessageListener {

    public static final String ID = "orderListener";

    public OrderListener(List<MessageConsumer> allMessageConsumers,
            AnnotationValidator annotationValidator, ObjectMapper objectMapper) {
        super("my-app",
                allMessageConsumers,
                new HeaderBasedMessageTypeResolver("messageType", "type"),
                annotationValidator,
                objectMapper);
    }

    @Override
    public String getId() {
        return ID;
    }
}
```

Plus at least one consumer bound to `ID` (see [MessageConsumer](MessageConsumer.md)) and a binding property `spring.cloud.stream.bindings.orderListener-in-0.destination`.

## Examples

### End-to-end wiring

```java
// 1. message type
public enum OrderMessageType implements MessageType {
    ORDER_CREATED("order-created");

    @Override
    public String getMessageBrokerValue() {
        return name();
    }
}

// 2. payload class
public class OrderCreatedMessage implements TypeAwareMessage<OrderMessageType> {
    @Override
    public OrderMessageType getType() {
        return OrderMessageType.ORDER_CREATED;
    }
}

// 3. consumer
@Component
public class OrderCreatedConsumer implements MessageConsumer<OrderCreatedMessage> {
    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public void accept(OrderCreatedMessage payload, MessageHeaders headers) {
        // dispatched for every message resolving to 'order-created'
    }
}
```

At startup the listener logs: `Message listener [...] dispatches 1 message type: 'order-created' → OrderCreatedConsumer[payload: OrderCreatedMessage]`.

### Reading the injected resolver through the listener

Since the listener implements `MessageTypeResolver`, other code can use it directly:

```java
String type = orderListener.readMessageType(message);              // delegated
orderListener.writeMessageType(payloadMessage, targetPayload, targetHeaders);   // delegated
```

### Startup behavior with no consumers

A listener without bound consumers is legal but warns at startup:

```java
// log: Message listener [...] accepts messages, but doesn't dispatch them: no consumers registered
// every message then goes through ignoreMessage(Message)
```

## Notes

- **Duplicate type binding is fatal:** registering two consumers whose payload classes resolve to the same broker value throws `IllegalStateException` during construction — one message type, one consumer per listener ID.
- **Payload class constraints:** it must inherit from `TypeAwareMessage` (or the consumer must declare `consumeUnknownMessageTypes()`), its `getType()` and `getMessageBrokerValue()` must be non-null, and the class must be instantiable reflectively even without a default constructor.
- **Unknown-type fallback:** if the detected type has no consumer, the listener retries the lookup with `UNKNOWN_MESSAGE_TYPE`; without a catch-all consumer, the message is ignored (warn log).
- **Resolver delegation is null-checked:** `readMessageType(Message)` and `writeMessageType(TypeAwareMessage, Map, Map)` validate their arguments before delegating.
- **Bindings map is sorted and immutable:** built from a `TreeMap` copy into an `ImmutableSortedMap` — lookup order in logs is deterministic.
- A `RuntimeException` in the pipeline is logged and rethrown by the base class, triggering broker retry / DLQ.

## See Also

- [DispatchingMessageListener](DispatchingMessageListener.md) — the base class (custom dispatch strategies)
- [MessageConsumer](MessageConsumer.md) — consumer contract and catch-all option
- [RawMessageConsumer](RawMessageConsumer.md) — raw-payload consumers (fallback usage)
- [MessageTypeResolver](../resolver/MessageTypeResolver.md) — pluggable type storage
- [TypeAwareMessage](../TypeAwareMessage.md) — payload contract for type binding
- Cucumber tests: [TypeBasedDispatchingMessageListener.feature](../../../../../../src/test/resources/cucumber/TypeBasedDispatchingMessageListener.feature)
- [Module README](../../../../../../README.md)
