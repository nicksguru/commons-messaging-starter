# RawMessageConsumer

`guru.nicks.commons.messaging.listener.RawMessageConsumer` — module `commons-messaging-starter`.

Convenience specialization of `MessageConsumer` for raw payloads: implement it to receive each message as a `Map<String, Object>` with no bean deserialization step. Use it for pass-through, audit, or routing code that doesn't need a typed payload.

## Overview

- `interface RawMessageConsumer extends MessageConsumer<Map<String, Object>>` — zero extra methods, just a fixed payload type.
- `accept(Map<String, Object> payload, MessageHeaders headers)` receives the untouched payload map plus message headers.
- Inherits `getMessageListenerId()` (mandatory) and `consumeUnknownMessageTypes()` (default `false`) from `MessageConsumer`.
- Skips the listener's Jackson `convertValue` step — the map handed over is the message payload as received.

## Quick Start

```java
import guru.nicks.commons.messaging.listener.RawMessageConsumer;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class AuditTrailConsumer implements RawMessageConsumer {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public void accept(Map<String, Object> payload, MessageHeaders headers) {
        // payload: raw key-value map as received from the topic
    }
}
```

## Examples

### Pass-through forwarding consumer

```java
import guru.nicks.commons.messaging.listener.RawMessageConsumer;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class ForwardingConsumer implements RawMessageConsumer {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public void accept(Map<String, Object> payload, MessageHeaders headers) {
        Object topic = headers.get(KafkaHeaders.RECEIVED_TOPIC);
        // forward or archive the raw payload, keyed by source topic
    }
}
```

### Unknown-type fallback with raw payloads

```java
import guru.nicks.commons.messaging.listener.RawMessageConsumer;
import org.springframework.messaging.MessageHeaders;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class UnroutedMessageConsumer implements RawMessageConsumer {

    @Override
    public String getMessageListenerId() {
        return OrderListener.ID;
    }

    @Override
    public boolean consumeUnknownMessageTypes() {
        return true;
    }

    @Override
    public void accept(Map<String, Object> payload, MessageHeaders headers) {
        // every message the type-based listener cannot route lands here
    }
}
```

## Notes

- **No deserialization safety net:** values arrive as whatever Jackson produced (strings, numbers, nested maps) — cast defensively.
- **Type-based binding caveat:** a `TypeBasedDispatchingMessageListener` requires consumer payload classes to inherit from `TypeAwareMessage` to bind them to a concrete type; `Map` is not one, so a plain `RawMessageConsumer` is only usable as an unknown-type fallback (`consumeUnknownMessageTypes()` = `true`) or with a custom `DispatchingMessageListener` dispatch strategy.
- **One type — one consumer rule still applies:** as with any `MessageConsumer`, don't register two catch-all consumers on the same listener ID.

## See Also

- [MessageConsumer](MessageConsumer.md) — the typed parent interface (primary page)
- [DispatchingMessageListener](DispatchingMessageListener.md) — custom dispatch strategies for raw consumers
- [TypeBasedDispatchingMessageListener](TypeBasedDispatchingMessageListener.md) — type-based routing and its constraints
- [Module README](../../../../../../README.md)
