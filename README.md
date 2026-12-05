# [Nicks.Guru](https://nicks.guru) Commons Messaging Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/messaging-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/messaging-starter?label=&color=orange&cacheSeconds=10800)

Starter for sending and receiving (Kafka) messages.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>guru.nicks.commons</groupId>
        <artifactId>messaging-starter</artifactId>
    </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-messaging-starter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.messaging` — message contracts

| Class                                                                                 | Purpose                                                                                |
|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| [MessageKeyAwareMessage](docs/guru/nicks/commons/messaging/MessageKeyAwareMessage.md) | Payloads that know their Kafka message key (same key → same partition → same consumer) |
| [MessageType](docs/guru/nicks/commons/messaging/MessageType.md)                       | Message type value contract (`getMessageBrokerValue()`) for resolvers and dispatching  |
| [TypeAwareMessage](docs/guru/nicks/commons/messaging/TypeAwareMessage.md)             | Payloads exposing a message type for consumer routing                                  |

#### `guru.nicks.commons.messaging.config` — auto-configuration

| Class                                                                                                              | Purpose                                                            |
|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| [CommonsMessagingAutoConfiguration](docs/guru/nicks/commons/messaging/config/CommonsMessagingAutoConfiguration.md) | Registers the default `MessagePublisherService` bean (overridable) |

#### `guru.nicks.commons.messaging.impl` — implementations

| Class                                                                                                          | Purpose                                                                                     |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [KafkaMessagePublisherServiceImpl](docs/guru/nicks/commons/messaging/impl/KafkaMessagePublisherServiceImpl.md) | Default publisher: payload → JSON map, Kafka key header, type stamping, `StreamBridge` send |
| [NoOpMessageTypeResolver](docs/guru/nicks/commons/messaging/impl/NoOpMessageTypeResolver.md)                   | Resolver for topics without message types: reads as unknown, writes nothing                 |

#### `guru.nicks.commons.messaging.listener` — message consumption

| Class                                                                                                                    | Purpose                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [DispatchingMessageListener](docs/guru/nicks/commons/messaging/listener/DispatchingMessageListener.md)                   | Abstract listener base: log context, masked logging, consumer dispatch, DLQ-friendly rethrow |
| [MessageConsumer](docs/guru/nicks/commons/messaging/listener/MessageConsumer.md)                                         | Typed consumer contract: payload class, listener binding, unknown-type catch-all             |
| [RawMessageConsumer](docs/guru/nicks/commons/messaging/listener/RawMessageConsumer.md)                                   | Consumer variant receiving raw `Map` payloads without deserialization                        |
| [TypeBasedDispatchingMessageListener](docs/guru/nicks/commons/messaging/listener/TypeBasedDispatchingMessageListener.md) | Type-based routing: binds consumers by `TypeAwareMessage` type at startup                    |

#### `guru.nicks.commons.messaging.resolver` — message type resolution

| Class                                                                                                            | Purpose                                                   |
|------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [HeaderBasedMessageTypeResolver](docs/guru/nicks/commons/messaging/resolver/HeaderBasedMessageTypeResolver.md)   | Reads/writes the message type in a message header         |
| [MessageTypeResolver](docs/guru/nicks/commons/messaging/resolver/MessageTypeResolver.md)                         | Contract for detecting/stamping message types on the wire |
| [PayloadBasedMessageTypeResolver](docs/guru/nicks/commons/messaging/resolver/PayloadBasedMessageTypeResolver.md) | Reads/writes the message type in a payload field          |

#### `guru.nicks.commons.messaging.service` — message publishing

| Class                                                                                           | Purpose                                                          |
|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [MessagePublisherService](docs/guru/nicks/commons/messaging/service/MessagePublisherService.md) | Publishing facade: topic + payload + message key + type resolver |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
