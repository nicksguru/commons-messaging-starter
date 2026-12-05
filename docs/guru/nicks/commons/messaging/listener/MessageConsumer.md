# MessageConsumer

`guru.nicks.commons.messaging.listener.MessageConsumer` — module `commons-messaging-starter`.

Interface for typed message consumers: declare the expected payload class as the generic argument, implement `accept(payload, headers)`, and a `DispatchingMessageListener` does the deserialization, validation, and routing. This is where application code reacts to incoming messages.

## Overview

- `interface MessageConsumer<P> extends BiConsumer<P, MessageHeaders>` — the functional method is `accept(P payload, MessageHeaders headers)`.
- `String getMessageListenerId()` — binds the consumer to the listener whose `getId()` returns the same value; consumers of other listeners are never called.
- `boolean consumeUnknownMessageTypes()` — default `false`; when `true`, the bound `TypeBasedDispatchingMessageListener` routes to this consumer all messages with no detected type *and* all types having no dedicated consumer.
- The payload class `P` is discovered reflectively (first generic type argument of this interface) — it doubles as the deserialization target and, for type-based listeners, as the dispatch key (`TypeAwareMessage` required).
- One message type may have only one consumer per listener ID: if one succeeds and another fails, the message would be redelivered to both, causing side effects.

## Quick Start

```java
import guru.nicks.commons.messaging.listener.MessageConsumer;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

@Component
public class OrderCreatedConsumer implements MessageConsumer<OrderCreatedMessage> {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;   // must equal the listener's getId()
    }

    @Override
    public void accept(OrderCreatedMessage payload, MessageHeaders headers) {
        // payload is already deserialized and validated by the listener
    }
}
```

## Examples

### Catch-all consumer for unknown types

A consumer that opts into unknown message types receives everything the listener can't route:

```java
import guru.nicks.commons.messaging.listener.MessageConsumer;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

@Component
public class UnknownMessageConsumer implements MessageConsumer<OrderCreatedMessage> {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public boolean consumeUnknownMessageTypes() {
        return true;
    }

    @Override
    public void accept(OrderCreatedMessage payload, MessageHeaders headers) {
        // all messages with no (or unbound) type end up here
    }
}
```

### What the listener does before accept()

The listener converts the raw payload map to `P` with Jackson, validates it, then calls `accept`. Equivalent inline view:

```java
OrderCreatedMessage payload = objectMapper.convertValue(message.getPayload(), OrderCreatedMessage.class);
annotationValidator.validate(payload);
consumer.accept(payload, message.getHeaders());
```

### Binding a consumer to a listener

The ID string is the only coupling — keep it a shared constant:

```java
public class OrderListener extends TypeBasedDispatchingMessageListener {

    public static final String ID = "orderListener";

    @Override
    public String getId() {
        return ID;
    }
}
```

## Notes

- **Payload class must be the first generic type:** the listener resolves `P` from the class hierarchy; `MessageConsumer<Foo, Bar>` (a sub-interface with two type arguments) would still resolve `Foo`, but a non-generic `implements MessageConsumer` cannot be resolved and fails at dispatch time.
- **Type-based listeners need `TypeAwareMessage` payloads:** binding a consumer whose `P` doesn't inherit from `TypeAwareMessage` throws `IllegalStateException` at listener startup (unless `consumeUnknownMessageTypes()` is `true`).
- **Duplicate type bindings fail fast:** two consumers of the same listener resolving to the same message type cause an `IllegalStateException` during listener construction.
- **Headers are read-only:** `MessageHeaders` is immutable — never try to modify it in `accept`.

## See Also

- [RawMessageConsumer](RawMessageConsumer.md) — shortcut for `MessageConsumer<Map<String, Object>>`
- [DispatchingMessageListener](DispatchingMessageListener.md) — the dispatching engine
- [TypeBasedDispatchingMessageListener](TypeBasedDispatchingMessageListener.md) — routes by message type
- [TypeAwareMessage](../TypeAwareMessage.md) — required payload contract for type-based binding
- Cucumber tests: [TypeBasedDispatchingMessageListener.feature](../../../../../../src/test/resources/cucumber/TypeBasedDispatchingMessageListener.feature)
- [Module README](../../../../../../README.md)
