
# Inventory Management Architecture

## 1. Purpose

This document defines the Inventory Management Architecture of the MagNet eCommerce Platform.

It describes inventory tracking, warehouse management, stock availability, inventory reservations, stock movements, inventory adjustments, and integration with other microservices.

The architecture aims to maintain accurate inventory information and prevent overselling.

## 2. Architecture Objectives

- Maintain accurate inventory records.
- Track inventory by product SKU and variant.
- Support multiple warehouses.
- Track available and reserved stock.
- Support inventory reservations.
- Support stock release and confirmation.
- Maintain inventory movement history.
- Support stock adjustments.
- Provide low-stock notifications.
- Prevent overselling.
- Support inventory reporting.
- Integrate with Checkout, Order, Product, and Fulfillment Services.

## 3. Inventory Service Responsibilities

Inventory Service manages:

- Inventory records.
- Warehouse management.
- Storage locations.
- Stock quantities.
- Available stock calculations.
- Inventory reservations.
- Inventory release.
- Inventory confirmation.
- Stock adjustments.
- Inventory movement history.
- Low-stock monitoring.
- Inventory reconciliation.

Inventory Service does not manage:

- Product descriptions.
- Product images.
- Product categories.
- Customer shopping carts.
- Payment transactions.
- Order lifecycle.

These responsibilities belong to other microservices.

## 4. High-Level Architecture

```mermaid
flowchart TD
    ADMIN[Admin Portal]
    STOREFRONT[Customer Storefront]
    GATEWAY[API Gateway]

    INVENTORY[Inventory Service]
    DB[(PostgreSQL)]
    PRODUCT[Product Service]
    CHECKOUT[Checkout Service]
    ORDER[Order Service]
    FULFILLMENT[Fulfillment Service]
    KAFKA[Apache Kafka]
    NOTIFICATION[Notification Service]

    ADMIN --> GATEWAY
    STOREFRONT --> GATEWAY
    GATEWAY --> INVENTORY

    INVENTORY --> DB
    INVENTORY --> PRODUCT
    CHECKOUT --> INVENTORY
    ORDER --> INVENTORY
    FULFILLMENT --> INVENTORY

    INVENTORY --> KAFKA
    KAFKA --> NOTIFICATION
```

Inventory Service owns all stock records and stock-related business operations.

## 5. Inventory Data Model

Recommended inventory fields:

| Field | Description |
|---|---|
| id | Inventory record identifier |
| product_id | Product identifier |
| variant_id | Product variant identifier |
| sku | Product SKU |
| warehouse_id | Warehouse identifier |
| quantity_on_hand | Physical stock quantity |
| quantity_reserved | Reserved stock quantity |
| quantity_committed | Stock allocated to confirmed orders |
| reorder_level | Minimum desired stock threshold |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Available stock calculation:

```text
Available Stock =
Quantity On Hand
- Quantity Reserved
- Quantity Committed
```

The platform must define whether quantity committed is included in quantity on hand and ensure stock movements follow one consistent accounting model.

## 6. Inventory Status

Proposed inventory statuses:

- AVAILABLE.
- LOW_STOCK.
- OUT_OF_STOCK.
- RESERVED.
- INACTIVE.

Inventory status may be calculated from stock quantities and configured thresholds.

It should not replace the actual stock quantity records.

## 7. Warehouse Management

The platform should support multiple warehouses.

Example:

```text
MagNet
├── Addis Ababa Warehouse
│   ├── Electronics Section
│   ├── Clothing Section
│   └── Accessories Section
├── Adama Warehouse
│   ├── Electronics Section
│   └── General Storage
└── Hawassa Warehouse
    ├── General Storage
    └── Dispatch Section
```

Warehouse capabilities:

- Create warehouse.
- Update warehouse.
- Activate or deactivate warehouse.
- Manage warehouse locations.
- Assign inventory to warehouses.
- Transfer stock between warehouses.
- Retrieve warehouse inventory.
- Generate warehouse reports.

## 8. Inventory Reservation

Inventory reservation temporarily allocates stock during checkout.

Workflow:

1. Checkout Service requests a reservation.
2. Inventory Service checks available quantity.
3. Inventory Service atomically reserves the requested quantity.
4. A reservation record is created.
5. Reservation expiration is assigned.
6. Checkout continues with order and payment processing.

Example:

```json
{
  "reservationId": "reservation-uuid",
  "orderId": "order-uuid",
  "warehouseId": "warehouse-uuid",
  "status": "RESERVED",
  "expiresAt": "2026-12-20T12:30:00Z"
}
```

Reservations must be idempotent.

A repeated reservation request with the same idempotency key must not reserve stock twice.

## 9. Inventory Reservation Lifecycle

Proposed reservation statuses:

- RESERVED.
- CONFIRMED.
- RELEASED.
- EXPIRED.

Example:

```mermaid
stateDiagram-v2
    [*] --> RESERVED
    RESERVED --> CONFIRMED
    RESERVED --> RELEASED
    RESERVED --> EXPIRED
    CONFIRMED --> [*]
    RELEASED --> [*]
    EXPIRED --> [*]
```

Reservation expiration should be handled by a reliable scheduled or event-driven process.

## 10. Stock Confirmation

After successful payment and order confirmation:

1. Order Service requests inventory confirmation.
2. Inventory Service validates the reservation.
3. Inventory Service converts reserved stock into committed stock or records the corresponding stock allocation.
4. Inventory movement is recorded.
5. Inventory availability is updated.
6. An inventory confirmation event is published.

The exact transition between reserved, committed, and on-hand quantities must be consistently defined.

When goods are physically dispatched, the stock ledger should record the actual outbound movement and reduce physical on-hand stock.

## 11. Stock Release

Stock should be released when:

- Payment fails.
- Checkout is cancelled.
- Reservation expires.
- Order is cancelled before dispatch.
- An authorized operational process releases the reservation.

Release operations must be idempotent.

A reservation that has already been released must not increase available stock a second time.

## 12. Inventory Adjustment

Authorized inventory managers should be able to perform stock adjustments.

Reasons may include:

- Physical stock count.
- Damaged goods.
- Lost goods.
- Returned goods.
- Supplier delivery.
- Data correction.
- Operational reconciliation.

Every adjustment should include:

- Inventory identifier.
- Previous quantity.
- Adjusted quantity.
- Adjustment reason.
- Reference number.
- User identifier.
- Timestamp.

All adjustments must be audited.

## 13. Inventory Movement History

Inventory Service should maintain an inventory movement ledger.

Movement types:

- STOCK_RECEIVED.
- STOCK_RESERVED.
- STOCK_RELEASED.
- STOCK_COMMITTED.
- STOCK_DISPATCHED.
- STOCK_RETURNED.
- STOCK_DAMAGED.
- STOCK_ADJUSTED.
- STOCK_TRANSFERRED.

Example:

| Movement | Quantity | Description |
|---|---:|---|
| STOCK_RECEIVED | +100 | Supplier delivery |
| STOCK_RESERVED | -5 available | Checkout reservation |
| STOCK_RELEASED | +5 available | Payment failure |
| STOCK_DISPATCHED | -3 on hand | Customer shipment |

The ledger should be append-only for normal business operations.

Corrections should use additional adjustment or reversal records rather than silently changing historical movements.

## 14. Multi-Warehouse Inventory

The system should support inventory allocation across multiple warehouses.

Example:

| Warehouse | SKU | Quantity |
|---|---|---:|
| Addis Ababa | LAPTOP-001 | 50 |
| Adama | LAPTOP-001 | 25 |
| Hawassa | LAPTOP-001 | 15 |

Potential allocation strategies:

- Nearest warehouse.
- Warehouse with sufficient stock.
- Lowest fulfillment cost.
- Preferred warehouse.
- Manual allocation.

The initial release may use a simple sufficient-stock allocation strategy.

Advanced warehouse optimization can be introduced later.

## 15. Inventory Database Architecture

Recommended database tables:

```text
inventory_database
├── warehouses
├── warehouse_locations
├── inventory_items
├── inventory_reservations
├── inventory_reservation_items
├── inventory_movements
├── inventory_adjustments
├── inventory_transfers
└── inventory_idempotency
```

Example inventory table:

```sql
CREATE TABLE inventory_items (
    id UUID PRIMARY KEY,
    product_id UUID NOT NULL,
    variant_id UUID,
    sku VARCHAR(100) NOT NULL,
    warehouse_id UUID NOT NULL,
    quantity_on_hand BIGINT NOT NULL DEFAULT 0,
    quantity_reserved BIGINT NOT NULL DEFAULT 0,
    quantity_committed BIGINT NOT NULL DEFAULT 0,
    reorder_level BIGINT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_inventory_sku_warehouse
        UNIQUE (sku, warehouse_id),

    CONSTRAINT chk_inventory_quantities
        CHECK (
            quantity_on_hand >= 0
            AND quantity_reserved >= 0
            AND quantity_committed >= 0
        )
);
```

A production implementation must also enforce that reserved and committed quantities cannot exceed the available physical stock under the chosen stock accounting model.

## 16. Preventing Overselling

Preventing overselling is a critical requirement.

The Inventory Service should use atomic database transactions and concurrency controls.

Example conditional update:

```sql
UPDATE inventory_items
SET quantity_reserved = quantity_reserved + :requested_quantity,
    updated_at = NOW()
WHERE id = :inventory_id
  AND quantity_on_hand
      - quantity_reserved
      - quantity_committed >= :requested_quantity;
```

