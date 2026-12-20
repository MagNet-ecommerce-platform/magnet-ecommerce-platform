
# Order and Payment Processing Architecture

## 1. Purpose

This document defines the target order and payment processing architecture for the MagNet eCommerce Platform.

It describes the customer checkout process, inventory reservation, order lifecycle, payment processing, event communication, failure handling, and transaction consistency.

The architecture is designed to support reliable, secure, scalable, and traceable eCommerce transactions.

## 2. Architecture Principles

- Each microservice owns its business logic and data.
- REST APIs handle synchronous operations.
- Apache Kafka supports asynchronous communication.
- All critical operations must be idempotent.
- Payment processing must be secure and auditable.
- Inventory must be reserved before payment completion.
- Distributed transactions must use Saga-based coordination.
- Failed operations must support compensation and recovery.
- Transaction events should use the Transactional Outbox Pattern.

## 3. Participating Microservices

| Service | Responsibility |
|---|---|
| API Gateway | Routes and secures incoming requests |
| Identity Service | Authentication and authorization |
| Cart Service | Manages shopping carts |
| Checkout Service | Coordinates checkout |
| Inventory Service | Manages stock and reservations |
| Order Service | Manages order lifecycle |
| Payment Service | Coordinates payment transactions |
| Notification Service | Sends customer notifications |
| Fulfillment Service | Manages delivery and shipment |

## 4. High-Level Checkout Workflow

1. Customer adds products to the shopping cart.
2. Customer initiates checkout.
3. Checkout Service validates the cart and customer information.
4. Inventory Service checks stock availability.
5. Inventory Service reserves the required products.
6. Order Service creates an order with PENDING_PAYMENT status.
7. Payment Service initiates payment with the selected payment provider.
8. Payment provider processes the payment.
9. Payment Service receives the payment result or provider webhook.
10. Order Service updates the order status.
11. Inventory reservation is confirmed.
12. OrderCreated and PaymentSucceeded events are published.
13. Fulfillment Service begins order fulfillment.
14. Notification Service informs the customer.

## 5. Order and Payment Sequence

```mermaid
sequenceDiagram
    actor Customer
    participant Cart as Cart Service
    participant Checkout as Checkout Service
    participant Inventory as Inventory Service
    participant Order as Order Service
    participant Payment as Payment Service
    participant Provider as Payment Provider
    participant Kafka

    Customer->>Cart: Add products
    Customer->>Checkout: Initiate checkout
    Checkout->>Cart: Validate cart
    Checkout->>Inventory: Reserve stock
    Inventory-->>Checkout: Reservation confirmed
    Checkout->>Order: Create pending order
    Order-->>Checkout: Order ID
    Checkout->>Payment: Initiate payment
    Payment->>Provider: Payment request
    Provider-->>Payment: Payment result
    Payment->>Kafka: Publish payment event
    Kafka-->>Order: Payment result event
    Order->>Kafka: Publish order event
    Kafka-->>Customer: Notification event
```

## 6. Order Lifecycle

The order lifecycle includes:

- PENDING: Order initiated.
- PENDING_PAYMENT: Awaiting payment.
- CONFIRMED: Payment successfully confirmed.
- PROCESSING: Order is being prepared.
- SHIPPED: Order dispatched.
- DELIVERED: Order delivered.
- CANCELLED: Order cancelled.
- PAYMENT_FAILED: Payment unsuccessful.
- REFUND_PENDING: Refund initiated.
- REFUNDED: Refund completed.

Actual status transitions must be controlled by the Order Service.

## 7. Payment Processing

The Payment Service acts as an integration boundary between MagNet and external payment providers.

Responsibilities include:

- Payment initiation.
- Payment authorization and confirmation.
- Provider response handling.
- Webhook verification.
- Payment status tracking.
- Refund initiation and tracking.
- Payment transaction reconciliation.

Payment providers may include banks, payment gateways, mobile money services, or other supported payment platforms.

MagNet must not store raw card numbers, CVVs, or other sensitive card authentication data. Use a compliant payment provider and tokenization where applicable.

## 8. Distributed Transaction Management

MagNet will use the Saga Pattern to coordinate distributed checkout operations.

The Checkout Service will initially act as the Saga orchestrator.

### Successful transaction

1. Reserve inventory.
2. Create pending order.
3. Process payment.
4. Confirm order.
5. Confirm inventory reservation.
6. Start fulfillment.

### Failed transaction

If payment fails:

1. Mark payment as failed.
2. Update the order status.
3. Release the inventory reservation.
4. Notify the customer.

If payment succeeds but order confirmation fails, the system must reconcile the transaction and, where necessary, initiate a refund as a compensating action.

## 9. Reliability and Resilience

### Idempotency

Every checkout and payment initiation request must support an idempotency key.

Repeated requests must not create duplicate orders or charge customers more than once.

### Inventory Reservation Expiration

Inventory reservations must have an expiration time.

Expired reservations must be released automatically when payment is not completed within the configured period.

### Transactional Outbox

Critical database updates and corresponding event records should be written in the same local database transaction.

An outbox publisher then delivers those events to Kafka, preventing database and message publication inconsistencies.

### Retry and Failure Handling

- Use bounded retries with exponential backoff.
- Apply timeouts to external payment requests.
- Use dead-letter topics for messages that repeatedly fail.
- Handle duplicate and out-of-order events safely.
- Reconcile uncertain payment outcomes with the provider before retrying a charge.
- Maintain transaction audit records.

## 10. Security Requirements

- HTTPS for all external communication.
- OAuth2/OIDC-based authentication.
- Role-based authorization.
- Secure payment provider credentials.
- Verified payment webhooks.
- Request validation and rate limiting.
- Secure secrets management.
- Audit logging for payment and order operations.
- No storage of sensitive card authentication data.

## 11. Observability

The platform should provide visibility into:

- Checkout success and failure rates.
- Payment success and failure rates.
- Payment processing latency.
- Inventory reservation failures.
- Order processing delays.
- Kafka message processing failures.
- Payment reconciliation exceptions.

Prometheus, Grafana, Loki, and OpenTelemetry are proposed observability technologies.

## 12. Implementation Status

This document describes the target architecture for the MagNet eCommerce Platform.

The implementation status of each workflow, integration, and reliability mechanism must be updated as development progresses.
