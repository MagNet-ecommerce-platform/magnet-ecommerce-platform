
# Notification and Communication Architecture

## 1. Purpose

This document defines the Notification and Communication Architecture of the MagNet eCommerce Platform.

It establishes a centralized, scalable, secure, and event-driven notification system responsible for communicating important business events and updates to customers, administrators, employees, and other platform users.

The architecture supports email, SMS, push notifications, and in-app notifications.

## 2. Architecture Objectives

- Provide centralized notification management.
- Support multiple communication channels.
- Enable event-driven notifications.
- Provide reusable notification templates.
- Manage customer notification preferences.
- Support notification scheduling.
- Handle failed notification delivery.
- Provide notification history.
- Support multilingual notifications.
- Maintain delivery status and audit records.
- Integrate with all business microservices.

## 3. Notification Service Responsibilities

The Notification Service owns:

- Notification processing.
- Notification templates.
- Notification preferences.
- Notification scheduling.
- Notification delivery requests.
- Channel provider integrations.
- Notification retry management.
- Notification delivery history.
- Notification status tracking.
- In-app notification management.

It does not own:

- Customer authentication.
- Customer profile information.
- Order lifecycle.
- Payment transactions.
- Product catalogue.
- Inventory records.

These responsibilities remain with their respective microservices.

## 4. High-Level Architecture

```mermaid
flowchart TD
    ORDER[Order Service]
    PAYMENT[Payment Service]
    INVENTORY[Inventory Service]
    FULFILLMENT[Fulfillment Service]
    CUSTOMER[Customer Service]

    KAFKA[Apache Kafka]
    NOTIFICATION[Notification Service]

    TEMPLATE[Template Management]
    PREFERENCE[Preference Management]
    ROUTER[Notification Dispatcher]

    EMAIL[Email Provider]
    SMS[SMS Provider]
    PUSH[Push Provider]
    INAPP[In-App Notifications]

    DB[(Notification Database)]

    ORDER --> KAFKA
    PAYMENT --> KAFKA
    INVENTORY --> KAFKA
    FULFILLMENT --> KAFKA

    KAFKA --> NOTIFICATION
    CUSTOMER --> NOTIFICATION

    NOTIFICATION --> TEMPLATE
    NOTIFICATION --> PREFERENCE
    NOTIFICATION --> ROUTER

    ROUTER --> EMAIL
    ROUTER --> SMS
    ROUTER --> PUSH
    ROUTER --> INAPP

    NOTIFICATION --> DB
```

## 5. Supported Notification Channels

### 5.1 Email Notifications

Email will be used for:

- Customer registration confirmation.
- Email verification.
- Password reset.
- Order confirmation.
- Payment confirmation.
- Invoice delivery.
- Shipment notification.
- Delivery confirmation.
- Refund notification.
- Promotional campaigns where consent exists.

Potential providers:

- SMTP.
- Amazon SES.
- SendGrid.
- Mailgun.

Provider selection will be finalized during implementation.

### 5.2 SMS Notifications

SMS will be used for:

- OTP delivery.
- Order confirmation.
- Payment status.
- Shipment tracking updates.
- Delivery verification.
- Important account notifications.

The platform should support configurable SMS gateway adapters.

### 5.3 Push Notifications

Push notifications will support mobile applications and compatible web applications.

Potential technologies:

- Firebase Cloud Messaging.
- Apple Push Notification Service.
- Web Push.

Examples:

- Order confirmed.
- Payment completed.
- Shipment dispatched.
- Delivery approaching.
- New promotional offer.

### 5.4 In-App Notifications

In-app notifications will provide updates inside the MagNet storefront and administration portal.

Capabilities:

- Notification listing.
- Read/unread status.
- Notification categories.
- Notification timestamps.
- Notification history.
- Notification expiration.

## 6. Event-Driven Notification Processing

The Notification Service will consume business events from Apache Kafka.

Example events:

```text
CustomerRegistered
CustomerEmailVerified
PasswordResetRequested
OrderCreated
OrderConfirmed
OrderCancelled
PaymentSucceeded
PaymentFailed
RefundCompleted
ShipmentDispatched
ShipmentDelivered
DeliveryFailed
InventoryLowStock
PromotionPublished
```

Example workflow:

1. Order Service confirms an order.
2. Order Service publishes OrderConfirmed.
3. Notification Service consumes the event.
4. Notification Service identifies the recipient.
5. Notification preferences are evaluated.
6. The appropriate template is selected.
7. A notification is generated.
8. The selected channel provider is called.
9. Delivery status is recorded.
10. Failed delivery is handled according to retry policy.

## 7. Notification Template Management

Templates should be centrally managed and reusable.

Template examples:

```text
templates/
├── email/
│   ├── welcome.html
│   ├── order-confirmation.html
│   ├── payment-success.html
│   ├── shipment-dispatched.html
│   └── delivery-confirmation.html
├── sms/
│   ├── otp.txt
│   ├── order-confirmation.txt
│   ├── payment-success.txt
│   └── delivery-update.txt
└── push/
    ├── order-confirmation.json
    ├── payment-success.json
    └── shipment-update.json
```

Templates should support:

- Dynamic variables.
- Localization.
- Version management.
- Channel-specific content.
- Validation before activation.

Example:

```text
Hello {{customerName}},

Your order {{orderNumber}} has been confirmed.

Thank you for shopping with MagNet.
```

## 8. Customer Notification Preferences

Customers should be able to configure notification preferences.

Examples:

- Email enabled or disabled.
- SMS enabled or disabled.
- Push enabled or disabled.
- Promotional notification consent.
- Preferred language.
- Preferred communication channel.

Transactional and security notifications may be mandatory where required by business policy or applicable law.

Marketing communications must respect consent and unsubscribe requirements.

## 9. Notification Priority

Proposed notification priorities:

| Priority | Description | Examples |
|---|---|---|
| CRITICAL | Security and urgent events | OTP, account security |
| HIGH | Important transactions | Payment, order confirmation |
| NORMAL | Operational updates | Shipment tracking |
| LOW | General information | Promotional messages |

Priority should influence queue handling and retry policies.

## 10. Notification Status Lifecycle

Proposed statuses:

- CREATED.
- QUEUED.
- PROCESSING.
- SENT.
- DELIVERED.
- FAILED.
- RETRY_PENDING.
- CANCELLED.
- EXPIRED.

Important distinction:

SENT means the provider accepted the request. DELIVERED should only be recorded when reliable provider delivery confirmation is available.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> QUEUED
    QUEUED --> PROCESSING
    PROCESSING --> SENT
    PROCESSING --> FAILED
    SENT --> DELIVERED
    SENT --> FAILED
    FAILED --> RETRY_PENDING
    RETRY_PENDING --> PROCESSING
    QUEUED --> CANCELLED
    QUEUED --> EXPIRED
