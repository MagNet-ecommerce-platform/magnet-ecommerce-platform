
# Payment Management Architecture

## 1. Purpose

This document defines the Payment Management Architecture of the MagNet eCommerce Platform.

It establishes payment processing responsibilities, supported payment methods, payment provider integration, transaction management, payment verification, refunds, reversals, reconciliation, security, and integration with other microservices.

## 2. Architecture Objectives

- Support multiple payment methods.
- Support multiple external payment providers.
- Initiate customer payments securely.
- Verify payment results.
- Maintain accurate payment records.
- Prevent duplicate payment processing.
- Support payment callbacks and webhooks.
- Support refunds and reversals.
- Reconcile payment transactions.
- Protect sensitive payment information.
- Provide payment transaction audit trails.
- Integrate with Checkout and Order Services.

## 3. Payment Service Responsibilities

Payment Service manages:

- Payment initiation.
- Payment authorization.
- Payment capture where supported.
- Payment transaction records.
- Payment provider integration.
- Payment status management.
- Payment verification.
- Payment callbacks and webhooks.
- Refund requests.
- Reversal requests.
- Payment reconciliation.
- Payment transaction history.
- Payment-related audit records.

Payment Service does not own:

- Customer shopping carts.
- Product catalogue.
- Inventory stock.
- Order lifecycle.
- Promotion campaign definitions.

These responsibilities belong to their respective microservices.

## 4. Supported Payment Methods

The architecture should support multiple payment methods through configurable payment providers.

Potential payment methods:

- Bank cards.
- Bank transfers.
- Mobile money.
- Digital wallets.
- Payment gateways.
- Other locally supported payment methods.

Actual providers and supported methods will be selected during implementation.

## 5. High-Level Architecture

```mermaid id="q8d7sp"
flowchart TD
    CUSTOMER[Customer]
    STOREFRONT[Storefront / Mobile App]
    GATEWAY[API Gateway]

    CHECKOUT[Checkout Service]
    PAYMENT[Payment Service]

    ADAPTER[Payment Provider Adapter]

    BANK[Bank Payment Provider]
    WALLET[Digital Wallet Provider]
    GATEWAY_PROVIDER[External Payment Gateway]

    DB[(Payment Database)]
    KAFKA[Apache Kafka]

    ORDER[Order Service]
    NOTIFICATION[Notification Service]

    CUSTOMER --> STOREFRONT
    STOREFRONT --> GATEWAY
    GATEWAY --> CHECKOUT
    CHECKOUT --> PAYMENT

    PAYMENT --> ADAPTER

    ADAPTER --> BANK
    ADAPTER --> WALLET
    ADAPTER --> GATEWAY_PROVIDER

    PAYMENT --> DB
    PAYMENT --> KAFKA

    KAFKA --> ORDER
    KAFKA --> NOTIFICATION
```

Payment Service uses a provider adapter layer to isolate provider-specific implementation details.

## 6. Payment Processing Workflow

Proposed payment workflow:

1. Customer confirms checkout.
2. Checkout Service requests payment initiation.
3. Payment Service validates the request.
4. Payment Service creates a payment transaction.
5. Payment Service selects the configured provider.
6. Provider adapter sends the payment request.
7. Payment provider processes the transaction.
8. Provider returns an initial response.
9. Payment Service records the response.
10. Payment status is verified using a trusted provider response or callback.
11. Payment Service updates the transaction status.
12. Payment Service publishes a payment event.
13. Order Service receives the verified payment result.
14. Order Service confirms or updates the order.

A payment provider's initial acceptance response must not automatically be treated as successful settlement.

## 7. Payment Lifecycle

Proposed payment statuses:

- CREATED.
- INITIATED.
- PENDING.
- AUTHORIZED.
- SUCCEEDED.
- FAILED.
- CANCELLED.
- EXPIRED.
- REFUND_PENDING.
- PARTIALLY_REFUNDED.
- REFUNDED.
- REVERSED.

The actual status transitions depend on provider capabilities.

Example:

```mermaid id="a6wz8p"
stateDiagram-v2
    [*] --> CREATED
    CREATED --> INITIATED
    INITIATED --> PENDING
    PENDING --> AUTHORIZED
    PENDING --> SUCCEEDED
    PENDING --> FAILED
    PENDING --> EXPIRED
    AUTHORIZED --> SUCCEEDED
    AUTHORIZED --> CANCELLED
    SUCCEEDED --> REFUND_PENDING
    REFUND_PENDING --> PARTIALLY_REFUNDED
    REFUND_PENDING --> REFUNDED
    SUCCEEDED --> REVERSED
```

Payment status and order status must be managed separately.

## 8. Payment Data Model

Recommended payment fields:

| Field | Description |
|---|---|
| id | Unique payment identifier |
| order_id | Associated order identifier |
| customer_id | Customer identifier |
| provider_id | Payment provider identifier |
| provider_reference | Provider transaction reference |
| amount | Payment amount |
| currency | Transaction currency |
| payment_method | Selected payment method |
| status | Payment status |
| idempotency_key | Unique request key |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Use NUMERIC for monetary amounts.

Never use floating-point values for financial calculations.

## 9. Payment Provider Integration

Payment Service should use a provider abstraction.

Example:

```text
Payment Service
    |
    Payment Provider Interface
    |
    +-- Bank Payment Adapter
    |
    +-- Wallet Payment Adapter
    |
    +-- Card Payment Adapter
    |
    +-- Payment Gateway Adapter
```

A common provider interface may define:

```java
public interface PaymentProvider {

    PaymentInitiationResult initiatePayment(
        PaymentRequest request
    );

    PaymentVerificationResult verifyPayment(
        String providerReference
    );

    RefundResult refundPayment(
        RefundRequest request
    );
}
```

Provider adapters should translate common MagNet payment requests into provider-specific API requests.

They should also normalize provider responses into internal payment statuses.

## 10. Payment Authorization and Capture

Where supported by the provider, the payment lifecycle may separate authorization and capture.

Authorization:

- Confirms that the payment method can fund the transaction.
- May place a hold on the customer's funds.

Capture:

- Requests collection of the authorized amount.

The platform should select an appropriate capture policy based on fulfillment and provider requirements.

Not all providers support separate authorization and capture.

## 11. Payment Callback and Webhook Management

External payment providers may notify MagNet about transaction status changes.

Webhook processing:

1. Provider sends a callback.
2. Payment Service receives the request.
3. Provider signature is verified.
4. Callback authenticity and timestamp are validated.
5. Duplicate callback detection is performed.
6. Provider transaction reference is validated.
7. Payment status is updated.
8. Payment event is published.
9. Provider receives an appropriate acknowledgment.

Security requirements:

- HTTPS only.
- Signature verification.
- Replay protection.
- Duplicate event detection.
- Strict payload validation.
- Request size limits.
- Secure callback logging.

Never trust an unauthenticated payment callback.

## 12. Payment Verification

Payment status should be verified using trusted provider evidence.

Verification methods may include:

- Signed provider callbacks.
- Provider transaction inquiry APIs.
- Authenticated provider status responses.
- Provider settlement reports.

If a payment request times out:

- Do not automatically mark it failed.
- Keep the transaction in a pending verification state.
- Query the provider where supported.
- Wait for an authenticated callback where appropriate.
- Reconcile unresolved transactions.

This prevents duplicate charges.

## 13. Idempotency and Duplicate Payment Prevention

Payment initiation must support idempotency.

Example request header:

```text
Idempotency-Key: unique-payment-request-id
```

Requirements:

- Unique idempotency keys.
- Persistent request records.
- Duplicate request detection.
- Provider-side idempotency where supported.
- Duplicate callback protection.
- Idempotent payment event consumers.
- Prevention of repeated capture and refund operations.

A repeated request must not create another charge when it represents the same payment operation.

## 14. Refund Management

Refunds may be required when:

- Customer cancels an eligible order.
- Product cannot be fulfilled.
- Payment was duplicated.
- Order processing fails after payment.
- Customer returns a product.
- An authorized support or finance user approves a refund.

Refund workflow:

1. Refund request is received.
2. Order and payment are validated.
3. Refund eligibility is checked.
4. Authorized refund request is created.
5. Payment provider processes the refund.
6. Refund result is verified.
7. Refund status is updated.
8. Refund event is published.
9. Order and customer records are updated as appropriate.

Refunds must support partial and full refunds where the provider allows them.

## 15. Payment Reconciliation

Payment reconciliation compares MagNet transaction records with external provider records.

Reconciliation should identify:

- Successful provider transactions missing from MagNet.
- Pending transactions that require investigation.
- Failed transactions incorrectly marked successful.
- Duplicate transactions.
- Missing refunds.
- Amount discrepancies.
- Currency discrepancies.
- Settlement discrepancies.

Proposed reconciliation process:

1. Retrieve provider transaction reports.
2. Match records using provider references.
3. Compare amount and currency.
4. Compare transaction status.
5. Identify discrepancies.
6. Create reconciliation exceptions.
7. Investigate exceptions.
8. Apply approved corrections.
9. Maintain reconciliation history.

Financial records must not be silently overwritten during reconciliation.

## 16. Payment Database Architecture

Recommended database structure:

