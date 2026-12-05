# MessageTypeResolver

`guru.nicks.commons.messaging.resolver.MessageTypeResolver` — module `commons-messaging-starter`.

Contract defining how message types are retrieved out of raw messages and stored in them. It is the glue between publishing and consuming: `MessagePublisherService` calls `writeMessageType` on the way out, `TypeBasedDispatchingMessageListener` calls `readMessageType` on the way in. All implementations are Spring beans, and the primary one is used by default.

## Overview

- Constant `String UNKNOWN_MESSAGE_TYPE = ""` — never `null` (it's used as a map key for consumer binding); all code must refer to this constant.
- `String readMessageType(Message<Map<String, Object>> source)` — returns the detected type or `UNKNOWN_MESSAGE_TYPE`; deliberately not `Optional` to avoid GC pressure under high load.
- `void writeMessageType(TypeAwareMessage<?> sourcePayload, Map<String, Object> targetPayload, Map<String, Object> targetHeaders)` — derive the type from the payload object.
- `void writeMessageType(Map<String, Object> sourcePayload, Map<String, Object> targetPayload, Map<String, Object> targetHeaders)` — derive the type from a raw payload map.
- Bundled implementations: `HeaderBasedMessageTypeResolver`, `PayloadBasedMessageTypeResolver`, and the do-nothing `NoOpMessageTypeResolver`.

## Quick Start

```java
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

@Configuration
public class MessagingResolverConfig {

    @Bean
    @Primary
    public HeaderBasedMessageTypeResolver messageTypeResolver() {
        // header name on the wire, payload field to read the type from on write
        return new HeaderBasedMessageTypeResolver("messageType", "type");
    }
}
```

## Examples

### Reading a type from an incoming message

```java
import guru.nicks.commons.messaging.resolver.HeaderBasedMessageTypeResolver;
import org.springframework.messaging.Message;
import org.springframework.messaging.support.GenericMessage;
import java.util.HashMap;
import java.util.Map;

var resolver = new HeaderBasedMessageTypeResolver("messageType", "type");

Map<String, Object> payload = new HashMap<>();
payload.put("orderId", "12345");
Map<String, Object> headers = new HashMap<>();
headers.put("messageType", "order-created");

Message<Map<String, Object>> message = new GenericMessage<>(payload, headers);

String type = resolver.readMessageType(message);
// -> "order-created"
```

### Writing a type into an outgoing message

Both write variants fill the target maps in place — the publisher passes mutable maps that become the outgoing message:

```java
import guru.nicks.commons.messaging.TypeAwareMessage;
import java.util.HashMap;
import java.util.Map;

Map<String, Object> targetPayload = new HashMap<>();
Map<String, Object> targetHeaders = new HashMap<>();

resolver.writeMessageType((TypeAwareMessage<?>) orderMessage, targetPayload, targetHeaders);
// -> targetHeaders: {messageType: "order-created"}
```

### Unknown types

When the type cannot be detected (missing/blank field), readers return the empty-string constant instead of `null`:

```java
String type = resolver.readMessageType(messageWithoutType);
// MessageTypeResolver.UNKNOWN_MESSAGE_TYPE == "" — safe as a map key
```

## Notes

- **No `Optional`:** `readMessageType` returns `UNKNOWN_MESSAGE_TYPE` rather than `Optional<String>` — per the Javadoc, `Optional` allocation causes GC pressure under high load.
- **Blank means unknown:** resolvers skip blank values on both read and write — a blank type never reaches the wire.
- **Mutable maps required:** implementations write into `targetPayload` / `targetHeaders`; passing immutable maps breaks publishing (the publisher constructs fresh mutable maps internally).
- **`UNKNOWN_MESSAGE_TYPE` is `""`:** consumers bound to it receive every message whose type wasn't detected or has no dedicated consumer.

## See Also

- [HeaderBasedMessageTypeResolver](HeaderBasedMessageTypeResolver.md) — type stored in a message header
- [PayloadBasedMessageTypeResolver](PayloadBasedMessageTypeResolver.md) — type stored in the payload
- [NoOpMessageTypeResolver](../impl/NoOpMessageTypeResolver.md) — no type concept at all
- [TypeBasedDispatchingMessageListener](../listener/TypeBasedDispatchingMessageListener.md) — dispatches by `readMessageType`
- [MessagePublisherService](../service/MessagePublisherService.md) — calls `writeMessageType` on publish
- [Module README](../../../../../../README.md)
