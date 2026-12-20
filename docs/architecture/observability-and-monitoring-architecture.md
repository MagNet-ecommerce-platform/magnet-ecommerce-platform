
# Observability and Monitoring Architecture

## 1. Purpose

This document defines the target observability and monitoring architecture for the MagNet eCommerce Platform.

The architecture provides centralized visibility into application performance, infrastructure health, service communication, business transactions, and operational incidents.

## 2. Observability Objectives

- Monitor application and infrastructure health.
- Collect metrics from microservices.
- Centralize application logs.
- Trace distributed transactions.
- Detect service failures and performance degradation.
- Generate operational alerts.
- Support incident investigation.
- Monitor business transaction performance.
- Establish Service Level Indicators and Objectives.

## 3. Technology Stack

| Capability | Technology |
|---|---|
| Metrics | Prometheus |
| Dashboards | Grafana |
| Log Aggregation | Loki |
| Distributed Tracing | OpenTelemetry |
| Trace Storage | Grafana Tempo |
| Alert Management | Alertmanager |
| Kubernetes Monitoring | Prometheus Exporters |
| Visualization | Grafana |

## 4. Observability Architecture

The platform follows three major observability pillars:

### 4.1 Metrics

Metrics provide numerical measurements of application and infrastructure performance.

Examples:

- HTTP request count.
- Request response time.
- HTTP error rate.
- JVM memory utilization.
- CPU utilization.
- Database connection pool usage.
- Kafka consumer lag.
- Kubernetes pod health.
- Payment processing success rate.

Prometheus collects metrics from instrumented applications and infrastructure exporters.

### 4.2 Centralized Logging

Application logs are collected centrally using Grafana Loki.

Logs should contain:

- Timestamp.
- Log level.
- Service name.
- Environment.
- Trace ID.
- Correlation ID.
- Request identifier.
- Error details.

Sensitive customer information, credentials, payment data, and authentication tokens must never be written to logs.

### 4.3 Distributed Tracing

OpenTelemetry instruments application requests and captures distributed traces.

Grafana Tempo stores and provides access to traces.

A trace allows engineers to follow a customer transaction across multiple microservices.

Example:

Customer → API Gateway → Checkout → Order → Inventory → Payment → Notification.

Trace IDs and correlation IDs should be propagated between services.

## 5. High-Level Architecture Diagram

```mermaid
flowchart TD
    CLIENT[Customer and Admin Applications]
    GW[API Gateway]

    subgraph SERVICES[MagNet Microservices]
      ID[Identity]
      PRODUCT[Product]
      CART[Cart]
      ORDER[Order]
      PAYMENT[Payment]
      INVENTORY[Inventory]
      FULFILLMENT[Fulfillment]
    end

    subgraph TELEMETRY[Telemetry Collection]
      OTEL[OpenTelemetry]
      PROM[Prometheus]
      LOKI[Loki]
      TEMPO[Tempo]
    end

    GRAFANA[Grafana Dashboards]
    ALERT[Alertmanager]

    CLIENT --> GW
    GW --> SERVICES

    SERVICES --> OTEL
    SERVICES --> PROM
    SERVICES --> LOKI
    SERVICES --> TEMPO

    PROM --> GRAFANA
    LOKI --> GRAFANA
    TEMPO --> GRAFANA

    PROM --> ALERT
    ALERT --> GRAFANA
```

## 6. Application Metrics

Each Spring Boot microservice should expose application metrics through an appropriate instrumentation endpoint.

Recommended metrics:

### Application Metrics

- Total HTTP requests.
- HTTP request duration.
- HTTP 4xx and 5xx responses.
- JVM heap and non-heap memory.
- Garbage collection activity.
- Thread utilization.
- Application uptime.

### Database Metrics

- Active database connections.
- Connection pool utilization.
- Query execution duration.
- Database availability.
- Database connection failures.

### Messaging Metrics

- Kafka consumer lag.
- Message processing duration.
- Failed message count.
- Retry count.
- Dead-letter queue messages.

### Business Metrics

- Orders created.
- Orders completed.
- Payment success rate.
- Payment failure rate.
- Checkout completion rate.
- Inventory reservation failures.

Business metrics must avoid exposing sensitive customer information.

