# CommonsMessagingAutoConfiguration

`guru.nicks.commons.messaging.config.CommonsMessagingAutoConfiguration` — module `commons-messaging-starter`.

Spring Boot auto-configuration that wires the module's messaging beans. Including this starter on the classpath gives applications a ready-to-use `MessagePublisherService` for Kafka publishing — no manual bean setup needed.

## Overview

- Registers a single bean: `messagePublisherService(StreamBridge, ObjectMapper)` returning a `KafkaMessagePublisherServiceImpl`.
- Guarded by `@ConditionalOnMissingBean(MessagePublisherService.class)` — a user-defined `MessagePublisherService` bean silently replaces the auto-configured one.
- Depends on beans provided by Spring (Cloud Stream's `StreamBridge` and Jackson's `ObjectMapper`); the starter itself defines no `application.properties` keys.
- Receiving side is not auto-configured: listeners are plain beans (`DispatchingMessageListener` subclasses) bound by naming a Spring Cloud Stream binding after them (`spring.cloud.stream.bindings.<binding>-in-0.destination`).

## Quick Start

Add the starter, then inject the publisher anywhere:

```java
import guru.nicks.commons.messaging.impl.NoOpMessageTypeResolver;
import guru.nicks.commons.messaging.service.MessagePublisherService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class NotificationService {

    private final MessagePublisherService messagePublisherService;   // auto-configured

    public void notify(String topic, Object payload) {
        messagePublisherService.publish(topic, payload, null, NoOpMessageTypeResolver.INSTANCE);
    }
}
```

## Examples

### Registered beans

The auto-configuration is equivalent to the following declaration:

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

The `ObjectMapper` bean is the application-wide one — whatever Spring Boot builds from `spring.jackson.*` settings (or any custom `ObjectMapper` bean) is reused here.

### Overriding the publisher

Declare a `MessagePublisherService` bean to swap the implementation — the `@ConditionalOnMissingBean` guard steps aside. The interface has two `publish` overloads, so an anonymous class is the shortest route:

```java
import guru.nicks.commons.messaging.service.MessagePublisherService;
import guru.nicks.commons.messaging.resolver.MessageTypeResolver;
import jakarta.annotation.Nullable;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class CustomPublisherConfig {

    @Bean
    public MessagePublisherService messagePublisherService() {
        return new MessagePublisherService() {

            @Override
            public void publish(String topic, Object payload, @Nullable Object messageKey,
                    MessageTypeResolver messageTypeResolver) {
                // fully custom publishing logic
            }

            @Override
            public void publish(String topic, Object payload, @Nullable byte[] messageKey,
                    MessageTypeResolver messageTypeResolver) {
                // fully custom publishing logic
            }
        };
    }
}
```

### Binding a listener for receiving

Consumption is wired through Spring Cloud Stream: a `Consumer<Message<Map<String, Object>>>` bean (a `DispatchingMessageListener` subclass) named `orderListener` receives from the topic configured under the binding name `orderListener-in-0`:

```yaml
spring:
  cloud:
    stream:
      bindings:
        orderListener-in-0:
          destination: orders
```

The property pattern `spring.cloud.stream.bindings.<binding>-in-0.destination` also drives the module's `@ConditionalOnPropertyNotBlank` idiom for enabling listener beans (see `DispatchingMessageListener`).

## Notes

- **No starter properties:** the class declares no configuration properties; all knobs come from Spring Cloud Stream / Spring Boot themselves.
- **Topic resolution at publish time is via `StreamBridge#send(String, Object)`** — the topic name passed to `publish(...)` must match a destination configured (or dynamically resolvable) in Spring Cloud Stream.
- The auto-configuration only covers *sending*; define listener beans yourself for *receiving*.

## See Also

- [MessagePublisherService](../service/MessagePublisherService.md) — the published bean's API
- [KafkaMessagePublisherServiceImpl](../impl/KafkaMessagePublisherServiceImpl.md) — the implementation being wired
- [DispatchingMessageListener](../listener/DispatchingMessageListener.md) — building the consuming side
- [Module README](../../../../../../README.md)
