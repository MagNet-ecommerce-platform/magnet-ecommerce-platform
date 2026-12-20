
# eCommerce Business Domain and Functional Architecture

## 1. Purpose

This document defines the business domain, functional capabilities, business processes, and functional architecture of the MagNet eCommerce Platform.

It establishes the relationship between business capabilities and the microservices responsible for implementing them.

## 2. Business Vision

MagNet aims to provide a modern, scalable, secure, and extensible eCommerce platform supporting online product discovery, shopping, payments, order management, fulfillment, and business administration.

The platform should support future expansion into multiple vendors, warehouses, payment providers, and sales channels.

## 3. Business Actors

| Actor | Responsibilities |
|---|---|
| Guest Customer | Browse products and discover offerings |
| Registered Customer | Shop, pay, and manage orders |
| Administrator | Manage platform operations |
| Product Manager | Manage products and categories |
| Inventory Manager | Manage stock and availability |
| Order Manager | Monitor and manage orders |
| Finance Manager | Monitor payments and financial operations |
| Support Agent | Assist customers |
| Fulfillment Staff | Manage shipment and delivery |
| Vendor | Manage assigned products and orders, if marketplace capability is enabled |

## 4. Core Business Domains

MagNet will organize its business capabilities into the following domains.

### 4.1 Customer Management

Responsible for customer profiles and account information.

Capabilities:

- Customer registration.
- Customer profile management.
- Address management.
- Contact information.
- Customer preferences.
- Customer account status.
- Customer history.

Primary service: Customer Service.

Identity and authentication are managed separately by Identity Service.

### 4.2 Product Catalogue Management

Responsible for product information and product discovery.

Capabilities:

- Product creation.
- Product updates.
- Product categories.
- Product attributes.
- Product images.
- Product descriptions.
- Product pricing references.
- Product publication.
- Product availability display.

Primary service: Product Service.

### 4.3 Inventory Management

Responsible for stock and inventory availability.

Capabilities:

- Stock registration.
- Stock adjustment.
- Warehouse inventory.
- Stock reservations.
- Reservation expiration.
- Inventory availability.
- Low-stock monitoring.
- Stock movement tracking.

Primary service: Inventory Service.

### 4.4 Shopping Cart Management

Responsible for temporary customer shopping selections.

Capabilities:

- Add product to cart.
- Remove product from cart.
- Update quantity.
- View cart.
- Calculate estimated totals.
- Apply eligible promotions.
- Maintain cart between sessions where appropriate.

Primary service: Cart Service.

### 4.5 Checkout Management

Responsible for coordinating the customer purchase process.

Capabilities:

- Validate shopping cart.
- Validate product availability.
- Validate pricing.
- Validate delivery address.
- Calculate final purchase amount.
- Apply promotions.
- Initiate payment.
- Coordinate order creation.

Primary service: Checkout Service.

### 4.6 Order Management

Responsible for the order lifecycle.

Capabilities:

- Order creation.
- Order confirmation.
- Order status management.
- Order cancellation.
- Order history.
- Order details.
- Order reconciliation.
- Order status tracking.

Primary service: Order Service.

### 4.7 Payment Management

Responsible for payment processing and transaction records.

Capabilities:

- Payment initiation.
- Payment authorization.
- Payment confirmation.
- Payment failure handling.
- Payment status tracking.
- Refund initiation.
- Payment reconciliation.
- Payment provider integration.

Primary service: Payment Service.

### 4.8 Fulfillment and Delivery Management

Responsible for preparing and delivering purchased products.

Capabilities:

- Fulfillment request creation.
- Warehouse assignment.
- Picking and packing.
- Shipment creation.
- Delivery assignment.
- Shipment tracking.
- Delivery confirmation.
- Delivery exception management.

Primary service: Fulfillment Service.

### 4.9 Promotion Management

Responsible for discounts and marketing campaigns.

Capabilities:

- Coupon creation.
- Discount rules.
- Promotional campaigns.
- Product-specific discounts.
- Category discounts.
- Campaign scheduling.
- Promotion eligibility.
- Promotion usage limits.

Primary service: Promotion Service.

### 4.10 Reviews and Ratings

Responsible for customer feedback.

Capabilities:

- Product reviews.
- Product ratings.
- Review moderation.
- Review reporting.
- Verified purchase indicators.

Primary service: Review Service.

## 5. Functional Architecture Diagram

```mermaid id="x7g0jz"
flowchart TD
    CUSTOMER[Customer]
    ADMIN[Business Administration]

    CUSTOMER --> STOREFRONT[Customer Storefront]
    ADMIN --> PORTAL[Administration Portal]

    STOREFRONT --> API[API Gateway]
    PORTAL --> API

    API --> ID[Identity]
    API --> CUS[Customer]
    API --> PROD[Product Catalogue]
    API --> INV[Inventory]
    API --> CART[Shopping Cart]
    API --> CHECK[Checkout]
    API --> ORDER[Order Management]
    API --> PAY[Payment]
    API --> PROMO[Promotion]
    API --> REVIEW[Reviews and Ratings]
    API --> FUL[Fulfillment]

    CHECK --> INV
    CHECK --> CART
    CHECK --> PROMO
    CHECK --> ORDER
    ORDER --> PAY
    ORDER --> FUL
```

## 6. Customer Shopping Journey

The primary customer journey is:

1. Customer visits the storefront.
2. Customer registers or logs in.
3. Customer browses product categories.
4. Customer searches for products.
5. Customer views product details.
6. Customer adds products to the shopping cart.
7. Customer reviews the cart.
8. Customer proceeds to checkout.
9. Platform validates product availability and pricing.
10. Customer selects delivery details.
11. Customer selects a payment method.
12. Payment is initiated.
13. Payment result is confirmed.
14. Order is confirmed.
15. Fulfillment begins.
16. Customer receives order notifications.
17. Customer tracks delivery.
18. Customer receives the product.
19. Customer may submit a review.

## 7. Order Lifecycle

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

Status transitions must follow defined business rules.

An order should not be marked as paid merely because the customer has been redirected to a payment provider.

Payment confirmation must be established through a trusted provider response or verified callback.

## 8. Payment Lifecycle

Proposed payment statuses:

- INITIATED.
- PENDING.
- AUTHORIZED.
- SUCCEEDED.
- FAILED.
- CANCELLED.
- REFUND_PENDING.
- REFUNDED.

Payment processing should support:

- Idempotency.
- Secure provider integration.
- Verified payment callbacks.
- Transaction references.
- Reconciliation.
- Refund tracking.
- Audit trails.

## 9. Inventory Lifecycle

Inventory operations should support:

- Stock creation.
- Stock adjustment.
- Stock reservation.
- Reservation confirmation.
- Reservation release.
- Stock replenishment.
- Stock movement history.

Inventory reservations should have expiry rules to avoid permanently locking unavailable stock.

## 10. Business Rules

### Product Rules

- Every product must have a unique SKU within the defined business scope.
- Product prices must use a defined currency.
- Inactive products cannot be purchased.
- Product publication requires the appropriate authorization.

### Cart Rules

- Cart quantities must be positive.
- Cart prices must be recalculated or validated during checkout.
- Unavailable products must be identified before purchase.

### Order Rules

- Every order must have a unique identifier.
- Orders must maintain their lifecycle history.
- Order totals must be traceable.
- Cancellation must follow defined business policies.

### Payment Rules

- Payment amounts must match the authorized order amount.
- Duplicate payment requests must be handled idempotently.
- Refunds must be linked to original transactions.

### Inventory Rules

- Stock must not be reserved beyond available quantities.
- Inventory changes must be traceable.
- Reservation expiration must release stock correctly.

## 11. Business Events

The platform will publish business events through Kafka.

Examples:

| Event | Producer |
|---|---|
| CustomerRegistered | Customer Service |
| ProductCreated | Product Service |
| ProductUpdated | Product Service |
| InventoryReserved | Inventory Service |
| InventoryReservationFailed | Inventory Service |
| OrderCreated | Order Service |
| OrderConfirmed | Order Service |
| PaymentSucceeded | Payment Service |
| PaymentFailed | Payment Service |
| ShipmentCreated | Fulfillment Service |
| ShipmentDelivered | Fulfillment Service |
| RefundCompleted | Payment Service |

Consumers must handle duplicate events and out-of-order delivery where relevant.

## 12. Administration Functional Modules

The administration portal should provide:

- Dashboard.
- Customer management.
- User and role management.
- Product management.
- Category management.
- Inventory management.
- Warehouse management.
- Order management.
- Payment monitoring.
- Refund management.
- Promotion management.
- Fulfillment management.
- Review moderation.
- Reports and analytics.
- Audit history.
- Platform configuration.

Access to modules must follow role and permission policies.

## 13. Reporting and Business Analytics

The platform should provide business visibility into:

- Total orders.
- Sales revenue.
- Payment success rate.
- Payment failure rate.
- Average order value.
- Product performance.
- Inventory levels.
- Customer acquisition.
- Customer retention.
- Fulfillment performance.
- Refund volume.
- Promotion effectiveness.

Reporting should use authorized read models or analytical data pipelines rather than creating uncontrolled cross-service database dependencies.

## 14. Business Domain Boundaries

Each service owns its business domain.

Examples:

- Customer Service owns customer profiles.
- Product Service owns product catalogue data.
- Inventory Service owns stock information.
- Order Service owns order lifecycle data.
- Payment Service owns payment transaction records.
- Fulfillment Service owns delivery information.

Cross-domain operations must use APIs and business events.

## 15. Future Business Capabilities

Potential future extensions:

- Multi-vendor marketplace.
- Multiple warehouses.
- Advanced pricing.
- Subscription commerce.
- Loyalty and rewards.
- Gift cards.
- Product recommendations.
- Advanced search.
- Multi-currency support.
- International shipping.
- B2B commerce.
- Seller settlement management.

These capabilities should be introduced according to business priorities rather than implemented prematurely.

## 16. Implementation Roadmap

1. Establish business domain boundaries.
2. Define business actors and permissions.
3. Define product catalogue functionality.
4. Implement customer management.
5. Implement inventory management.
6. Implement shopping cart.
7. Implement checkout orchestration.
8. Implement order management.
9. Integrate payment providers.
10. Implement fulfillment workflows.
11. Implement promotion management.
12. Implement reviews and ratings.
13. Implement reporting and analytics.

## 17. Implementation Status

This document defines the target business domain and functional architecture for MagNet.

Business workflows, domain models, service APIs, and application capabilities will be implemented incrementally.
