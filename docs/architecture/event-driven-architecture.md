
# Event-Driven Architecture

## 1. Purpose

This document defines the target event-driven architecture for the MagNet eCommerce Platform using Apache Kafka.

The architecture enables independent microservices to communicate through asynchronous business events, improving scalability, resilience, loose coupling, and maintainability.

This document describes the proposed architecture. Implementation status will be updated as development progresses.

## 2. Architecture Overview

MagNet will use a hybrid communication model:

- REST APIs for synchronous request-response operations.
- Apache Kafka for asynchronous business events.
- Transactional Outbox Pattern for reliable event publication.
- Consumer groups for scalable event processing.
- Dead-Letter Topics for messages that cannot be processed successfully.

## 3. Kafka Architecture

### Main Components

| Component | Responsibility |
|---|---|
| Kafka Broker | Stores and distributes events |
| Producer | Publishes business events |
| Consumer | Receives and processes events |
| Topic | Logical event stream |
| Partition | Enables parallel processing |
| Consumer Group | Coordinates consumers |
| Schema Registry | Manages event schemas and compatibility |
| Dead-Letter Topic | Stores repeatedly failed messages |

## 4. Proposed Kafka Topics

| Topic | Producer | Consumers |
|---|---|---|
| customer.events | Customer Service | Notification, Analytics |
| product.events | Product Service | Search, Catalog |
| inventory.events | Inventory Service | Order, Notification |
| cart.events | Cart Service | Analytics |
| order.events | Order Service | Fulfillment, Notification |
| payment.events | Payment Service | Order, Notification |
| shipment.events | Fulfillment Service | Order, Notification |
| notification.events | Business Services | Notification Service |
| promotion.events | Promotion Service | Product, Checkout |

Topics should be divided further when different event types require independent retention, access, or processing policies.

## 5. Event Naming Standards

Events should use clear business-oriented names.

Examples:

- CustomerRegistered
- ProductCreated
- ProductUpdated
- InventoryReserved
- InventoryReservationFailed
- InventoryReleased
- OrderCreated
- OrderConfirmed
- OrderCancelled
- PaymentInitiated
- PaymentSucceeded
- PaymentFailed
- RefundInitiated
- RefundCompleted
- ShipmentCreated
- ShipmentDelivered

Event names should describe something that has happened, rather than a command that a consumer must execute.

## 6. Example Event Structure

```json
{
  "eventId": "unique-event-id",
  "eventType": "OrderCreated",
  "eventVersion": 1,
  "occurredAt": "2026-12-20T10:00:00Z",
  "producer": "order-service",
  "correlationId": "checkout-transaction-id",
  "aggregateId": "order-12345",
  "data": {
    "orderId": "order-12345",
    "customerId": "customer-100",
    "totalAmount": 2500,
    "currency": "ETB",
    "status": "PENDING_PAYMENT"
  }
}
```

The event envelope provides traceability, versioning, and correlation across services.

Do not publish passwords, access tokens, card security codes, or unnecessary personal information in Kafka events.

## 7. Event-Driven Communication Flow

### Example: Successful Payment

1. Payment Service receives payment confirmation.
2. Payment Service updates its payment database.
3. Payment Service records a PaymentSucceeded event in its outbox.
4. Outbox publisher sends the event to Kafka.
5. Order Service consumes the event.
6. Order Service confirms the order.
7. Order Service publishes OrderConfirmed.
8. Fulfillment Service consumes OrderConfirmed and begins fulfillment.
9. Notification Service consumes the event and notifies the customer.

### Architecture Diagram

```mermaid
flowchart TD
    P[Payment Service]
    O[(Payment Database)]
    OB[Transactional Outbox]
    K[(Apache Kafka)]
    OS[Order Service]
    FS[Fulfillment Service]
    NS[Notification Service]

    P --> O
    P --> OB
    OB --> K
    K --> OS
    OS --> K
    K --> FS
    K --> NS
```

## 8. Kafka Reliability and Resilience

### Message Delivery

- Use durable topic configurations.
- Configure appropriate replication factors.
- Use producer acknowledgments and suitable retry settings.
- Enable idempotent producers.
- Commit consumer offsets only after successful processing.
- Make consumer operations idempotent because messages may be delivered more than once.

### Retry Mechanism

Failed message processing should use controlled retry policies.

Recommended approach:

1. Retry temporary failures with exponential backoff.
2. Apply a maximum retry count.
3. Move repeatedly failing events to a Dead-Letter Topic.
4. Record the failure reason and correlation ID.
5. Support controlled replay after the underlying problem is resolved.

### Dead-Letter Topics

Examples:

- order.events.dlq
- payment.events.dlq
- inventory.events.dlq

Dead-letter messages should be monitored and reviewed. They must not be silently discarded.

## 9. Event Ordering and Idempotency

Kafka guarantees ordering within a partition, not across all partitions.

For events associated with the same order, use orderId as the message key where appropriate.

Consumers must:

- Detect duplicate event IDs.
- Handle repeated deliveries safely.
- Validate event versions.
- Avoid processing invalid state transitions.
- Handle events arriving after a related operation has already completed.

## 10. Event Schema Management

MagNet should adopt a consistent event schema management strategy.

Recommended practices:

- Use JSON Schema or Avro.
- Introduce schema versioning.
- Maintain backward compatibility where possible.
- Avoid removing or changing existing fields without a migration strategy.
- Validate events before publication and consumption.
- Document event ownership.

A Schema Registry may be introduced to centrally manage schemas.

## 11. Security

- Authenticate Kafka clients.
- Use TLS encryption for communication.
- Apply topic-level access control.
- Restrict producer and consumer permissions.
- Protect credentials through secure secrets management.
- Avoid publishing sensitive customer and payment information.
- Maintain audit records for administrative access.

## 12. Monitoring and Observability

Monitor:

- Consumer lag.
- Message processing latency.
- Producer failures.
- Consumer failures.
- Broker availability.
- Under-replicated partitions.
- Dead-letter topic volume.
- Retry rates.
- Event throughput.

Proposed monitoring stack:

- Prometheus
- Grafana
- Loki
- OpenTelemetry

## 13. Implementation Strategy

### Development Phase

- Establish Kafka locally using Docker.
- Define initial topic naming conventions.
- Implement a sample producer and consumer.
- Establish event envelope standards.
- Test event publishing and consumption.

### Integration Phase

- Integrate Order Service.
- Integrate Payment Service.
- Integrate Inventory Service.
- Implement transactional outbox.
- Introduce retry and dead-letter handling.

### Production Readiness

- Configure replication and fault tolerance.
- Apply authentication and encryption.
- Configure monitoring and alerting.
- Test broker and consumer recovery.
- Establish event retention and replay procedures.

## 14. Implementation Status

This document describes the target event-driven architecture for MagNet.

Individual Kafka topics, producers, consumers, schemas, and reliability mechanisms should be marked as planned, in development, implemented, or tested as development progresses.