If no record is updated, the reservation cannot be completed.

Additional requirements:

- Use transactions.
- Validate positive quantities.
- Use idempotency keys.
- Prevent duplicate reservations.
- Handle concurrent requests.
- Maintain reservation expiration.
- Test high-contention scenarios.

## 17. Inventory REST APIs

### Warehouse Management

```text
POST   /api/v1/warehouses
GET    /api/v1/warehouses
GET    /api/v1/warehouses/{id}
PUT    /api/v1/warehouses/{id}
PATCH  /api/v1/warehouses/{id}/status
```

### Inventory Management

```text
POST /api/v1/inventory
GET  /api/v1/inventory
GET  /api/v1/inventory/{id}
GET  /api/v1/inventory/sku/{sku}
PUT  /api/v1/inventory/{id}
```

### Inventory Reservation

```text
POST /api/v1/inventory/reservations
GET  /api/v1/inventory/reservations/{id}
POST /api/v1/inventory/reservations/{id}/confirm
POST /api/v1/inventory/reservations/{id}/release
```

### Inventory Adjustment

```text
POST /api/v1/inventory/adjustments
GET  /api/v1/inventory/adjustments
GET  /api/v1/inventory/movements
```

## 18. Inventory Events

Proposed events:

```text
InventoryCreated
StockReceived
StockReserved
StockReservationFailed
StockReleased
StockCommitted
StockDispatched
StockAdjusted
StockTransferred
LowStockDetected
OutOfStockDetected
```

Events should include:

- eventId.
- eventType.
- eventVersion.
- occurredAt.
- producer.
- correlationId.
- inventoryId.
- sku.
- warehouseId.
- event data.

Use the transactional outbox pattern where reliable event publication is required.

Consumers should support duplicate event delivery.

## 19. Low Stock Monitoring

The system should support configurable reorder thresholds.

Example:

```text
SKU: LAPTOP-001
Warehouse: Addis Ababa
Available Stock: 5
Reorder Level: 10
Status: LOW_STOCK
```

When available stock reaches the configured threshold:

1. Inventory Service detects low stock.
2. Low-stock event is generated.
3. Notification Service alerts authorized users.
4. Inventory managers review replenishment requirements.

Thresholds should be configurable by SKU and warehouse.

## 20. Security Requirements

- Authenticate all inventory management requests.
- Apply role-based authorization.
- Restrict stock adjustments.
- Restrict warehouse administration.
- Audit stock movements.
- Validate all quantities.
- Secure service-to-service communication.
- Protect inventory APIs with rate limits.
- Restrict database access.
- Store secrets securely.
- Prevent unauthorized inventory modifications.

## 21. Monitoring and Observability

Monitor:

- Total inventory records.
- Available stock.
- Reserved stock.
- Reservation failures.
- Expired reservations.
- Inventory adjustment volume.
- Low-stock items.
- Out-of-stock products.
- Inventory API response times.
- Concurrent reservation failures.
- Stock reconciliation discrepancies.

Use Prometheus, Grafana, Loki, and OpenTelemetry.

## 22. Testing Strategy

### Functional Testing

- Create inventory.
- Receive stock.
- Reserve stock.
- Confirm reservation.
- Release reservation.
- Expire reservation.
- Adjust stock.
- Transfer stock.
- Detect low stock.

### Concurrency Testing

- Concurrent reservations.
- Multiple customers purchasing the same SKU.
- Duplicate reservation requests.
- Simultaneous stock adjustments.
- Reservation expiration during checkout.

### Integration Testing

- Product Service.
- Checkout Service.
- Order Service.
- Fulfillment Service.
- Notification Service.
- Kafka.

### Recovery Testing

- Database restart.
- Redis or Kafka dependency failure where applicable.
- Service restart during reservation.
- Recovery of expired reservations.
- Reconciliation of pending stock operations.

## 23. Implementation Roadmap

1. Establish Inventory Service.
2. Configure Spring Boot.
3. Configure PostgreSQL.
4. Implement warehouse management.
5. Implement inventory records.
6. Implement stock movement ledger.
7. Implement stock reservation.
8. Implement stock confirmation.
9. Implement stock release.
10. Implement reservation expiration.
11. Implement inventory adjustments.
12. Implement multi-warehouse support.
13. Integrate Product Service.
14. Integrate Checkout and Order Services.
15. Implement Kafka events.
16. Implement low-stock alerts.
17. Add automated tests.
18. Containerize the service.
19. Integrate CI/CD and GitOps.

## 24. Implementation Status

This document defines the target Inventory Management Architecture.

Warehouse management, stock tracking, reservations, movement history, inventory APIs, and service integrations will be implemented incrementally.
