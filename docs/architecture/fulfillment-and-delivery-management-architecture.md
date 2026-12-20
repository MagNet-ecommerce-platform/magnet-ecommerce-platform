
# Fulfillment and Delivery Management Architecture

## 1. Purpose

This document defines the Fulfillment and Delivery Management Architecture of the MagNet eCommerce Platform.

It describes how confirmed customer orders are processed, allocated to warehouses, picked, packed, shipped, tracked, and delivered.

It also establishes integration with Inventory, Order, Payment, Notification, and external logistics providers.

## 2. Architecture Objectives

- Manage order fulfillment.
- Support warehouse allocation.
- Support picking and packing operations.
- Generate shipment records.
- Manage delivery assignments.
- Support multiple delivery providers.
- Track shipment status.
- Provide customer delivery visibility.
- Support delivery confirmation.
- Manage failed deliveries.
- Support product returns.
- Maintain fulfillment history.
- Integrate with other microservices.

## 3. Fulfillment Service Responsibilities

Fulfillment Service manages:

- Fulfillment requests.
- Warehouse allocation.
- Picking operations.
- Packing operations.
- Shipment creation.
- Delivery assignment.
- Shipment tracking.
- Delivery status management.
- Delivery confirmation.
- Failed delivery handling.
- Return coordination.
- Logistics provider integration.

Fulfillment Service does not own:

- Product catalogue.
- Inventory quantities.
- Payment transactions.
- Customer authentication.
- Order financial records.

These responsibilities belong to their respective microservices.

## 4. High-Level Architecture

```mermaid
flowchart TD
    ORDER[Order Service]
    FULFILLMENT[Fulfillment Service]
    INVENTORY[Inventory Service]
    WAREHOUSE[Warehouse Operations]
    LOGISTICS[Logistics Provider Adapter]
    COURIER[External Delivery Provider]
    NOTIFICATION[Notification Service]
    CUSTOMER[Customer Storefront]
    KAFKA[Apache Kafka]
    DB[(Fulfillment Database)]

    ORDER --> FULFILLMENT
    FULFILLMENT --> INVENTORY
    FULFILLMENT --> WAREHOUSE
    FULFILLMENT --> LOGISTICS
    LOGISTICS --> COURIER
    FULFILLMENT --> DB
    FULFILLMENT --> KAFKA
    KAFKA --> NOTIFICATION
    KAFKA --> CUSTOMER
```

## 5. Fulfillment Workflow

Proposed workflow:

1. Order Service confirms the order.
2. Order confirmation event is published.
3. Fulfillment Service receives the event.
4. Fulfillment Service creates a fulfillment request.
5. Appropriate warehouse is selected.
6. Inventory allocation is validated.
7. Warehouse staff receive picking instructions.
8. Products are picked.
9. Products are packed.
10. Shipment record is created.
11. Delivery provider is assigned.
12. Shipment is dispatched.
13. Shipment status is tracked.
14. Customer receives delivery notifications.
15. Delivery is confirmed.
16. Fulfillment is completed.

## 6. Fulfillment Lifecycle

Proposed statuses:

- CREATED.
- PENDING_ALLOCATION.
- ALLOCATED.
- PICKING.
- PICKED.
- PACKING.
- PACKED.
- READY_FOR_DISPATCH.
- DISPATCHED.
- IN_TRANSIT.
- OUT_FOR_DELIVERY.
- DELIVERED.
- DELIVERY_FAILED.
- CANCELLED.
- RETURN_REQUESTED.
- RETURNED.

Example:

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PENDING_ALLOCATION
    PENDING_ALLOCATION --> ALLOCATED
    ALLOCATED --> PICKING
    PICKING --> PICKED
    PICKED --> PACKING
    PACKING --> PACKED
    PACKED --> READY_FOR_DISPATCH
    READY_FOR_DISPATCH --> DISPATCHED
    DISPATCHED --> IN_TRANSIT
    IN_TRANSIT --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> DELIVERY_FAILED
    DELIVERY_FAILED --> OUT_FOR_DELIVERY
    DELIVERED --> RETURN_REQUESTED
    RETURN_REQUESTED --> RETURNED
