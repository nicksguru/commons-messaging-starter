# MessagePublisherService

`guru.nicks.commons.messaging.service.MessagePublisherService` — module `commons-messaging-starter`.

The module's publishing facade: send payloads to Kafka topics via Spring Cloud Stream. Inject the auto-configured bean and call `publish(...)` — the implementation serializes the payload, attaches the message key, and stamps the message type using the resolver you pass in.

## Overview

- Two overloads, differing only in the message key type:
  - `void publish(String topic, Object payload, @Nullable Object messageKey, MessageTypeResolver messageTypeResolver)` — key is stringified with `Object#toString()`.
  - `void publish(String topic, Object payload, @Nullable byte[] messageKey, MessageTypeResolver messageTypeResolver)` — pre-encoded key bytes.
- Payload must be a `TypeAwareMessage` or a `Map`; other classes throw `IllegalArgumentException` (the resolver's `writeMessageType` methods accept only these).
- `null` message key means no partitioning hint (Kafka picks the partition by itself).
- The default implementation is auto-configured by the starter; the concrete class is `KafkaMessagePublisherServiceImpl`.

## Quick Start

```java
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class OrderService {

    private final MessagePublisherService messagePublisherService;

    public void placeOrder(OrderCreatedMessage order) {
        messagePublisherService.publish(
                "orders",                              // topic
                order,                                 // payload: TypeAwareMessage or Map
                order.getOrderId(),                    // message key, or null
                NoOpMessageTypeResolver.INSTANCE);     // or a header/payload-based resolver
    }
}
```

## Examples

### Publishing with a string-friendly key

The `Object` overload calls `toString()` on the key and sends it UTF-8 encoded — handy with enums, UUIDs, or IDs:

```java
import java.util.UUID;

messagePublisherService.publish("orders", order, UUID.randomUUID(), resolver);
```

Messages sharing a key land in the same Kafka partition, so a single partitioned consumer processes them in order.

### Publishing with raw key bytes

Use the `byte[]` overload when the key is already encoded (e.g. a binary ID):

```java
byte[] key = "order-12345".getBytes(java.nio.charset.StandardCharsets.UTF_8);

messagePublisherService.publish("orders", order, key, resolver);
```

### Publishing plain maps

`Map` payloads are supported; the resolver derives the type from a payload field:

```java
import guru.nicks.commons.messaging.resolver.PayloadBasedMessageTypeResolver;
import java.util.HashMap;
import java.util.Map;

Map<String, Object> payload = new HashMap<>();
payload.put("type", "order-created");
payload.put("orderId", "12345");

messagePublisherService.publish(
        "orders",
        payload,
        "12345",
        new PayloadBasedMessageTypeResolver("type"));
```

### Passing no key

A `null` key is legal — Kafka then distributes messages across partitions without grouping:

```java
messagePublisherService.publish("orders", order, null, resolver);
```

## Notes

- **Unsupported payload classes fail fast:** publishing, say, a `String` throws `IllegalArgumentException` ("Payload class not supported by ..."), because the resolver can only stamp `TypeAwareMessage` and `Map` payloads.
- **Message key header:** the implementation stores the key in the `KafkaHeaders.KEY` message header; the key affects partition selection only — it is not part of the payload.
- **Topic == destination:** the topic string is handed to Spring Cloud Stream's `StreamBridge#send(String, Object)`, so it must resolve to a configured destination.
- Payload objects are converted to `Map<String, Object>` (Jackson `convertValue`) before publishing — the wire format is a JSON-like map, not the original class.

## See Also

- [KafkaMessagePublisherServiceImpl](../impl/KafkaMessagePublisherServiceImpl.md) — the default implementation and its wiring
- [MessageTypeResolver](../resolver/MessageTypeResolver.md) — how the message type is stamped
- [TypeAwareMessage](../TypeAwareMessage.md) — typed payload contract
- [MessageKeyAwareMessage](../MessageKeyAwareMessage.md) — declarative partition keys via producer config
- [CommonsMessagingAutoConfiguration](../config/CommonsMessagingAutoConfiguration.md) — how this bean is registered
- Cucumber tests: [KafkaMessagePublisherService.feature](../../../../../../src/test/resources/cucumber/KafkaMessagePublisherService.feature)
- [Module README](../../../../../../README.md)
