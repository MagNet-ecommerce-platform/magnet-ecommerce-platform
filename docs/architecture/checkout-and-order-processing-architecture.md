
# Checkout and Order Processing Architecture

## 1. Purpose

This document defines the Checkout and Order Processing Architecture of the MagNet eCommerce Platform.

It describes how customers proceed from shopping cart validation to order creation, inventory reservation, payment processing, order confirmation, and fulfillment.

The architecture establishes service responsibilities, transaction coordination, failure handling, API contracts, business rules, and integration patterns.

## 2. Architecture Objectives

- Provide a secure checkout process.
- Validate customer shopping carts.
- Calculate authoritative order prices.
- Apply eligible promotions.
- Reserve inventory.
- Create customer orders.
- Initiate payment transactions.
- Confirm successful orders.
- Handle payment failures.
- Release inventory when checkout fails.
- Support order cancellation and refunds.
- Maintain transaction consistency across microservices.
- Provide reliable order processing and reconciliation.

## 3. Service Responsibilities

### 3.1 Checkout Service

Checkout Service coordinates the purchasing workflow.

Responsibilities:

- Receive checkout requests.
- Validate customer identity.
- Retrieve and validate cart information.
- Coordinate pricing and promotion validation.
- Coordinate inventory reservation.
- Initiate order creation.
- Coordinate payment initiation.
- Track checkout workflow state.
- Handle failed operations.
- Initiate compensating transactions.
- Coordinate checkout completion.

Checkout Service should not directly access the databases of other microservices.

### 3.2 Order Service

Order Service manages:

- Order creation.
- Order details.
- Order status.
- Order history.
- Order cancellation.
- Order confirmation.
- Order lifecycle events.

### 3.3 Inventory Service

Inventory Service manages:

- Stock availability.
- Inventory reservation.
- Reservation expiration.
- Inventory release.
- Stock adjustment.
- Inventory confirmation.

### 3.4 Payment Service

Payment Service manages:

- Payment initiation.
- Payment provider integration.
- Payment status.
- Payment callbacks and webhooks.
- Payment verification.
- Refund processing.
- Payment reconciliation.

### 3.5 Pricing and Promotion Services

These services manage:

- Product pricing.
- Discount eligibility.
- Promotion rules.
- Coupon validation.
- Final pricing calculations.

## 4. High-Level Architecture

```mermaid
flowchart TD
    CUSTOMER[Customer]
    STOREFRONT[Storefront]
    GATEWAY[API Gateway]

    CHECKOUT[Checkout Service]
    CART[Shopping Cart Service]
    PRODUCT[Product Service]
    INVENTORY[Inventory Service]
    PRICING[Pricing Service]
    PROMOTION[Promotion Service]
    ORDER[Order Service]
    PAYMENT[Payment Service]
    FULFILLMENT[Fulfillment Service]

    KAFKA[Apache Kafka]

    CUSTOMER --> STOREFRONT
    STOREFRONT --> GATEWAY
    GATEWAY --> CHECKOUT

    CHECKOUT --> CART
    CHECKOUT --> PRODUCT
    CHECKOUT --> INVENTORY
    CHECKOUT --> PRICING
    CHECKOUT --> PROMOTION
    CHECKOUT --> ORDER
    CHECKOUT --> PAYMENT

    ORDER --> KAFKA
    PAYMENT --> KAFKA
    INVENTORY --> KAFKA
    KAFKA --> FULFILLMENT
```

Checkout Service coordinates the workflow.

Each microservice owns its own data and business operations.

## 5. Checkout Business Workflow

The proposed checkout process:

1. Customer selects Checkout.
2. Checkout Service receives the request.
3. Customer identity is validated.
4. Shopping Cart Service provides the current cart.
5. Product Service validates product and variant information.
6. Pricing Service calculates authoritative prices.
7. Promotion Service validates applicable discounts.
8. Checkout Service calculates the final checkout summary.
9. Customer confirms the order.
10. Inventory Service reserves stock.
11. Order Service creates a pending-payment order.
12. Payment Service initiates payment.
13. Payment provider processes the transaction.
14. Payment result is verified.
15. Order Service confirms successful payment.
16. Inventory reservation is committed according to the inventory workflow.
17. Checkout completes.
18. Fulfillment Service receives the confirmed order.
19. Notification Service informs the customer.

