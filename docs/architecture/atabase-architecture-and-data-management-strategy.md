
# Database Architecture and Data Management Strategy

## 1. Purpose

This document defines the database architecture, data ownership, data management standards, transaction management, database migration, security, performance, and recovery strategy for the MagNet eCommerce Platform.

The objective is to establish a reliable, scalable, secure, and maintainable data architecture that supports independent microservices.

## 2. Database Architecture Principles

MagNet will follow these principles:

- Database per service.
- Clear ownership of business data.
- No direct cross-service database access.
- Independent schema evolution.
- Version-controlled database migrations.
- Secure database connectivity.
- Transactional consistency within each service.
- Event-driven communication between services.
- Backup and recovery for critical data.
- Performance monitoring and optimization.

## 3. Technology Stack

| Technology | Responsibility |
|---|---|
| PostgreSQL | Primary relational database |
| Redis | Caching and selected temporary data |
| Apache Kafka | Event-driven communication |
| Flyway | Database schema migrations |
| Spring Data JPA | Java persistence |
| Hibernate | ORM |
| pgBouncer | Optional connection pooling |
| Prometheus | Database metrics |
| Grafana | Database dashboards |

## 4. Database-per-Service Architecture

Each microservice owns its database and controls its data.

Proposed database mapping:

| Microservice | Database | Primary responsibility |
|---|---|---|
| Identity Service | identity_db | Users, credentials, roles |
| Customer Service | customer_db | Customer profiles |
| Product Service | product_db | Product catalog |
| Inventory Service | inventory_db | Stock and reservations |
| Order Service | order_db | Order lifecycle |
| Payment Service | payment_db | Payment transactions |
| Promotion Service | promotion_db | Discounts and campaigns |
| Review Service | review_db | Ratings and reviews |
| Fulfillment Service | fulfillment_db | Shipping and delivery |
| Cart Service | Redis | Shopping cart data |

The initial implementation may use one PostgreSQL server or cluster with separate logical databases.

For production, database isolation, availability, capacity, and failure domains should be evaluated before deciding whether services require separate database instances or clusters.

## 5. High-Level Database Architecture

```mermaid
flowchart TD
    API[API Gateway]

    API --> ID[Identity Service]
    API --> CUS[Customer Service]
    API --> PRO[Product Service]
    API --> INV[Inventory Service]
    API --> ORD[Order Service]
    API --> PAY[Payment Service]

    ID --> IDDB[(identity_db)]
    CUS --> CUSDB[(customer_db)]
    PRO --> PRODB[(product_db)]
    INV --> INVDB[(inventory_db)]
    ORD --> ORDDB[(order_db)]
    PAY --> PAYDB[(payment_db)]

    API --> CART[Cart Service]
    CART --> REDIS[(Redis)]

    ID --> KAFKA[Apache Kafka]
    CUS --> KAFKA
    PRO --> KAFKA
    INV --> KAFKA
    ORD --> KAFKA
    PAY --> KAFKA
```

## 6. Data Ownership

Each microservice is responsible for:

- Creating and maintaining its database schema.
- Validating its business data.
- Managing its database transactions.
- Executing its own database migrations.
- Maintaining its data integrity.
- Publishing relevant business events.
- Protecting sensitive information.

Other services must access business information through APIs or published events.

Direct database access across service boundaries is prohibited.

## 7. Database Schema Design Standards

Recommended standards:

- Use lowercase names.
- Use snake_case naming.
- Use singular or plural table naming consistently.
- Define primary keys.
- Define appropriate foreign keys within service-owned schemas.
- Use NOT NULL constraints where appropriate.
- Use unique constraints for business uniqueness.
- Add created_at and updated_at where appropriate.
- Define indexes based on query patterns.
- Avoid unnecessary duplication of business data.
- Define data retention requirements.

Example:

```sql
CREATE TABLE products (
    id UUID PRIMARY KEY,
    sku VARCHAR(100) NOT NULL UNIQUE,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price NUMERIC(19, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Money should use an exact decimal representation rather than floating-point types.

## 8. Database Migration Management

Flyway will be used to manage database schema changes.

Proposed migration structure:

```text
src/main/resources/db/migration/
├── V1__create_initial_schema.sql
├── V2__create_product_table.sql
├── V3__add_product_sku_index.sql
└── V4__add_product_status.sql
```

Migration naming convention:

V{version}__{description}.sql

Migration rules:

- Migrations must be version-controlled.
- Applied migrations must not be edited.
- New changes require new migration files.
- Validate migrations in development and QA.
- Test migrations before production.
- Back up critical data before high-risk changes.
- Use backward-compatible migrations when possible.

## 9. Transaction Management

Each service manages transactions within its own database boundary.

Spring transaction management:

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;

    @Transactional
    public Product createProduct(Product product) {
        return productRepository.save(product);
    }
}
```

Transactions should be short and should not remain open while waiting for external services.