```

Actual state transitions must be controlled by business rules.

## 7. Warehouse Allocation

The system should support allocating orders to suitable warehouses.

Allocation factors:

- Product availability.
- Warehouse location.
- Customer delivery address.
- Delivery cost.
- Delivery service availability.
- Warehouse operational capacity.
- Expected delivery time.

Initial implementation may use a simple rule:

Select a warehouse with sufficient available stock and an eligible delivery route.

Advanced allocation algorithms can be introduced later.

## 8. Picking and Packing

### Picking

Picking involves retrieving ordered products from warehouse storage locations.

Capabilities:

- Generate picking lists.
- Identify product SKU.
- Identify storage location.
- Record picked quantity.
- Record picking staff.
- Report unavailable or damaged products.

### Packing

Packing involves preparing products for dispatch.

Capabilities:

- Generate packing instructions.
- Record package details.
- Record package weight and dimensions.
- Assign package identifiers.
- Record packaging materials.
- Generate shipping labels where supported.

## 9. Shipment Management

A shipment represents the physical movement of an order or part of an order.

Shipment information:

- Shipment identifier.
- Order identifier.
- Fulfillment identifier.
- Warehouse identifier.
- Delivery provider.
- Tracking number.
- Shipment status.
- Dispatch date.
- Estimated delivery date.
- Actual delivery date.

The architecture should support split shipments when an order is fulfilled from multiple warehouses.

## 10. Delivery Provider Integration

Use a provider adapter architecture.

```text
Fulfillment Service
        |
Delivery Provider Interface
        |
        +-- Internal Delivery Adapter
        |
        +-- External Courier Adapter
        |
        +-- Third-Party Logistics Adapter
