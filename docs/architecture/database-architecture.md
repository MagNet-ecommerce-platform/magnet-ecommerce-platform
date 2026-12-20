
# MagNet eCommerce – Database Architecture

## 1. Overview

MagNet follows a database-per-service architecture
as its target data management strategy.

Each microservice owns and manages its business data.
Cross-service data access is performed through APIs
or asynchronous domain events.

## 2. Database Technology

- PostgreSQL: Transactional business data.
- Redis: Shopping cart and caching workloads.
- Apache Kafka: Asynchronous event communication.

## 3. Database Ownership

| Service | Database | Main Responsibility |
|---|---|---|
| Identity | PostgreSQL | Identity and access |
| Customer | PostgreSQL | Customer profiles |
| Product | PostgreSQL | Product catalog |
| Inventory | PostgreSQL | Stock and reservations |
| Cart | Redis | Shopping cart |
| Order | PostgreSQL | Order lifecycle |
| Payment | PostgreSQL | Payment records |
| Promotion | PostgreSQL | Promotions and coupons |
| Review | PostgreSQL | Ratings and reviews |

## 4. Data Management Principles

- Each service owns its data.
- No direct cross-service database writes.
- Database schema changes are version-controlled.
- Database migrations are automated and reviewed.
- Sensitive data is protected.
- APIs and events are used for cross-service integration.

## 5. Data Consistency

MagNet uses service-level transactions and asynchronous
event communication.

For workflows involving multiple services, Saga patterns
and compensating actions are considered.

## 6. Reliability

- Database backups and recovery procedures.
- Connection pooling.
- Transaction management.
- Index optimization.
- Monitoring and alerting.
- Migration rollback or forward-recovery strategies.

## 7. Implementation Status

This document describes the target database architecture.
Actual database deployment and service ownership will be
updated as implementation progresses.
