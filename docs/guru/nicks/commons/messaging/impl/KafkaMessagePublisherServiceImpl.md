# KafkaMessagePublisherServiceImpl

`guru.nicks.commons.messaging.impl.KafkaMessagePublisherServiceImpl` — module `commons-messaging-starter`.

The default `MessagePublisherService` implementation: serializes payloads to JSON-like maps and sends them to Kafka topics through Spring Cloud Stream's `StreamBridge`. Usually you don't instantiate it yourself — the starter's auto-configuration registers it (unless you provide your own `MessagePublisherService` bean).

## Overview

- Constructor injection: `KafkaMessagePublisherServiceImpl(StreamBridge streamBridge, ObjectMapper objectMapper)`.
- Publishing pipeline: payload → `ObjectMapper#convertValue` to a mutable `Map<String, Object>`, message key → UTF-8 bytes stored under `KafkaHeaders.KEY`, then the resolver stamps the message type, then `StreamBridge#send(topic, message)`.
- Key handling per overload: the `Object` overload stringifies with `Object#toString()`; the `byte[]` overload passes the key through.
- Payload dispatch by pattern matching: `TypeAwareMessage` and `Map` go to the resolver's `writeMessageType`; anything else throws `IllegalArgumentException`.
- Debug logs the outgoing message as JSON with sensitive fields masked (`JsonUtils`).

## Quick Start

```java
import guru.nicks.commons.messaging.impl.KafkaMessagePublisherServiceImpl;
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.cloud.stream.function.StreamBridge;

StreamBridge streamBridge = /* injected */;
MessagePublisherService publisher = new KafkaMessagePublisherServiceImpl(
        streamBridge, new ObjectMapper());

publisher.publish("orders", payload, "order-1", NoOpMessageTypeResolver.INSTANCE);
```

In a Spring Boot app, prefer injecting `MessagePublisherService` — the starter builds this bean for you.

## Examples

### Bean creation (what the auto-configuration does)

```java
import guru.nicks.commons.messaging.impl.KafkaMessagePublisherServiceImpl;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.cloud.stream.function.StreamBridge;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MessagingConfig {

    @Bean
    public MessagePublisherService messagePublisherService(StreamBridge streamBridge,
            ObjectMapper objectMapper) {
        return new KafkaMessagePublisherServiceImpl(streamBridge, objectMapper);
    }
}
```

### Payload handling rules

The type-stamping step pattern-matches on the payload class:

```java
// TypeAwareMessage payload: resolver reads the type from getType()
publisher.publish("orders", orderCreatedMessage, key, resolver);

// Map payload: resolver reads the type from the configured payload field
publisher.publish("orders", payloadMap, key, resolver);

// Anything else -> IllegalArgumentException before anything is sent
publisher.publish("orders", "just a string", key, resolver);
```

Both accepted variants require *mutable* maps internally — the resolver writes into the payload/header maps before sending, which is why raw `MessageHeaders` (immutable) are deliberately not used.

### Message key encoding

```java
// Object overload: toString() + UTF-8 bytes
publisher.publish("orders", payload, 42L, resolver);

// byte[] overload: already-encoded key, sent as is
byte[] key = "42".getBytes(java.nio.charset.StandardCharsets.UTF_8);
publisher.publish("orders", payload, key, resolver);
```

A non-null key is placed into the `KafkaHeaders.KEY` header (it is not added to the payload); `null` omits the header entirely.

## Notes

- **Why bytes:** keys are converted to `byte[]` up-front to avoid Kafka's `SerializationException` when the producer is configured with `ByteArraySerializer`.
- **Validation:** `topic` must be non-blank and `payload` non-null; violations are raised by `ValiDsl` checks before serialization.
- **Sensitive-data safety:** the debug log line serializes the message and passes it through `JsonUtils` masking — raw payloads never hit the logs unmasked; if serialization for logging fails, a fallback warning is logged instead.
- **Destination resolution:** `StreamBridge#send(String, Object)` resolves the topic at runtime; there is no per-call binding configuration here.
- Replace this bean by declaring any `MessagePublisherService` bean — the auto-configuration is `@ConditionalOnMissingBean`.

## See Also

- [MessagePublisherService](../service/MessagePublisherService.md) — the interface (primary API page)
- [CommonsMessagingAutoConfiguration](../config/CommonsMessagingAutoConfiguration.md) — bean registration
- [MessageTypeResolver](../resolver/MessageTypeResolver.md) — type-stamping contract
- [NoOpMessageTypeResolver](NoOpMessageTypeResolver.md) — the do-nothing resolver
- Cucumber tests: [KafkaMessagePublisherService.feature](../../../../../../src/test/resources/cucumber/KafkaMessagePublisherService.feature)
- [Module README](../../../../../../README.md)
