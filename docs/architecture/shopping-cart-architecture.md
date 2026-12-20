
# Shopping Cart Architecture

## 1. Purpose

This document defines the Shopping Cart Service architecture for the MagNet eCommerce Platform.

It describes cart creation, cart item management, product validation, pricing integration, guest shopping carts, authenticated customer carts, cart persistence, expiration, and checkout integration.

## 2. Architecture Objectives

- Support guest shopping carts.
- Support authenticated customer carts.
- Allow customers to add products.
- Allow customers to update quantities.
- Allow customers to remove products.
- Support product variants.
- Validate product availability.
- Retrieve authoritative product pricing.
- Support cart expiration.
- Merge guest carts after customer authentication.
- Integrate with Checkout Service.
- Provide secure and scalable cart APIs.

## 3. Shopping Cart Service Responsibilities

Shopping Cart Service is responsible for:

- Creating shopping carts.
- Retrieving shopping carts.
- Adding cart items.
- Updating cart item quantities.
- Removing cart items.
- Clearing shopping carts.
- Managing cart expiration.
- Managing guest carts.
- Managing authenticated customer carts.
- Merging guest and customer carts.
- Calculating cart summaries.
- Validating product and variant references.
- Coordinating pricing and availability checks.

Shopping Cart Service does not own:

- Product catalogue information.
- Inventory quantities.
- Payment processing.
- Order lifecycle.
- Promotion campaign definitions.

These responsibilities belong to other microservices.

## 4. High-Level Architecture

```mermaid
flowchart TD
    CUSTOMER[Customer]
    STOREFRONT[Web Storefront / Mobile App]
    GATEWAY[API Gateway]

    CART[Shopping Cart Service]
    REDIS[(Redis)]
    PRODUCT[Product Service]
    INVENTORY[Inventory Service]
    PRICING[Pricing / Promotion Services]
    CHECKOUT[Checkout Service]
    KAFKA[Apache Kafka]

    CUSTOMER --> STOREFRONT
    STOREFRONT --> GATEWAY
    GATEWAY --> CART

    CART --> REDIS
    CART --> PRODUCT
    CART --> INVENTORY
    CART --> PRICING

    CART --> KAFKA
    CART --> CHECKOUT
```

Redis stores active cart information.

Product Service provides product and variant information.

Inventory Service provides stock availability information.

Pricing and Promotion Services provide authoritative pricing and applicable discount information.

Checkout Service validates the cart again before order creation.

## 5. Shopping Cart Data Model

A shopping cart should contain:

| Field | Description |
|---|---|
| id | Unique cart identifier |
| customer_id | Registered customer identifier, if available |
| session_id | Guest session identifier |
| status | Cart lifecycle status |
| currency | Cart currency |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |
| expires_at | Cart expiration timestamp |

A cart item should contain:

| Field | Description |
|---|---|
| id | Unique cart item identifier |
| cart_id | Parent cart identifier |
| product_id | Product identifier |
| variant_id | Product variant identifier |
| sku | Product SKU |
| quantity | Selected quantity |
| unit_price | Displayed unit price |
| currency | Currency code |
| added_at | Item creation timestamp |
| updated_at | Last update timestamp |

The cart may maintain a price snapshot for display purposes.

Checkout must independently validate current pricing before creating an order.

## 6. Cart Lifecycle

Proposed cart statuses:

- ACTIVE.
- CHECKOUT_IN_PROGRESS.
- CONVERTED.
- ABANDONED.
- EXPIRED.

Example:

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> CHECKOUT_IN_PROGRESS
    CHECKOUT_IN_PROGRESS --> ACTIVE
    CHECKOUT_IN_PROGRESS --> CONVERTED
    ACTIVE --> ABANDONED
    ACTIVE --> EXPIRED
