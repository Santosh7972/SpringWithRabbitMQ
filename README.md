# SpringWithRabbitMQ

A tiny Spring Boot example that sends and receives messages using RabbitMQ.

This README explains how to run the application locally (localhost), start a RabbitMQ broker, and test the HTTP endpoint that publishes messages to a queue.

## Project highlights
- Java: 17 (see `pom.xml`)
- Build: Maven (wrapper included: `mvnw` / `mvnw.cmd`)
- Spring Boot starter: AMQP (RabbitMQ) and Web MVC
- Queue used in code: `myQueue` (configured in `RabbitConfig`)
- HTTP endpoint: GET `/api/send?msg=<your message>` (implemented in `MessageController`)

## Files of interest
- `src/main/resources/application.properties` — RabbitMQ connection settings (host, port, username, password)
- `src/main/java/com/rabbitmq/SpringWithRabbitMQ/RabbitConfig.java` — declares the `myQueue` queue
- `src/main/java/com/rabbitmq/SpringWithRabbitMQ/MessageProducer.java` — sends messages to `myQueue`
- `src/main/java/com/rabbitmq/SpringWithRabbitMQ/MessageConsumer.java` — listens on `myQueue` and prints received messages
- `src/main/java/com/rabbitmq/SpringWithRabbitMQ/MessageController.java` — exposes HTTP endpoint to send messages

## Prerequisites
- Java 17 (JDK)
- Maven or use the included Maven wrapper
- RabbitMQ broker available at `localhost:5672` (default credentials `guest/guest` in this project)

## Start RabbitMQ locally (recommended: Docker)
If you have Docker installed, run the official RabbitMQ image with the management plugin (exposes UI on 15672):

```powershell
# Run RabbitMQ with the management UI (PowerShell on Windows)
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

Open the management UI at: http://localhost:15672 (username/password: guest/guest)

If you prefer a native install, start your RabbitMQ service and ensure it listens on 5672. Update `src/main/resources/application.properties` if you use different host/credentials.

## Application configuration
The repo already includes these defaults in `src/main/resources/application.properties`:

```
spring.application.name=SpringWithRabbitMQ
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest
```

The application uses Spring Boot's default HTTP port 8080 unless you change it by adding `server.port` in `application.properties`.

## Run the application
From the repository root (Windows PowerShell):

```powershell
# Run using the Maven wrapper
.\mvnw.cmd spring-boot:run

# Or build and run the jar
.\mvnw.cmd package
java -jar target\SpringWithRabbitMQ-0.0.1-SNAPSHOT.jar
```

Or with a system-wide Maven installation:

```powershell
mvn spring-boot:run
```

When the app starts, you should see logs from Spring Boot and the message producer/consumer when messages are sent/received.

## Test the endpoint (send a message)
The app exposes a simple GET endpoint that forwards the `msg` parameter to RabbitMQ.

Example using curl:

```bash
curl "http://localhost:8080/api/send?msg=HelloFromLocal"
```

Example using PowerShell:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/api/send?msg=HelloFromLocal' -Method Get
```

Expected response body (HTTP):

```
Message Sent Successfully
```

Expected console logs (producer & consumer):

- Producer prints: Message Sent: HelloFromLocal
- Consumer prints: Message Received: HelloFromLocal

Note: The consumer runs inside the same Spring Boot application by default (it is annotated with `@RabbitListener`). If you stop the application, the consumer won't receive messages.

## Common troubleshooting
- Connection refused to RabbitMQ: ensure RabbitMQ is running and reachable at the configured host/port. If using Docker, confirm the container is running (`docker ps`) and ports are mapped.
- Authentication errors: verify username/password in `application.properties` (defaults are `guest/guest`).
- Port conflicts: if 8080 is in use, set `server.port` in `application.properties`.
- Messages not printed: confirm the queue name `myQueue` matches (see `RabbitConfig`).

## Customization
- Change queue name: update `RabbitConfig.queue()` and where `convertAndSend` is invoked in `MessageProducer`.
- Send different payload types: `RabbitTemplate.convertAndSend` can send complex objects if you configure message converters.

## Build artifact
The built jar is located at `target/SpringWithRabbitMQ-0.0.1-SNAPSHOT.jar` after running the `package` goal.

## Requirements coverage
- Provide a local README with localhost/run instructions: Done

---
If you want, I can also:
- Add a short example that publishes JSON messages
- Add a health endpoint or change the default port
- Add a small integration test that uses an embedded/test RabbitMQ container

If you'd like any of those, tell me which one and I'll add it.