```

## 11. Database Architecture

The Notification Service owns its notification database.

Recommended tables:

```text
notification_database
├── notifications
├── notification_templates
├── notification_preferences
├── notification_channels
├── notification_delivery_attempts
├── notification_provider_configs
├── notification_schedules
├── notification_subscriptions
└── notification_audit_history
```

Example notification table:

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY,
    recipient_id UUID,
    notification_type VARCHAR(100) NOT NULL,
    channel VARCHAR(30) NOT NULL,
    subject VARCHAR(255),
    content TEXT,
    status VARCHAR(30) NOT NULL,
    priority VARCHAR(20) NOT NULL,
    correlation_id VARCHAR(100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Example delivery attempts table:

```sql
CREATE TABLE notification_delivery_attempts (
    id UUID PRIMARY KEY,
    notification_id UUID NOT NULL,
    provider_name VARCHAR(100),
    attempt_number INTEGER NOT NULL,
    status VARCHAR(30) NOT NULL,
    provider_reference VARCHAR(255),
    error_message TEXT,
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Provider credentials must not be stored as plaintext in the database.

## 12. REST API Design

### Notification Management

```text
POST /api/v1/notifications
GET  /api/v1/notifications
GET  /api/v1/notifications/{id}
POST /api/v1/notifications/{id}/retry
```

### Customer Notifications

```text
GET  /api/v1/customers/me/notifications
PATCH /api/v1/customers/me/notifications/{id}/read
PATCH /api/v1/customers/me/notifications/read-all
```

### Notification Preferences

```text
GET  /api/v1/notification-preferences
PUT  /api/v1/notification-preferences
```

### Template Management

```text
POST /api/v1/notification-templates
GET  /api/v1/notification-templates
GET  /api/v1/notification-templates/{id}
PUT  /api/v1/notification-templates/{id}
```

Administrative endpoints must be protected by appropriate permissions.

## 13. Kafka Topics and Events

Suggested topics:

```text
customer.events
order.events
payment.events
fulfillment.events
inventory.events
notification.events
```

Notification Service should consume relevant business events and publish notification processing results where other services need them.

Example notification event:

```json
{
  "eventId": "uuid",
  "eventType": "NotificationDelivered",
  "eventVersion": 1,
  "occurredAt": "2026-12-20T12:00:00Z",
  "producer": "notification-service",
  "correlationId": "correlation-id",
  "data": {
    "notificationId": "notification-id",
    "channel": "EMAIL",
    "status": "DELIVERED"
  }
}
```

## 14. Retry and Failure Management

The service must handle temporary provider failures.

Recommended practices:

- Configurable retry attempts.
- Exponential backoff.
- Provider-specific timeout configuration.
- Circuit breaker.
- Dead Letter Queue.
- Manual retry where authorized.
- Provider delivery reconciliation.
- Duplicate notification prevention.

Do not retry permanent failures indefinitely.

Sensitive notifications such as OTPs must have expiration controls and must not be delivered after they are no longer valid.

## 15. Idempotency and Duplicate Prevention

Kafka may deliver events more than once.

The Notification Service should:

- Track processed event identifiers.
- Use unique notification business keys.
- Prevent duplicate notifications.
- Make retry operations safe.
- Record provider request references.
- Use transactional outbox for reliable event publication.

## 16. Security Architecture

Security requirements:

- Protect notification APIs.
- Use service-to-service authentication.
- Secure SMTP and SMS credentials.
- Use Vault or an approved secrets-management solution.
- Encrypt communication using TLS.
- Mask sensitive information in logs.
- Protect customer contact details.
- Apply role-based access control.
- Audit administrative actions.
- Apply rate limiting.
- Validate notification templates.
- Prevent unauthorized promotional messaging.

OTP values, passwords, access tokens, and payment credentials must never be written to application logs.

## 17. Monitoring and Observability

Monitor:

- Total notifications.
- Successful notifications.
- Failed notifications.
- Delivery rate by channel.
- Provider response time.
- Retry volume.
- Dead Letter Queue size.
- Kafka consumer lag.
- Notification processing latency.
- Provider availability.

Integrate with:

- Prometheus.
- Grafana.
- Loki.
- OpenTelemetry.
- Alertmanager.

## 18. Testing Strategy

### Unit Testing

- Template rendering.
- Preference evaluation.
- Notification routing.
- Status transitions.
- Retry calculations.
- Idempotency.

### Integration Testing

- Kafka consumers.
- Email provider adapters.
- SMS provider adapters.
- Push provider adapters.
- PostgreSQL.
- Customer Service integration.

### Reliability Testing

- Provider outage.
- Duplicate Kafka event.
- Invalid recipient.
- Kafka consumer restart.
- Database failure.
- Retry exhaustion.
- Delayed provider callback.

## 19. Technology Stack

Proposed technologies:

| Component | Technology |
|---|---|
| Backend | Java 21 |
| Framework | Spring Boot |
| Security | Spring Security |
| Database | PostgreSQL |
| Messaging | Apache Kafka |
| Cache | Redis where required |
| Email | SMTP / selected email provider |
| SMS | Configurable SMS gateway |
| Push | Firebase / APNs |
| Template Engine | Thymeleaf or another approved engine |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Deployment | Helm and Argo CD |
| Monitoring | Prometheus and Grafana |
| Logging | Loki |
| Tracing | OpenTelemetry |

## 20. Implementation Roadmap

1. Establish Notification Service.
2. Configure Spring Boot.
3. Configure PostgreSQL.
4. Implement notification management.
5. Implement template management.
6. Implement email adapter.
7. Implement SMS adapter.
8. Implement push notification adapter.
9. Implement in-app notifications.
10. Implement customer notification preferences.
11. Implement Kafka event consumers.
12. Implement retry and DLQ handling.
13. Implement idempotency.
14. Integrate with Order Service.
15. Integrate with Payment Service.
16. Integrate with Fulfillment Service.
17. Integrate with Customer Service.
18. Implement automated tests.
19. Containerize the service.
20. Integrate CI/CD and GitOps.

## 21. Implementation Status

This document defines the target Notification and Communication Architecture.

The service will be implemented incrementally as part of the MagNet eCommerce Platform development.