```

A successful checkout converts the active cart into a completed purchasing journey.

The cart should not be treated as an order.

## 7. Add Product to Cart Workflow

1. Customer selects a product.
2. Customer selects a product variant if applicable.
3. Customer specifies quantity.
4. Frontend sends the request to API Gateway.
5. API Gateway validates authentication where applicable.
6. Shopping Cart Service validates the request.
7. Product Service confirms that the product and variant are valid and eligible for purchase.
8. Inventory Service provides current availability information.
9. Pricing Service provides applicable pricing information.
10. Shopping Cart Service updates Redis.
11. Updated cart information is returned to the customer.

Cart operations should avoid treating a stock availability check as a stock reservation.

Actual stock reservation should occur during the checkout workflow.

## 8. Update Cart Item Workflow

Customers should be able to:

- Increase quantity.
- Decrease quantity.
- Change product variant.
- Remove an item.

When quantity changes:

1. Validate the requested quantity.
2. Validate the product and variant.
3. Check current availability.
4. Retrieve current pricing where required.
5. Update the cart.
6. Return the updated cart summary.

Quantity must be greater than zero.

The platform should define maximum quantities and enforce product-specific purchasing limits.

## 9. Guest Shopping Cart

Guest customers should be able to shop without creating an account.

Guest cart identification may use a secure random session identifier.

Security requirements:

- Use cryptographically secure identifiers.
- Do not expose predictable cart identifiers.
- Do not trust customer IDs supplied by the frontend.
- Protect cart access using secure session handling.
- Apply appropriate expiration.
- Prevent cross-customer cart access.

Guest cart data may be stored in Redis with a configurable TTL.

## 10. Authenticated Customer Cart

When a customer signs in:

- Retrieve the customer's active cart.
- Associate the cart with the authenticated customer.
- Support cart recovery across devices.
- Apply customer-specific pricing rules where applicable.
- Preserve valid cart items.

The authenticated customer's identity must come from a validated authentication context, not an arbitrary request parameter.

## 11. Guest Cart Merging

When a guest customer signs in, the platform may merge the guest cart with the authenticated customer's existing cart.

Example:

Guest cart:

```text
Laptop: 1
Mouse: 2
```

Existing customer cart:

```text
Laptop: 1
Keyboard: 1
```

Merged cart:

```text
Laptop: 2
Mouse: 2
Keyboard: 1
```

Merge rules:

- Match items using product and variant identifiers.
- Combine quantities for matching items.
- Validate maximum purchasing limits.
- Revalidate product status.
- Revalidate inventory availability.
- Refresh displayed prices.
- Remove or flag invalid items.
- Prevent duplicate cart merging.

The merge operation should be idempotent.

## 12. Redis Data Architecture

Redis is proposed as the primary active-cart data store.

Example logical structure:

```text
cart:{cartId}
    customerId
    currency
    status
    createdAt
    updatedAt
    expiresAt

cart:{cartId}:items
    productId:variantId
        quantity
        unitPrice
        currency
        sku