```

Provider capabilities may include:

- Shipment creation.
- Delivery assignment.
- Tracking number generation.
- Delivery status inquiry.
- Delivery cancellation.
- Delivery confirmation.

Provider-specific APIs should be isolated inside adapters.

## 11. Shipment Tracking

Proposed shipment statuses:

- CREATED.
- READY_FOR_DISPATCH.
- DISPATCHED.
- IN_TRANSIT.
- ARRIVED_AT_DESTINATION.
- OUT_FOR_DELIVERY.
- DELIVERED.
- DELIVERY_FAILED.
- RETURN_TO_SENDER.

Tracking updates may arrive through:

- Provider webhooks.
- Provider APIs.
- Internal delivery staff.
- Warehouse operational systems.

All external tracking updates must be validated before changing shipment status.

## 12. Delivery Confirmation

Delivery confirmation should capture:

- Shipment identifier.
- Delivery timestamp.
- Recipient information where appropriate.
- Delivery confirmation method.
- Delivery staff identifier.
- Delivery evidence reference where applicable.

Potential confirmation methods:

- Customer OTP.
- Customer signature.
- Delivery application confirmation.
- Authorized recipient confirmation.

Sensitive delivery evidence must be securely stored.

## 13. Failed Delivery Management

Possible failure reasons:

- Customer unavailable.
- Incorrect delivery address.
- Customer rejected delivery.
- Delivery provider issue.
- Damaged shipment.
- Operational issue.

Failed delivery workflow:

1. Delivery failure is recorded.
2. Customer is notified.
3. Delivery retry is evaluated.
4. Customer may be contacted.
5. Delivery is rescheduled or shipment is returned.
6. Order and fulfillment statuses are updated according to business policy.

## 14. Returns Management

The Fulfillment Service should coordinate physical return activities.

Return workflow:

1. Customer submits a return request.
2. Return eligibility is validated.
3. Return authorization is created.
4. Return shipment is arranged.
5. Product is received at the warehouse.
6. Product condition is inspected.
7. Inventory disposition is determined.
8. Refund eligibility is evaluated by the relevant services.
9. Return is completed.

Returned products must not automatically become available inventory.

Inventory Service should record returned stock only after the required inspection and acceptance process.

## 15. Database Architecture

Recommended tables:

```text
fulfillment_database
├── fulfillments
├── fulfillment_items
├── warehouse_allocations
├── picking_tasks
├── packing_records
├── shipments
├── shipment_items
├── shipment_tracking_events
├── delivery_assignments
├── delivery_confirmations
├── failed_deliveries
├── return_requests
└── fulfillment_audit_history
```

Example fulfillment table:

```sql
CREATE TABLE fulfillments (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL,
    warehouse_id UUID,
    status VARCHAR(40) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Each service maintains ownership of its own database.

## 16. REST API Design

### Fulfillment Management

```text
POST /api/v1/fulfillments
GET  /api/v1/fulfillments
GET  /api/v1/fulfillments/{id}
PATCH /api/v1/fulfillments/{id}/status
```

### Picking and Packing

```text
POST /api/v1/fulfillments/{id}/picking
POST /api/v1/fulfillments/{id}/packing
GET  /api/v1/fulfillments/{id}/tasks
```

### Shipment Management

```text
POST /api/v1/shipments
GET  /api/v1/shipments/{id}
GET  /api/v1/shipments/tracking/{trackingNumber}
POST /api/v1/shipments/{id}/dispatch
POST /api/v1/shipments/{id}/confirm-delivery
```

### Returns

```text
POST /api/v1/returns
GET  /api/v1/returns/{id}
PATCH /api/v1/returns/{id}/status
```

## 17. Kafka Events

Proposed events:

```text
OrderConfirmed
FulfillmentCreated
WarehouseAllocated
PickingStarted
PickingCompleted
PackingCompleted
ShipmentCreated
ShipmentDispatched
ShipmentInTransit
ShipmentDelivered
DeliveryFailed
ReturnRequested
ReturnReceived
ReturnCompleted
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- producer.
- correlationId.
- orderId.
- fulfillmentId.
- shipmentId where applicable.
- event data.

Use transactional outbox and idempotent consumers where reliable event delivery is required.

## 18. Security Requirements

- Protect warehouse management APIs.
- Apply role-based access control.
- Restrict shipment status updates.
- Authenticate delivery provider integrations.
- Validate provider callbacks.
- Protect customer delivery information.
- Audit fulfillment activities.
- Protect delivery evidence.
- Use TLS.
- Secure provider credentials.

## 19. Monitoring and Observability

Monitor:

- Fulfillment creation rate.
- Warehouse allocation failures.
- Picking duration.
- Packing duration.
- Shipment dispatch delays.
- Delivery success rate.
- Failed delivery rate.
- Return processing time.
- Provider integration errors.
- Orders awaiting fulfillment.

Use Prometheus, Grafana, Loki, and OpenTelemetry.

## 20. Testing Strategy

### Functional Testing

- Fulfillment creation.
- Warehouse allocation.
- Picking.
- Packing.
- Shipment creation.
- Shipment dispatch.
- Delivery confirmation.
- Failed delivery.
- Returns.

### Integration Testing

- Order Service.
- Inventory Service.
- Notification Service.
- External logistics providers.
- Kafka.

### Reliability Testing

- Duplicate order events.
- Provider callback duplication.
- Delivery provider outage.
- Failed warehouse allocation.
- Service restart during fulfillment.

## 21. Implementation Roadmap

1. Establish Fulfillment Service.
2. Configure Spring Boot.
3. Configure PostgreSQL.
4. Implement fulfillment management.
5. Implement warehouse allocation.
6. Implement picking management.
7. Implement packing management.
8. Implement shipment management.
9. Implement delivery provider interface.
10. Implement shipment tracking.
11. Implement delivery confirmation.
12. Implement failed delivery handling.
13. Implement returns coordination.
14. Integrate Inventory Service.
15. Integrate Order Service.
16. Integrate Notification Service.
17. Implement Kafka events.
18. Add automated tests.
19. Containerize the service.
20. Integrate CI/CD and GitOps.

## 22. Implementation Status

This document defines the target Fulfillment and Delivery Management Architecture.

Fulfillment management, warehouse allocation, picking, packing, shipment tracking, delivery integration, and returns coordination will be implemented incrementally.
