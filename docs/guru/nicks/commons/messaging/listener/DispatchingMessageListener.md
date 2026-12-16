# DispatchingMessageListener

`guru.nicks.commons.messaging.listener.DispatchingMessageListener` — module `commons-messaging-starter`.

Abstract base class for Kafka listeners that dispatch incoming messages to `MessageConsumer` beans. It implements `Consumer<Message<Map<String, Object>>>`, so a subclass bean plugs straight into Spring Cloud Stream's functional binding; extend `TypeBasedDispatchingMessageListener` for ready-made type-based routing, or this class directly for custom dispatch logic.

## Overview

- Implements `java.util.function.Consumer<Message<Map<String, Object>>>` — the `accept(Message)` entry point matches Spring Cloud Stream functional bindings.
- `accept(...)` pipeline: fills the log context (app name, topic from `KafkaHeaders.RECEIVED_TOPIC`, message ID from `MessageHeaders.ID`), logs the message as masked JSON, locates a consumer via `findMessageConsumer(Message)`, then deserializes + validates the payload before invoking the consumer.
- Runtime exceptions are logged (with a hint to check the DLQ) and rethrown, so the broker retries / dead-letters the message.
- Constants `CONDITIONAL_PROPERTY_PREFIX` (`spring.cloud.stream.bindings.`) and `CONDITIONAL_PROPERTY_SUFFIX` (`-in-0.destination`) define the property that gates listener beans via `@ConditionalOnPropertyNotBlank`.
- One message type must have only one consumer per listener ID, otherwise redelivery could hit both consumers and cause side effects.
- WARNING: the injected `ObjectMapper` must NOT have polymorphic type handling enabled (`activateDefaultTyping(...)` / `activateDefaultTypingAsProperty(...)`): message payloads come from a shared Kafka topic and are therefore attacker-influenceable, so polymorphic deserialization would become an unsafe deserialization sink.
- Payloads are never logged raw - they are JSON-serialized and passed through `JsonUtils.maskSensitiveJsonFields(...)`, both on the happy path and on the consumption-failure / no-consumer paths.

## Quick Start

```java
import guru.nicks.commons.messaging.listener.DispatchingMessageListener;
import guru.nicks.commons.messaging.listener.MessageConsumer;
import com.fasterxml.jackson.databind.ObjectMapper;
import guru.nicks.commons.validation.AnnotationValidator;
import org.springframework.messaging.Message;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.Optional;

@Component
public class OrderListener extends DispatchingMessageListener {

    public static final String ID = "orderListener";

    public OrderListener(List<MessageConsumer> allMessageConsumers,
            AnnotationValidator annotationValidator, ObjectMapper objectMapper) {
        super("my-app", allMessageConsumers, annotationValidator, objectMapper);
    }

    @Override
    public String getId() {
        return ID;
    }

    @Override
    protected Optional<MessageConsumer> findMessageConsumer(Message<Map<String, Object>> message) {
        // custom dispatch: e.g. inspect payload or headers
        return findLinkedMessageConsumers().stream()
                .filter(consumer -> /* match by your criteria */ true)
                .findFirst();
    }
}
```

## Examples

### How accept() processes a message

```java
listener.accept(message);
// 1. LogContext.APP_NAME        <- "my-app"
// 2. LogContext.MESSAGE_TOPIC   <- KafkaHeaders.RECEIVED_TOPIC header
// 3. LogContext.MESSAGE_ID      <- MessageHeaders.ID header
// 4. debug log with masked JSON
// 5. findMessageConsumer(message)
//    present -> consumeMessage(): convertValue(payload, expected class), validate, consumer.accept(payload, headers)
//    absent  -> ignoreMessage(): warn log, message skipped without error
```

If the consumer (or validation) throws a `RuntimeException`, the listener logs it and rethrows — the message is retried and, eventually, dead-lettered.

### Gating the bean on the topic binding

The recommended idiom (from the class Javadoc) makes listener beans conditional on their Spring Cloud Stream binding, so shared components stay dormant in apps that don't need them:

```java
import guru.nicks.commons.condition.ConditionalOnPropertyNotBlank;
import org.springframework.stereotype.Component;

@Component
@ConditionalOnPropertyNotBlank("spring.cloud.stream.bindings.orderListener-in-0.destination")
public class OrderListener extends TypeBasedDispatchingMessageListener {
    // created only when the binding's destination property is set
}
```

The property name is assembled as `CONDITIONAL_PROPERTY_PREFIX` + bean/binding name + `CONDITIONAL_PROPERTY_SUFFIX`.

### Consuming messages with no consumer

Override `ignoreMessage(Message)` to change the default warn-and-skip behavior (e.g. collect metrics):

```java
@Override
protected void ignoreMessage(Message<Map<String, Object>> message) {
    log.debug("Skipping unhandled message from topic: {}", message.getHeaders().get(KafkaHeaders.RECEIVED_TOPIC));
}
```

## Notes

- **Consumers bind by listener ID:** `findLinkedMessageConsumers()` filters `allMessageConsumers` by `getMessageListenerId().equals(getId())` — consumer beans from other listeners are ignored.
- **Payload class inference:** the expected class is resolved reflectively from the *first* generic type argument of the consumer's `MessageConsumer` interface; a raw (non-generic) implementation fails with `NoSuchElementException`.
- **Validation is centralized:** `validatePayload(Object)` delegates to the injected `AnnotationValidator`; override it to add custom checks before `consumer.accept(payload, headers)`.
- **Constructor null checks:** all four constructor arguments (`appName`, `allMessageConsumers`, `annotationValidator`, `objectMapper`) are `@NonNull` — passing `null` fails fast.
- Messages for which no consumer is found are *not* errors: topic subscribers receive everything, so `ignoreMessage` is the expected path for uninteresting messages.

## See Also

- [TypeBasedDispatchingMessageListener](TypeBasedDispatchingMessageListener.md) — ready-made type-based dispatching (usually the better base class)
- [MessageConsumer](MessageConsumer.md) — the consumer contract being dispatched to
- [RawMessageConsumer](RawMessageConsumer.md) — consumer variant for raw map payloads
- [MessageTypeResolver](../resolver/MessageTypeResolver.md) — type detection used by subclasses
- [Module README](../../../../../../README.md)
