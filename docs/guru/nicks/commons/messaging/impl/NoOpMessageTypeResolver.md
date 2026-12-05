# NoOpMessageTypeResolver

`guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver` — module `commons-messaging-starter`.

A `MessageTypeResolver` for topics with no concept of message types: reading always yields the unknown type and writing does nothing. Use it when publishing payloads whose consumers don't dispatch by type.

## Overview

- Interface (with a shared `INSTANCE` constant) extending `MessageTypeResolver` — no instantiation needed, pass `NoOpMessageTypeResolver.INSTANCE`.
- `readMessageType(...)` always returns `MessageTypeResolver.UNKNOWN_MESSAGE_TYPE` (`""`).
- Both `writeMessageType(...)` methods are deliberate no-ops: nothing is added to payload or headers.
- Alternative usage: make a message-related service extend this interface and pass `this` to `MessagePublisherService#publish(...)`.

## Quick Start

```java
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AuditService {

    private final MessagePublisherService messagePublisherService;

    public void audit(Map<String, Object> event) {
        messagePublisherService.publish(
                "audit-events",
                event,
                null,
                NoOpMessageTypeResolver.INSTANCE);   // no type stamping
    }
}
```

## Examples

### Extending the interface instead of using INSTANCE

A service that owns its topic can implement the interface and pass itself, keeping the resolver next to the publishing code:

```java
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import org.springframework.stereotype.Service;

@Service
public class AuditService implements NoOpMessageTypeResolver {

    private final MessagePublisherService messagePublisherService;

    public AuditService(MessagePublisherService messagePublisherService) {
        this.messagePublisherService = messagePublisherService;
    }

    public void audit(Map<String, Object> event) {
        messagePublisherService.publish("audit-events", event, null, this);
    }
}
```

### What gets sent

With this resolver, the published message is exactly the payload map plus (optionally) the `KafkaHeaders.KEY` header — no type header, no type field:

```java
publisher.publish("audit-events", payload, "key-1", NoOpMessageTypeResolver.INSTANCE);
// headers: KafkaHeaders.KEY -> "key-1"
// payload: untouched by the resolver
```

## Notes

- **Dispatch implications:** messages published with this resolver always resolve to the unknown type on the receiving side — a `TypeBasedDispatchingMessageListener` routes them only to consumers with `consumeUnknownMessageTypes()` returning `true`.
- Payload still must be a `TypeAwareMessage` or a `Map` (that's the publisher's constraint, not the resolver's) — the type is simply never written.
- `INSTANCE` is a stateless anonymous implementation; the interface methods are `default` methods, so extending adds zero code.

## See Also

- [MessageTypeResolver](../resolver/MessageTypeResolver.md) — the interface being specialized
- [HeaderBasedMessageTypeResolver](../resolver/HeaderBasedMessageTypeResolver.md) — type in a header
- [PayloadBasedMessageTypeResolver](../resolver/PayloadBasedMessageTypeResolver.md) — type in the payload
- [MessagePublisherService](../service/MessagePublisherService.md) — where the resolver is passed in
- [Module README](../../../../../../README.md)
