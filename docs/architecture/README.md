
# MagNet eCommerce Platform Architecture

## High-Level System Architecture

```mermaid
flowchart TB

    subgraph CLIENTS["Client Applications"]
        WEB["Web Storefront"]
        ADMIN["Admin Portal"]
        MOBILE["Mobile Application"]
    end

    subgraph EDGE["API and Security Layer"]
        GW["API Gateway"]
        IAM["Identity and Access Management"]
    end

    subgraph SERVICES["Business Microservices"]
        CUSTOMER["Customer Service"]
        PRODUCT["Product Service"]
        INVENTORY["Inventory Service"]
        CART["Cart Service"]
        CHECKOUT["Checkout Service"]
        ORDER["Order Service"]
        PAYMENT["Payment Service"]
        FULFILLMENT["Fulfillment Service"]
        NOTIFICATION["Notification Service"]
    end

    subgraph DATA["Data and Messaging"]
        PG[("PostgreSQL")]
        REDIS[("Redis")]
        KAFKA[["Apache Kafka"]]
    end

    subgraph PLATFORM["Cloud-Native Platform"]
        DOCKER["Docker"]
        K8S["Kubernetes"]
        HELM["Helm"]
        ARGO["Argo CD"]
    end

    subgraph OBS["Monitoring and Observability"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        LOKI["Loki"]
        OTEL["OpenTelemetry"]
    end

    WEB --> GW
    ADMIN --> GW
    MOBILE --> GW

    GW --> IAM
    GW --> CUSTOMER
    GW --> PRODUCT
    GW --> INVENTORY
    GW --> CART
    GW --> CHECKOUT

    CHECKOUT --> ORDER
    ORDER --> PAYMENT
    ORDER --> FULFILLMENT

    CUSTOMER --> PG
    PRODUCT --> PG
    INVENTORY --> PG
    CART --> REDIS
    ORDER --> PG
    PAYMENT --> PG

    PRODUCT --> KAFKA
    INVENTORY --> KAFKA
    ORDER --> KAFKA
    PAYMENT --> KAFKA
    KAFKA --> NOTIFICATION
    KAFKA --> FULFILLMENT

    DOCKER --> K8S
    HELM --> K8S
    ARGO --> K8S

    K8S --> PROM
    K8S --> LOKI
    K8S --> OTEL
    PROM --> GRAF
    LOKI --> GRAF
    OTEL --> GRAF
```

## Architecture Overview

MagNet follows a modular microservices architecture
designed to support independent business capabilities,
scalability, maintainability, and cloud-native deployment.

### Architectural Components

1. Client Applications
2. API Gateway and Identity Management
3. Business Microservices
4. Data Storage and Event Messaging
5. Containerization and Kubernetes Orchestration
6. Monitoring and Observability

### Technology Stack

- Backend: Java 21, Spring Boot
- API: REST
- Database: PostgreSQL
- Cache: Redis
- Messaging: Apache Kafka
- Containerization: Docker
- Orchestration: Kubernetes
- Deployment: Helm and Argo CD
- Observability: Prometheus, Grafana, Loki, OpenTelemetry