## 6. Checkout Workflow Diagram

```mermaid
flowchart TD
    START([Customer Starts Checkout])
    CART[Retrieve Cart]
    VALIDATE[Validate Products and Quantities]
    PRICE[Calculate Price and Promotions]
    CONFIRM{Customer Confirms?}
    RESERVE[Reserve Inventory]
    ORDER[Create Pending Payment Order]
    PAYMENT[Initiate Payment]
    RESULT{Payment Successful?}
    CONFIRM_ORDER[Confirm Order]
    FULFILL[Initiate Fulfillment]
    RELEASE[Release Inventory]
    CANCEL[Cancel or Fail Order]
    END([Checkout Completed])

    START --> CART
    CART --> VALIDATE
    VALIDATE --> PRICE
    PRICE --> CONFIRM
    CONFIRM -->|No| END
    CONFIRM -->|Yes| RESERVE
    RESERVE --> ORDER
    ORDER --> PAYMENT
    PAYMENT --> RESULT
    RESULT -->|Yes| CONFIRM_ORDER
    CONFIRM_ORDER --> FULFILL
    FULFILL --> END
    RESULT -->|No| RELEASE
    RELEASE --> CANCEL
```

If any critical step fails, Checkout Service must determine whether to retry, compensate, or initiate reconciliation.

## 7. Checkout Data Model

Recommended checkout fields:

| Field | Description |
|---|---|
| id | Checkout identifier |
| customer_id | Customer identifier |
| cart_id | Shopping cart identifier |
| order_id | Associated order identifier |
| status | Checkout status |
| currency | Transaction currency |
| subtotal | Items subtotal |
| discount_amount | Applied discounts |
| tax_amount | Calculated taxes |
| shipping_amount | Delivery charge |
| total_amount | Final checkout amount |
| idempotency_key | Unique request key |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Example checkout statuses:

- INITIATED.
- VALIDATING.
- INVENTORY_RESERVED.
- ORDER_CREATED.
- PAYMENT_PENDING.
- COMPLETED.
- FAILED.
- CANCELLED.
- COMPENSATING.
- RECONCILIATION_REQUIRED.

## 8. Order Data Model

Recommended order fields:

| Field | Description |
|---|---|
| id | Unique order identifier |
| order_number | Human-readable order number |
| customer_id | Customer identifier |
| checkout_id | Checkout identifier |
| status | Order status |
| currency | Order currency |
| subtotal | Items subtotal |
| discount_amount | Discount amount |
| tax_amount | Tax amount |
| shipping_amount | Shipping amount |
| total_amount | Final order amount |
| created_at | Order creation timestamp |
| updated_at | Last update timestamp |

Order items should preserve purchase-time snapshots.

Recommended order item fields:

- id.
- order_id.
- product_id.
- variant_id.
- sku.
- product_name.
- quantity.
- unit_price.
- discount_amount.
- tax_amount.
- line_total.

Order history must not change when catalogue product information changes.

## 9. Order Lifecycle

Proposed order statuses:

- PENDING_PAYMENT.
- CONFIRMED.
- PROCESSING.
- READY_FOR_SHIPMENT.
- SHIPPED.
- DELIVERED.
- CANCELLED.
- PAYMENT_FAILED.
- REFUND_PENDING.
- REFUNDED.

Example:

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT
    PENDING_PAYMENT --> CONFIRMED
    PENDING_PAYMENT --> PAYMENT_FAILED
    PENDING_PAYMENT --> CANCELLED

    CONFIRMED --> PROCESSING
    PROCESSING --> READY_FOR_SHIPMENT
    READY_FOR_SHIPMENT --> SHIPPED
    SHIPPED --> DELIVERED

    CONFIRMED --> CANCELLED
    PROCESSING --> CANCELLED

    CANCELLED --> REFUND_PENDING
    REFUND_PENDING --> REFUNDED