```text
payment_database
├── payments
├── payment_transactions
├── payment_providers
├── payment_provider_callbacks
├── payment_status_history
├── refunds
├── payment_idempotency
├── reconciliation_batches
├── reconciliation_items
└── payment_audit_history
```

Example payment table:

```sql
CREATE TABLE payments (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL,
    customer_id UUID NOT NULL,
    provider_id UUID NOT NULL,
    provider_reference VARCHAR(255),
    amount NUMERIC(19, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    status VARCHAR(40) NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_payment_amount
        CHECK (amount > 0)
);
```

Payment provider credentials must not be stored as plaintext database values.

## 17. Payment Events

Proposed events:

```text
PaymentCreated
PaymentInitiated
PaymentPending
PaymentAuthorized
PaymentSucceeded
PaymentFailed
PaymentCancelled
PaymentExpired
RefundInitiated
RefundSucceeded
RefundFailed
PaymentReversed
PaymentReconciliationRequired
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- producer.
- correlationId.
- paymentId.
- orderId.
- event data.

Do not publish card numbers, passwords, authentication tokens, or unnecessary sensitive customer information.

Use the transactional outbox pattern for reliable event publication.

## 18. Payment REST APIs

### Payment Management

```text
POST /api/v1/payments
GET  /api/v1/payments/{paymentId}
GET  /api/v1/payments/order/{orderId}
POST /api/v1/payments/{paymentId}/verify
```

### Provider Callbacks

```text
POST /api/v1/payment-callbacks/{providerCode}
```

Provider callback endpoints must apply provider-specific authentication and signature verification.

### Refund Management

```text
POST /api/v1/payments/{paymentId}/refunds
GET  /api/v1/refunds/{refundId}
GET  /api/v1/payments/{paymentId}/refunds
```

### Reconciliation

```text
POST /api/v1/reconciliation/batches
GET  /api/v1/reconciliation/batches
GET  /api/v1/reconciliation/batches/{batchId}
GET  /api/v1/reconciliation/exceptions
```

Administrative reconciliation endpoints must be protected by appropriate roles and permissions.

## 19. Security Architecture

Payment security requirements:

- HTTPS communication.
- Secure provider credential storage.
- OAuth2/OIDC authentication for internal APIs.
- Provider callback signature verification.
- Role-based refund authorization.
- Transaction audit logging.
- Request validation.
- Rate limiting.
- Idempotency controls.
- Encryption at rest.
- Restricted database access.
- Secure payment provider configuration.

Card payment handling should use provider-hosted payment pages or tokenization where possible.

Avoid storing cardholder data unless the platform has the required compliance controls and a justified business need.

Assess applicable PCI DSS requirements before enabling card payment processing.

## 20. Monitoring and Observability

Monitor:

- Payment initiation success rate.
- Payment success rate.
- Payment failure rate.
- Pending payment count.
- Payment provider response time.
- Callback processing latency.
- Duplicate callback count.
- Refund success rate.
- Reconciliation exceptions.
- Provider availability.
- Payment API error rate.

Use:

- Prometheus.
- Grafana.
- Loki.
- OpenTelemetry.
- Tempo.

Financial transaction identifiers should be used for tracing without exposing sensitive payment data.

## 21. Testing Strategy

### Functional Testing

- Payment initiation.
- Successful payment.
- Failed payment.
- Pending payment.
- Payment verification.
- Refund processing.
- Partial refund.
- Payment reversal.

### Integration Testing

- Payment provider adapters.
- Checkout Service.
- Order Service.
- Kafka event processing.
- Provider callback handling.

### Security Testing

- Invalid callback signature.
- Duplicate callbacks.
- Replay attempts.
- Unauthorized refunds.
- Payment request tampering.
- Sensitive information leakage.

### Reliability Testing

- Provider timeout.
- Provider unavailability.
- Database restart.
- Duplicate payment requests.
- Delayed callbacks.
- Failed reconciliation.
- Service restart during payment processing.

## 22. Implementation Roadmap

1. Establish Payment Service.
2. Configure Spring Boot.
3. Configure PostgreSQL.
4. Define payment domain models.
5. Implement payment transaction management.
6. Implement payment provider interface.
7. Implement first payment provider adapter.
8. Implement payment initiation.
9. Implement payment verification.
10. Implement callback processing.
11. Implement idempotency.
12. Implement refund management.
13. Implement reconciliation.
14. Integrate Checkout Service.
15. Integrate Order Service.
16. Implement Kafka events.
17. Add automated tests.
18. Containerize the service.
19. Integrate CI/CD and GitOps.

## 23. Implementation Status

This document defines the target Payment Management Architecture.

Payment provider selection, provider adapters, payment APIs, transaction verification, refunds, reconciliation, and security controls will be implemented incrementally.