```

Possible Redis data structures:

- Hashes for cart metadata.
- Hashes or sorted structures for cart items.
- TTL for expiration.

The implementation should use appropriate atomic operations or optimistic concurrency controls to prevent lost updates.

Redis persistence and recovery configuration must be considered if active cart recovery is a business requirement.

## 13. Cart Expiration

Guest carts should have configurable expiration.

Authenticated carts may have longer retention periods according to business policy.

Expiration handling:

1. Redis TTL expires.
2. Expired cart data is removed.
3. Optional cart abandonment events are generated using a suitable durable process.
4. Customer can create a new cart.

If abandoned-cart marketing is required, the platform should maintain a durable record or event-processing mechanism instead of relying only on an expiring Redis key.

## 14. Shopping Cart REST APIs

### Cart Management

```text
POST   /api/v1/carts
GET    /api/v1/carts/current
DELETE /api/v1/carts/current
```

### Cart Items

```text
POST   /api/v1/carts/current/items
GET    /api/v1/carts/current/items
PATCH  /api/v1/carts/current/items/{itemId}
DELETE /api/v1/carts/current/items/{itemId}
```

### Cart Operations

```text
POST /api/v1/carts/current/merge
POST /api/v1/carts/current/validate
POST /api/v1/carts/current/checkout
```

The checkout endpoint should initiate the Checkout Service workflow rather than implement order or payment processing inside Shopping Cart Service.

## 15. Cart Validation

The cart should be validated before checkout.

Validation requirements:

- Product exists.
- Product is active.
- Variant exists and is valid.
- Quantity is valid.
- Inventory availability is sufficient.
- Price is current.
- Currency is supported.
- Applicable promotion rules are checked.
- Product purchasing restrictions are respected.

If validation fails, return clear item-level errors.

Example:

```json
{
  "valid": false,
  "items": [
    {
      "productId": "product-uuid",
      "status": "INSUFFICIENT_STOCK",
      "message": "Requested quantity is not available."
    }
  ]
}
```

## 16. Cart Pricing

The cart may display:

- Subtotal.
- Item quantity.
- Estimated discounts.
- Estimated delivery charges, if available.
- Estimated total.

The displayed cart total is not necessarily the final payable amount.

Checkout must calculate or validate the final amount using authoritative pricing, promotion, tax, shipping, and payment rules.

Use decimal monetary types rather than floating-point calculations.

## 17. Cart Events

Proposed events:

```text
CartCreated
CartItemAdded
CartItemUpdated
CartItemRemoved
CartCleared
CartMerged
CartAbandoned
CartExpired
CheckoutInitiated
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- cartId.
- customerId where applicable.
- correlationId.
- event data.

Avoid publishing unnecessary personal information.

Use durable event publication where downstream business processes depend on successful delivery.

## 18. Concurrency and Reliability

The service should support concurrent cart updates safely.

Recommended controls:

- Atomic Redis operations.
- Optimistic version checks.
- Idempotency for retryable operations.
- Request validation.
- Timeouts for dependent services.
- Controlled retry policies.
- Circuit breakers where appropriate.
- Correlation IDs.
- Clear error handling.

A failed Product or Inventory Service request should not corrupt existing cart information.

The service should distinguish temporary dependency failures from invalid product or stock conditions.

## 19. Security Requirements

- Authenticate customer-owned cart requests.
- Protect guest cart sessions.
- Enforce customer ownership.
- Validate all quantities.
- Apply API rate limiting.
- Prevent cart identifier enumeration.
- Avoid trusting frontend prices.
- Protect Redis using authentication and network restrictions.
- Use TLS where appropriate.
- Audit sensitive administrative operations.

## 20. Testing Strategy

Required test cases:

### Functional Tests

- Create cart.
- Add product.
- Add product variant.
- Update quantity.
- Remove item.
- Clear cart.
- Retrieve cart.
- Merge guest cart.
- Expire cart.

### Integration Tests

- Product Service integration.
- Inventory Service integration.
- Pricing integration.
- Redis integration.
- Checkout integration.
- Kafka event publication.

### Security Tests

- Unauthorized cart access.
- Cross-customer cart access.
- Guest session misuse.
- Invalid quantities.
- Request tampering.
- Rate limiting.

### Performance Tests

- Concurrent cart updates.
- Large cart retrieval.
- Redis response times.
- High-volume cart creation.
- Dependency failure scenarios.

## 21. Implementation Roadmap

1. Establish Shopping Cart Service.
2. Configure Spring Boot.
3. Integrate Redis.
4. Implement cart data structures.
5. Implement cart creation.
6. Implement cart item operations.
7. Implement guest cart support.
8. Implement authenticated customer carts.
9. Implement guest cart merging.
10. Integrate Product Service.
11. Integrate Inventory Service.
12. Integrate Pricing and Promotion Services.
13. Implement cart validation.
14. Implement checkout integration.
15. Implement cart events.
16. Add automated tests.
17. Containerize the service.
18. Integrate CI/CD and GitOps.

## 22. Implementation Status

This document defines the target Shopping Cart architecture.

The Redis data model, APIs, cart lifecycle, service integrations, and event processing will be implemented incrementally.
