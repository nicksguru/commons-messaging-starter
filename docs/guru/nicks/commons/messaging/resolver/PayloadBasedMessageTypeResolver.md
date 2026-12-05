# PayloadBasedMessageTypeResolver

`guru.nicks.commons.messaging.resolver.PayloadBasedMessageTypeResolver` — module `commons-messaging-starter`.

`MessageTypeResolver` that stores the message type inside the payload itself, under a configurable field. Choose it when header-based routing is not an option (e.g. intermediaries drop headers) or when the type must survive payload-only processing.

## Overview

- Constructor: `PayloadBasedMessageTypeResolver(String payloadMessageTypeField)` — checked to be non-blank.
- `readMessageType(Message<Map<String, Object>>)` — reads the named field from the payload map; blank/missing yields `UNKNOWN_MESSAGE_TYPE`.
- `writeMessageType(TypeAwareMessage, Map<String, Object> targetPayload, Map<String, Object> targetHeaders)` — copies `getType().getMessageBrokerValue()` (if not blank) into `targetPayload`.
- `writeMessageType(Map, ...)` — copies the same-named field from the source payload map to the target payload map.
- Getter: `getPayloadMessageTypeField()`.

## Quick Start

```java
import guru.nicks.commons.messaging.resolver.PayloadBasedMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class OrderService {

    private final MessagePublisherService messagePublisherService;

    public void placeOrder(OrderCreatedMessage order) {
        messagePublisherService.publish(
                "orders",
                order,
                order.getOrderId(),
                new PayloadBasedMessageTypeResolver("type"));
        // outgoing payload gains: "type" -> "order-created"
    }
}
```

## Examples

### Round trip: write on publish, read on consume

```java
import guru.nicks.commons.messaging.resolver.PayloadBasedMessageTypeResolver;
import org.springframework.messaging.Message;
import org.springframework.messaging.support.GenericMessage;
import java.util.HashMap;
import java.util.Map;

var resolver = new PayloadBasedMessageTypeResolver("type");

// write: 'type' field copied source -> target payload
Map<String, Object> sourcePayload = new HashMap<>();
sourcePayload.put("type", "order-paid");
Map<String, Object> targetPayload = new HashMap<>();
resolver.writeMessageType(sourcePayload, targetPayload, new HashMap<>());
// targetPayload -> {type: order-paid}

// read: same field, from the incoming payload
Message<Map<String, Object>> incoming = new GenericMessage<>(targetPayload, new HashMap<>());
resolver.readMessageType(incoming);
// -> "order-paid"
```

### With a TypeAwareMessage payload

The type comes from `getType().getMessageBrokerValue()` and is added to the payload under the configured field name:

```java
resolver.writeMessageType(orderPaidMessage, targetPayload, targetHeaders);
// targetPayload -> {type: "order-paid", ...}, targetHeaders untouched
```

### As the primary Spring bean

```java
import guru.nicks.commons.messaging.resolver.PayloadBasedMessageTypeResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

@Configuration
public class MessagingConfig {

    @Bean
    @Primary
    public PayloadBasedMessageTypeResolver messageTypeResolver() {
        return new PayloadBasedMessageTypeResolver("type");
    }
}
```

## Notes

- **The type becomes part of the payload:** unlike the header-based variant, consumers see the `type` field in their deserialized payload class too — design your payload classes accordingly.
- **Map write copies same-named fields:** for raw map payloads, the source field and the target field share the name `payloadMessageTypeField` — effectively a "carry over" operation.
- **Blank filtering:** missing, `null`, or blank values are never written, and reads fall back to `MessageTypeResolver.UNKNOWN_MESSAGE_TYPE`.
- **Headers are ignored:** `targetHeaders` is never modified by this implementation.

## See Also

- [MessageTypeResolver](MessageTypeResolver.md) — the interface (primary page)
- [HeaderBasedMessageTypeResolver](HeaderBasedMessageTypeResolver.md) — store the type in a header instead
- [NoOpMessageTypeResolver](../impl/NoOpMessageTypeResolver.md) — no type stamping at all
- [TypeBasedDispatchingMessageListener](../listener/TypeBasedDispatchingMessageListener.md) — reads types via this contract
- Cucumber tests: [PayloadBasedMessageTypeResolver.feature](../../../../../../src/test/resources/cucumber/PayloadBasedMessageTypeResolver.feature)
- [Module README](../../../../../../README.md)