## 7. Logging Standards

All microservices should follow a consistent structured logging format.

Example:

```json
{
  "timestamp": "2026-12-20T10:00:00Z",
  "level": "INFO",
  "service": "order-service",
  "environment": "development",
  "traceId": "abc123",
  "correlationId": "order-flow-001",
  "message": "Order created successfully"
}
```

Recommended log levels:

- ERROR: Application failures.
- WARN: Potential problems.
- INFO: Important business and application events.
- DEBUG: Detailed troubleshooting information.

Production logging should avoid unnecessary DEBUG-level output.

## 8. Distributed Tracing

Distributed tracing will help identify where latency and failures occur across microservices.

Example transaction:

1. Customer submits checkout.
2. API Gateway receives the request.
3. Checkout Service validates the request.
4. Inventory Service reserves stock.
5. Order Service creates an order.
6. Payment Service processes payment.
7. Notification Service sends confirmation.

Each service should propagate trace context.

Recommended standards:

- W3C Trace Context.
- OpenTelemetry instrumentation.
- Trace ID propagation.
- Correlation ID propagation.
- Trace sampling policies.

## 9. Grafana Dashboard Design

The following dashboards are proposed:

### Platform Overview

- Overall platform availability.
- Total requests.
- Error rate.
- Average and percentile response times.
- Active microservices.
- Kubernetes cluster health.

### Microservices Dashboard

- Service availability.
- Request volume.
- Response latency.
- Error count.
- JVM metrics.
- Restart count.

### Database Dashboard

- Database availability.
- Connection pool utilization.
- Query performance.
- Database resource utilization.

### Kafka Dashboard

- Broker health.
- Consumer lag.
- Message throughput.
- Failed messages.
- Dead-letter queue activity.

### Business Operations Dashboard

- Orders created.
- Completed orders.
- Payment success and failure.
- Checkout completion.
- Inventory reservation failures.

## 10. Alerting Strategy

Prometheus and Alertmanager will support alert generation and routing.

Proposed alerts:

| Alert | Severity |
|---|---|
| Application unavailable | Critical |
| High HTTP error rate | Critical |
| Database unavailable | Critical |
| Payment processing failures | Critical |
| High API response latency | Warning |
| High CPU utilization | Warning |
| High memory utilization | Warning |
| Kafka consumer lag | Warning |
| Kubernetes pod restarts | Warning |
| Disk capacity approaching limit | Warning |

Alert thresholds should be established using baseline measurements and business requirements rather than arbitrary values.

## 11. Service Level Indicators and Objectives

Proposed initial SLI/SLO targets for evaluation:

| Indicator | Initial Target |
|---|---|
| API availability | 99.9% |
| API latency | 95% of requests below 500 ms |
| Checkout success | At least 99% excluding validated customer/provider failures |
| Critical payment processing availability | 99.9% |

These are proposed targets, not measured or achieved performance results. Final objectives must be approved based on business requirements, dependencies, and service capacity.

## 12. Kubernetes Monitoring

The monitoring platform should collect:

- Node health.
- Pod health.
- Container CPU and memory.
- Pod restart count.
- Deployment availability.
- Persistent volume utilization.
- Kubernetes events.
- Network and resource utilization.

Recommended integrations include Kubernetes API metrics and node exporters.

## 13. Security and Retention

- Restrict access to monitoring dashboards.
- Apply role-based access control.
- Protect monitoring endpoints.
- Encrypt communication between telemetry components.
- Mask sensitive information in logs.
- Define log and trace retention policies.
- Protect alerting integrations.
- Audit administrative access.

## 14. Implementation Strategy

Implementation should be incremental:

1. Deploy Prometheus and Grafana.
2. Configure Kubernetes monitoring.
3. Instrument Spring Boot services.
4. Integrate Loki for centralized logs.
5. Introduce OpenTelemetry instrumentation.
6. Deploy Tempo for distributed tracing.
7. Configure Alertmanager.
8. Build application and business dashboards.
9. Establish and review SLOs.
10. Test monitoring and incident response.

## 15. Implementation Status

This document defines the target observability architecture.

Actual monitoring integrations, dashboards, alerts, retention settings, and SLOs will be implemented and validated incrementally.