For operations involving multiple services, use distributed workflow patterns rather than attempting a single database transaction across services.

## 10. Distributed Transactions

MagNet will use the Saga pattern for business workflows involving multiple microservices.

Example: Customer checkout.

1. Checkout Service validates the request.
2. Inventory Service reserves stock.
3. Order Service creates an order.
4. Payment Service processes payment.
5. Order Service confirms the order.
6. Fulfillment Service receives the confirmed order event.

If payment fails:

- Payment Service publishes PaymentFailed.
- Order Service updates the order status.
- Inventory Service releases the reservation.

Compensating actions must be designed and tested for each workflow.

## 11. Data Consistency

The platform will use:

- ACID transactions within individual services.
- Eventual consistency between services where appropriate.
- Kafka events for asynchronous updates.
- Idempotent event consumers.
- Transactional outbox for reliable event publication.
- Reconciliation processes for critical business transactions.

Critical payment and order states must be reconciled to identify inconsistencies.

## 12. Indexing and Query Optimization

Database indexing should be based on real application query patterns.

Examples:

```sql
CREATE INDEX idx_products_sku
ON products (sku);

CREATE INDEX idx_products_active
ON products (active);

CREATE INDEX idx_products_created_at
ON products (created_at);
```

Optimization practices:

- Use EXPLAIN ANALYZE.
- Monitor slow queries.
- Avoid unnecessary SELECT * queries.
- Implement pagination.
- Avoid N+1 query problems.
- Review index usage.
- Monitor connection pool utilization.
- Test performance with realistic data volumes.

Indexes should be selected carefully because they increase storage and write overhead.

## 13. Database Connection Management

Spring Boot services should use controlled connection pools.

HikariCP is the recommended default connection pool for Spring Boot.

Configuration example:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

These values are examples, not production sizing recommendations.

Connection pool sizes must be calculated against database capacity and the total number of service replicas.

## 14. Database Security

Security controls include:

- TLS-encrypted database connections.
- Least-privilege database accounts.
- Separate credentials per service.
- Centralized secret management through Vault.
- Restricted database network access.
- Encryption at rest.
- Database activity auditing where required.
- Regular credential rotation.
- Vulnerability and patch management.
- Secure backup storage.

Application users should not receive database superuser privileges.

## 15. Backup and Recovery

Database backup strategy should include:

- Scheduled full backups.
- Incremental backup where supported.
- PostgreSQL WAL archiving.
- Point-in-time recovery.
- Encrypted off-site backup copies.
- Backup integrity verification.
- Periodic restoration testing.

Recovery objectives must be defined according to business impact and approved RTO/RPO requirements.

## 16. Monitoring and Observability

Monitor:

- Database availability.
- CPU and memory usage.
- Disk capacity.
- Connection count.
- Active and idle connections.
- Query execution time.
- Lock contention.
- Replication lag.
- Transaction throughput.
- Backup success and failure.
- Database storage growth.

Prometheus and Grafana will provide operational visibility.

Alerts should be configured for database availability, capacity, replication, and performance issues.

## 17. Data Retention and Governance

The platform should define:

- Customer data retention.
- Order history retention.
- Payment record retention.
- Audit log retention.
- Data deletion and anonymization procedures.
- Backup retention.
- Access review requirements.

Retention periods must comply with applicable legal, regulatory, contractual, and business requirements.

## 18. Implementation Roadmap

1. Establish PostgreSQL development infrastructure.
2. Define database ownership for every service.
3. Create initial service schemas.
4. Integrate Spring Data JPA.
5. Integrate Flyway.
6. Establish database naming standards.
7. Configure database connection pools.
8. Integrate Vault for credentials.
9. Implement database monitoring.
10. Establish backup and recovery procedures.
11. Implement reconciliation for critical transactions.
12. Conduct performance and recovery testing.

## 19. Implementation Status

This document defines the target database architecture for MagNet.

Database instances, schemas, migration scripts, monitoring, backup automation, and production database configurations will be implemented incrementally as the platform develops.
```

## 3. Commit the file

Use this commit message:

`Add database architecture and data management strategy`

Click **Commit changes**.

## 4. Important architectural decision

One point to remember: database-per-service does not necessarily mean one physical PostgreSQL server for every microservice.

During development, several service databases can run on one PostgreSQL instance while maintaining separate logical database boundaries and credentials. Production isolation can be increased as capacity and availability requirements become clearer.

## Step 25: Application Development Standards and Coding Guidelines

Next, we will establish consistent engineering standards across all MagNet microservices:

- Java 21 and Spring Boot standards.
- Package-by-feature structure.
- REST API development conventions.
- DTOs, entities, repositories, and services.
- Exception handling and validation.
- Logging and tracing.
- Unit and integration testing.
- Code quality and naming conventions.
- Git branching and pull-request standards.

This will help ensure that all developers build services using the same engineering practices.
