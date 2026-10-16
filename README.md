# Email Service

Kafka-driven email worker. It consumes signup notifications and sends the message through SMTP; it does not expose a REST API in the inspected source.

## Architecture and classes

`SendEmailConsumer` listens to Kafka topic `signup` as consumer group `emailService`, deserializes `EmailDto`, and delegates SMTP delivery to `EmailUtil`. `KafkaConsumerConfig` defines a string consumer factory and listener container factory. `EmailServiceApplication` is the Spring Boot entry point.

## Event contract

The producer serializes a JSON object with `from`, `to`, `subject`, and `body` fields. Example shape (use non-production sample data only):

```json
{"from":"noreply@example.test","to":"student@example.test","subject":"Welcome","body":"Welcome"}
```

The event topic is `signup`; the configured broker is `localhost:9092`; the consumer offset reset is `earliest`.

## Local run

Requires Java 17, Maven (or `mvnw.cmd`), a Kafka broker at `localhost:9092`, and an SMTP account/server. Start Kafka before this consumer, then run:

```powershell
.\mvnw.cmd spring-boot:run
```

Use `.\mvnw.cmd test` for the test task and `.\mvnw.cmd package` to build.

## Important implementation notes

- SMTP credentials and connection details are currently embedded in the consumer implementation. Do not publish, copy, or reuse those values; rotate any exposed credential and move configuration to a secret manager/environment-backed properties.
- `KafkaConsumerConfig` hard-codes the broker and duplicates some `application.properties` settings. Centralize them in Spring configuration.
- Delivery currently runs in the listener method's processing path. Add retry/backoff, a dead-letter topic, structured logs, idempotency, and delivery-status metrics before production use.
- Ensure the configured sender identity is authorized by the SMTP provider. Avoid logging message bodies or personal data.
