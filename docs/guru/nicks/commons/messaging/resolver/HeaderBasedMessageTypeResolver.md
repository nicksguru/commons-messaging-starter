# HeaderBasedMessageTypeResolver

`guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver` — module `commons-messaging-starter`.

`MessageTypeResolver` that stores the message type in a message header, keeping the payload clean. Choose it when consumers should be able to route messages without parsing the payload, or when the payload schema must stay free of metadata fields.

## Overview

- Constructor: `HeaderBasedMessageTypeResolver(String headerMessageTypeField, String payloadMessageTypeField)` — both arguments are checked to be non-blank.
- `readMessageType(Message<Map<String, Object>>)` — reads the header named `headerMessageTypeField`; blank/missing yields `UNKNOWN_MESSAGE_TYPE`.
- `writeMessageType(TypeAwareMessage, ...)` — copies `getType().getMessageBrokerValue()` (if not blank) into the header.
- `writeMessageType(Map, ...)` — copies the `payloadMessageTypeField` value from the source payload map (if not blank after `toString()`) into the header.
- Getters: `getHeaderMessageTypeField()`, `getPayloadMessageTypeField()`.

## Quick Start

```java
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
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
                new HeaderBasedMessageTypeResolver("messageType", "type"));
        // outgoing header: messageType = order-created
    }
}
```

## Examples

### Round trip: write on publish, read on consume

```java
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import org.springframework.messaging.Message;
import org.springframework.messaging.support.GenericMessage;
import java.util.HashMap;
import java.util.Map;

var resolver = new HeaderBasedMessageTypeResolver("messageType", "type");

// write: type 'order-created' from a Map payload's 'type' field -> 'messageType' header
Map<String, Object> sourcePayload = new HashMap<>();
sourcePayload.put("type", "order-created");
Map<String, Object> headers = new HashMap<>();
resolver.writeMessageType(sourcePayload, new HashMap<>(), headers);
// headers -> {messageType: order-created}

// read: 'messageType' header -> type
Message<Map<String, Object>> incoming = new GenericMessage<>(new HashMap<>(), headers);
resolver.readMessageType(incoming);
// -> "order-created"
```

### With a TypeAwareMessage payload

The type is taken from `getType().getMessageBrokerValue()` rather than from any payload field:

```java
resolver.writeMessageType(orderCreatedMessage, targetPayload, targetHeaders);
// targetHeaders -> {messageType: "order-created"}, targetPayload untouched
```

### As the primary Spring bean

```java
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

@Configuration
public class MessagingConfig {

    @Bean
    @Primary
    public HeaderBasedMessageTypeResolver messageTypeResolver() {
        return new HeaderBasedMessageTypeResolver("messageType", "type");
    }
}
```

## Notes

- **Payload stays untouched:** the write direction never modifies `targetPayload` — the type travels exclusively in headers.
- **Blank filtering on both directions:** missing, `null`, or blank header/payload values are skipped, and reads fall back to `MessageTypeResolver.UNKNOWN_MESSAGE_TYPE`.
- **Two field names:** the first constructor argument names the *header* (both read and write target); the second names the *payload field* consulted only by the `Map`-based write variant.
- Use this resolver symmetrically: producers and consumers of the same topic must agree on the header name.

## See Also

- [MessageTypeResolver](MessageTypeResolver.md) — the interface (primary page)
- [PayloadBasedMessageTypeResolver](PayloadBasedMessageTypeResolver.md) — store the type inside the payload instead
- [NoOpMessageTypeResolver](../impl/NoOpMessageTypeResolver.md) — no type stamping at all
- [TypeBasedDispatchingMessageListener](../listener/TypeBasedDispatchingMessageListener.md) — reads types via this contract
- Cucumber tests: [HeaderBasedMessageTypeResolver.feature](../../../../../../src/test/resources/cucumber/HeaderBasedMessageTypeResolver.feature)
- [Module README](../../../../../../README.md)