```

Actual transitions must be validated against business rules.

For example, an order that has already shipped should not be cancelled using the same process as an unpaid order.

## 10. Inventory Reservation

Inventory must be reserved before payment processing begins.

Proposed process:

1. Checkout requests inventory reservation.
2. Inventory Service validates available quantity.
3. Inventory Service creates a reservation.
4. Reservation receives a unique identifier.
5. Reservation has an expiration timestamp.
6. Checkout proceeds to order and payment processing.

Example:

```json
{
  "reservationId": "reservation-uuid",
  "orderId": "order-uuid",
  "status": "RESERVED",
  "expiresAt": "2026-12-20T12:30:00Z"
}
```

Inventory Service must prevent overselling using appropriate atomic stock operations or transactional locking.

The reservation should be confirmed or released through explicit inventory operations.

## 11. Payment Processing

Payment Service should support multiple payment providers through a provider integration abstraction.

Potential payment methods:

- Bank card.
- Bank transfer.
- Mobile money.
- Digital wallet.
- Payment gateway.
- Other supported payment methods.

Payment lifecycle:

- INITIATED.
- PENDING.
- AUTHORIZED.
- SUCCEEDED.
- FAILED.
- CANCELLED.
- REFUND_PENDING.
- REFUNDED.

The exact payment flow depends on the selected provider.

For providers supporting authorization and capture, the platform may reserve funds during authorization and capture according to order and fulfillment policy.

For providers that support only immediate payment, the platform must define suitable compensation and reconciliation behavior.

Never assume that a timeout means payment failed. The provider may have completed the transaction without the application receiving the response.

## 12. Saga Transaction Pattern

Checkout involves multiple independent microservices.

A traditional database transaction cannot safely cover all participating services.

The platform should implement an orchestration-based Saga.

Example:

| Step | Operation | Failure Compensation |
|---|---|---|
| 1 | Validate cart | Stop checkout |
| 2 | Calculate price | Stop checkout |
| 3 | Reserve inventory | Release reservation if needed |
| 4 | Create pending order | Cancel or mark failed |
| 5 | Initiate payment | Verify payment outcome |
| 6 | Confirm order | Reconcile or initiate refund if required |
| 7 | Complete checkout | Retry or reconcile |

Compensating operations must be idempotent.

The Saga should have a durable state so that a service restart does not lose the checkout workflow.

## 13. Idempotency

Checkout and payment operations must support idempotency.

Example:

```text
Idempotency-Key: checkout-unique-request-id
```

The same request should not create duplicate orders or charge customers multiple times.

Idempotency requirements:

- Unique request keys.
- Persisted operation results.
- Defined key expiration.
- Duplicate request detection.
- Provider-side idempotency where supported.
- Idempotent event consumers.

## 14. Failure Handling and Reconciliation

Important failure scenarios:

### Inventory Reservation Failure

- Stop checkout.
- Return unavailable item details.
- Do not initiate payment.

### Order Creation Failure

- Release inventory reservation.
- Record checkout failure.
- Retry only when safe.

### Payment Timeout

- Mark payment as pending verification.
- Query the payment provider or await a verified callback.
- Do not immediately release stock or create a second payment.

### Payment Failure

- Mark payment failed after verification.
- Cancel or fail the pending order.
- Release inventory reservation.

### Payment Succeeded but Order Confirmation Failed

- Keep the workflow in a recoverable state.
- Retry order confirmation.
- Reconcile payment and order records.
- Initiate a refund only when confirmation cannot be recovered and business policy requires it.

### Duplicate Payment Callback

- Detect duplicate provider transaction identifiers.
- Process callbacks idempotently.
- Do not create duplicate order transitions.

## 15. REST API Design

### Checkout APIs

```text
POST /api/v1/checkouts
GET  /api/v1/checkouts/{checkoutId}
POST /api/v1/checkouts/{checkoutId}/confirm
POST /api/v1/checkouts/{checkoutId}/cancel
```

### Order APIs

```text
GET  /api/v1/orders
GET  /api/v1/orders/{orderId}
GET  /api/v1/orders/{orderId}/items
POST /api/v1/orders/{orderId}/cancel
```

### Inventory Reservation APIs

```text
POST /api/v1/inventory/reservations
GET  /api/v1/inventory/reservations/{reservationId}
POST /api/v1/inventory/reservations/{reservationId}/confirm
POST /api/v1/inventory/reservations/{reservationId}/release
```

### Payment APIs

```text
POST /api/v1/payments
GET  /api/v1/payments/{paymentId}
POST /api/v1/payments/{paymentId}/verify
POST /api/v1/payments/{paymentId}/refund
```

Payment provider callbacks must use provider-specific authentication and signature verification.

## 16. Kafka Events

Proposed events:

```text
CheckoutInitiated
CheckoutValidated
InventoryReserved
InventoryReservationFailed
OrderCreated
PaymentInitiated
PaymentSucceeded
PaymentFailed
OrderConfirmed
OrderCancelled
InventoryReleased
RefundInitiated
RefundCompleted
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- producer.
- correlationId.
- aggregateId.
- event data.

