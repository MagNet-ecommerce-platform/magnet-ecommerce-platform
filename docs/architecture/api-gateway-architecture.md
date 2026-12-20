
# API Gateway Architecture

## 1. Purpose

This document defines the target API Gateway architecture for the MagNet eCommerce Platform.

The API Gateway provides a centralized entry point for external clients and routes requests to the appropriate backend microservices.

It centralizes cross-cutting API concerns while keeping business logic within individual microservices.

## 2. Architecture Objectives

- Provide a single entry point for client applications.
- Route requests to appropriate microservices.
- Integrate authentication and authorization.
- Apply rate limiting and throttling.
- Support API versioning.
- Enable centralized request logging and monitoring.
- Protect backend services from unauthorized access.
- Support horizontal scalability and high availability.

## 3. API Gateway Responsibilities

### Request Routing
Route incoming requests to the correct backend service.

### Authentication
Validate access tokens issued by the Identity Service.

### Authorization
Apply gateway-level access policies while leaving business-level authorization to the responsible microservice.

### Rate Limiting
Control request volume to protect backend services.

### Request Validation
Validate request formats, required headers, and supported content types.

### Load Balancing
Distribute traffic across healthy instances of backend services.

### Observability
Capture request metrics, logs, and distributed tracing information.

### API Versioning
Support versioned APIs to allow controlled evolution.

## 4. High-Level Architecture

```mermaid
flowchart TD
    C[Customer Web and Mobile Apps]
    A[Admin Portal]
    G[API Gateway]
    I[Identity Service]
    CU[Customer Service]
    PR[Product Service]
    IN[Inventory Service]
    CA[Cart Service]
    CO[Checkout Service]
    OR[Order Service]
    PA[Payment Service]
    FU[Fulfillment Service]

    C --> G
    A --> G

    G --> I
    G --> CU
    G --> PR
    G --> IN
    G --> CA
    G --> CO
    G --> OR
    G --> PA
    G --> FU
```

## 5. API Routing Strategy

| API Path | Target Service | Purpose |
|---|---|---|
| /api/v1/auth/** | Identity Service | Authentication |
| /api/v1/customers/** | Customer Service | Customer management |
| /api/v1/products/** | Product Service | Product catalog |
| /api/v1/inventory/** | Inventory Service | Inventory management |
| /api/v1/cart/** | Cart Service | Shopping cart |
| /api/v1/checkout/** | Checkout Service | Checkout |
| /api/v1/orders/** | Order Service | Order management |
| /api/v1/payments/** | Payment Service | Payment processing |
| /api/v1/fulfillment/** | Fulfillment Service | Delivery management |

Actual route definitions will be maintained in gateway configuration and tested against service APIs.

## 6. Authentication and Authorization

The API Gateway will integrate with the Identity Service.

Proposed authentication flow:

1. Customer submits login credentials.
2. Identity Service authenticates the customer.
3. Identity Service issues an access token.
4. Client sends the token with API requests.
5. API Gateway validates the token.
6. Gateway forwards authorized requests to backend services.
7. Backend services enforce business-level authorization.

Recommended standards:

- OAuth 2.0
- OpenID Connect
- JWT access tokens
- Role-Based Access Control (RBAC)
- HTTPS

For public clients, use Authorization Code Flow with PKCE where applicable.

## 7. Security Controls

- TLS encryption for external connections.
- JWT signature and claim validation.
- Token expiration validation.
- Rate limiting.
- Request size restrictions.
- Input validation.
- CORS configuration.
- Secure HTTP headers.
- IP restrictions for administrative endpoints where appropriate.
- Service-to-service authentication.
- Secrets management.
- Centralized security audit logging.

The gateway must not expose internal service credentials or sensitive backend details.

## 8. Rate Limiting and Throttling

Rate limiting protects MagNet against excessive traffic and abuse.

Policies should be defined by:

- Client or application.
- Authenticated user.
- API endpoint.
- IP address, where appropriate.

Example initial policies (to be validated through load testing):

| API Category | Proposed Limit |
|---|---|
| Authentication | 10 requests/minute per account or IP |
| Product browsing | 120 requests/minute per client |
| Cart operations | 60 requests/minute per user |
| Checkout | 10 requests/minute per user |
| Payment initiation | Strict limits with idempotency controls |

These values are initial design examples, not confirmed production limits.

## 9. API Versioning

MagNet will use URL-based API versioning.

Examples:

- /api/v1/products
- /api/v1/orders
- /api/v2/products

Breaking API changes should introduce a new version.

Existing versions should remain available during an agreed migration period.

## 10. Load Balancing and Availability

The API Gateway should support:

- Multiple gateway instances.
- Kubernetes-based deployment.
- Health checks.
- Load balancing.
- Horizontal scaling.
- Graceful shutdown.
- Readiness and liveness probes.

A highly available ingress or load-balancing layer should distribute incoming traffic across healthy gateway instances.

## 11. Technology Options

Potential implementation technologies include:

- Spring Cloud Gateway.
- Kong Gateway.
- NGINX.
- Kubernetes Gateway API-compatible implementations.

Technology selection should consider:

- Spring ecosystem integration.
- Performance.
- Security capabilities.
- Kubernetes support.
- Operational complexity.
- Monitoring and observability.
- Licensing and infrastructure costs.

## 12. Observability

The API Gateway should expose:

- Request count.
- Request latency.
- HTTP status codes.
- Authentication failures.
- Rate-limit rejections.
- Backend service availability.
- Gateway errors.
- Distributed trace identifiers.

Proposed tools:

- Prometheus
- Grafana
- Loki
- OpenTelemetry

## 13. Error Handling

The gateway should return consistent API error responses.

Example:

{
  "timestamp": "2026-12-20T10:00:00Z",
  "status": 401,
  "error": "Unauthorized",
  "message": "Valid authentication is required",
  "path": "/api/v1/orders"
}

Internal exception details, stack traces, and sensitive service information must not be exposed to clients.

## 14. Implementation Status

This document defines the target API Gateway architecture.

The gateway technology, route configuration, authentication integration, rate limits, and deployment model will be confirmed and updated during implementation.