Use the transactional outbox pattern where database changes and event publication must remain consistent.

Consumers must support duplicate delivery and event retries.

## 17. Database Architecture

Checkout Service:

```text
checkout_database
├── checkouts
├── checkout_items
├── checkout_workflows
├── checkout_operations
└── checkout_idempotency
```

Order Service:

```text
order_database
├── orders
├── order_items
├── order_status_history
├── order_addresses
└── order_audit_history
```

Payment Service:

```text
payment_database
├── payments
├── payment_transactions
├── payment_provider_callbacks
├── refunds
├── payment_reconciliation
└── payment_audit_history
```

Inventory Service:

```text
inventory_database
├── inventory_items
├── inventory_reservations
├── inventory_movements
└── inventory_adjustments
```

Each service owns its database.

## 18. Security Requirements

- Authenticate checkout requests.
- Validate customer ownership.
- Protect payment APIs.
- Use TLS for external and internal communication.
- Store payment provider credentials in secure secrets management.
- Verify provider callback signatures.
- Avoid storing sensitive card information.
- Apply API rate limits.
- Use idempotency keys.
- Audit financial transactions.
- Restrict refund permissions.
- Protect order information.
- Enforce role-based access control.

Where card payments are supported, use a compliant payment provider and assess applicable PCI DSS obligations.

## 19. Monitoring and Observability

Monitor:

- Checkout success rate.
- Checkout failure rate.
- Average checkout duration.
- Inventory reservation failures.
- Payment success and failure rates.
- Pending payment duration.
- Order confirmation failures.
- Refund processing failures.
- Reconciliation backlog.
- Duplicate payment requests.
- Kafka processing delays.

Use:

- Prometheus for metrics.
- Grafana for dashboards.
- Loki for logs.
- OpenTelemetry for tracing.
- Tempo for distributed traces.

Use correlation IDs to trace a checkout across all participating services.

## 20. Testing Strategy

### Functional Testing

- Successful checkout.
- Invalid cart.
- Insufficient inventory.
- Invalid promotion.
- Price change.
- Payment success.
- Payment failure.
- Order cancellation.
- Refund processing.

### Integration Testing

- Checkout and Cart integration.
- Checkout and Product integration.
- Checkout and Inventory integration.
- Checkout and Pricing integration.
- Checkout and Promotion integration.
- Checkout and Order integration.
- Checkout and Payment integration.

### Reliability Testing

- Payment provider timeout.
- Duplicate callbacks.
- Kafka consumer failure.
- Service restart during checkout.
- Redis outage.
- Database outage.
- Recovery of pending Saga workflows.

### Performance Testing

- Concurrent checkout requests.
- High order creation volume.
- Inventory reservation contention.
- Payment callback throughput.
- End-to-end checkout latency.

## 21. Implementation Roadmap

1. Establish Checkout Service.
2. Establish Order Service.
3. Define checkout and order data models.
4. Implement checkout validation.
5. Integrate Shopping Cart Service.
6. Integrate Product Service.
7. Integrate Pricing and Promotion Services.
8. Implement inventory reservation integration.
9. Implement pending order creation.
10. Integrate Payment Service.
11. Implement Saga orchestration.
12. Implement idempotency.
13. Implement compensation and reconciliation.
14. Implement Kafka events.
15. Add automated tests.
16. Containerize services.
17. Integrate CI/CD and GitOps.

## 22. Implementation Status

This document defines the target Checkout and Order Processing Architecture.

Checkout orchestration, order management, payment integration, inventory reservation, Saga recovery, and reconciliation will be implemented incrementally.
