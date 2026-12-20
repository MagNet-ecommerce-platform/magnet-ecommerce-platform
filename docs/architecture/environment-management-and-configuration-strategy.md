
# Environment Management and Configuration Strategy

## 1. Purpose

This document defines the environment management and application configuration strategy for the MagNet eCommerce Platform.

It establishes standards for managing environment-specific configurations, application properties, secrets, infrastructure settings, and deployment parameters.

## 2. Objectives

- Maintain consistent application behavior across environments.
- Separate environment-specific configurations.
- Prevent hardcoded credentials and endpoints.
- Centralize sensitive configuration management.
- Support controlled configuration changes.
- Enable application portability.
- Support automated deployment and promotion.
- Improve security and operational governance.

## 3. Environment Architecture

The platform will maintain four primary environments.

### Development

Purpose:
- Feature development.
- Developer integration.
- Initial service testing.
- Debugging.

Characteristics:
- Development configuration.
- Non-production credentials.
- Developer access.
- Flexible resource allocation.

### QA

Purpose:
- Functional testing.
- Integration testing.
- Regression testing.
- Quality validation.

Characteristics:
- Controlled test data.
- Dedicated test integrations.
- Restricted access.
- Repeatable test configuration.

### Staging

Purpose:
- Production-like testing.
- Performance validation.
- Security assessment.
- Release verification.

Characteristics:
- Production-like configuration.
- Controlled access.
- Representative infrastructure.
- Release candidate validation.

### Production

Purpose:
- Live business operations.
- Customer transactions.
- Production service delivery.

Characteristics:
- Restricted access.
- Production credentials.
- Approved configuration changes.
- High availability.
- Enhanced monitoring.

## 4. Environment Architecture Diagram

```mermaid
flowchart TD
    SOURCE[Application Source Code]
    BUILD[CI Build and Test]
    IMAGE[Versioned Container Image]

    SOURCE --> BUILD
    BUILD --> IMAGE

    IMAGE --> DEV[Development]
    DEV --> QA[QA]
    QA --> STAGE[Staging]
    STAGE --> PROD[Production]

    CONFIG[Environment Configuration]
    VAULT[HashiCorp Vault]
    GITOPS[GitOps Repository]

    CONFIG --> GITOPS
    VAULT --> DEV
    VAULT --> QA
    VAULT --> STAGE
    VAULT --> PROD
    GITOPS --> DEV
    GITOPS --> QA
    GITOPS --> STAGE
    GITOPS --> PROD
```

## 5. Configuration Management Principles

- Separate configuration from application source code.
- Do not hardcode environment-specific values.
- Use centralized configuration standards.
- Store non-sensitive configuration in version control.
- Store secrets in a secure secrets management system.
- Maintain environment-specific deployment values.
- Review configuration changes.
- Avoid unnecessary configuration duplication.

## 6. Spring Boot Configuration

Spring Boot applications should use externalized configuration.

Recommended configuration structure:

```text
src/main/resources/
├── application.yml
├── application-dev.yml
├── application-qa.yml
├── application-staging.yml
└── application-prod.yml
```

Example application.yml:

```yaml
spring:
  application:
    name: product-service

server:
  port: 8080

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```

Environment-specific configuration should be supplied through deployment configuration and environment variables.

Avoid storing production secrets inside application YAML files.

## 7. Kubernetes Configuration

Kubernetes ConfigMaps should store non-sensitive application configuration.

Examples:

- Application environment.
- Service endpoints.
- Feature configuration.
- Logging level.
- Non-sensitive operational parameters.

Kubernetes Secrets or an integrated external secrets solution should provide sensitive values.

Examples:

- Database credentials.
- API keys.
- Signing keys.
- Third-party integration credentials.

Sensitive values must not be committed in plaintext.

## 8. HashiCorp Vault Integration

HashiCorp Vault is proposed for centralized secret management.

Responsibilities:

- Store application credentials.
- Provide controlled secret access.
- Support secret rotation.
- Manage database credentials.
- Protect integration credentials.
- Maintain secret access audit logs.

Kubernetes workloads should authenticate using an approved workload identity mechanism.

Secrets should be delivered using an appropriate Vault integration.

## 9. Environment Configuration Structure

Proposed GitOps repository structure:

```text
magnet-ecommerce-gitops/
├── environments/
│   ├── development/
│   │   ├── values.yaml
│   │   └── applications/
│   ├── qa/
│   │   ├── values.yaml
│   │   └── applications/
│   ├── staging/
│   │   ├── values.yaml
│   │   └── applications/
│   └── production/
│       ├── values.yaml
│       └── applications/
│
├── charts/
│   └── magnet-service/
│
└── docs/
    └── architecture/
```

## 10. Example Environment Configuration

Development:

```yaml
environment: development

replicaCount: 1

resources:
  requests:
    cpu: 100m
    memory: 256Mi
```

QA:

```yaml
environment: qa

replicaCount: 2

resources:
  requests:
    cpu: 200m
    memory: 512Mi
```

Staging:

```yaml
environment: staging

replicaCount: 2

resources:
  requests:
    cpu: 500m
    memory: 1Gi
```

Production:

```yaml
environment: production

replicaCount: 3

resources:
  requests:
    cpu: 500m
    memory: 1Gi
```

These are illustrative values. Final replica counts and resource sizing must be determined through capacity and performance testing.

## 11. Database Configuration

Each microservice should use environment-specific database configuration.

Configuration should include:

- Database host.
- Database port.
- Database name.
- Connection pool settings.
- Connection timeout.
- SSL requirements.
- Credential reference.

Database credentials must be obtained securely from the approved secrets management system.

## 12. External Integration Configuration

External integration endpoints must be configurable.

Examples:

- Payment provider.
- Shipping provider.
- Email gateway.
- SMS gateway.
- Identity provider.
- External business APIs.

Each environment should use the appropriate test or production endpoint.

Production credentials must never be reused in development or QA.

## 13. Feature Flag Management

Feature flags may be used to control functionality without rebuilding application images.

Examples:

- New checkout experience.
- New payment integration.
- Product recommendation features.
- Promotion campaigns.
- Experimental functionality.

Feature flags should have:

- Authorized owners.
- Clear defaults.
- Environment-specific settings.
- Auditability.
- Expiry or review dates.

Security-critical functionality must not rely solely on feature flags for access control.

## 14. Configuration Versioning and Promotion

Configuration changes should be stored in Git.

Recommended promotion:

Development → QA → Staging → Production.

Production configuration changes require review and approval.

Application image versions and environment configuration versions should be independently traceable.

## 15. Configuration Security

- No plaintext secrets in Git.
- Restrict production configuration access.
- Use Vault or an approved secrets manager.
- Protect GitOps repositories.
- Audit configuration changes.
- Rotate credentials.
- Validate configuration before deployment.
- Encrypt sensitive state and storage.
- Avoid exposing secrets through logs.

## 16. Configuration Validation

Validation should include:

- YAML syntax validation.
- Helm linting.
- Kubernetes manifest validation.
- Environment-specific configuration checks.
- Secret reference validation.
- Application startup health checks.
- Integration connectivity tests.

## 17. Implementation Roadmap

1. Establish environment naming standards.
2. Define application configuration conventions.
3. Implement Spring Boot externalized configuration.
4. Create environment-specific Helm values.
5. Configure ConfigMaps.
6. Integrate Vault.
7. Establish GitOps configuration repositories.
8. Implement configuration validation.
9. Establish promotion approvals.
10. Implement configuration audit and drift monitoring.

## 18. Implementation Status

This document defines the target environment management and configuration architecture.

Actual configuration files, environment infrastructure, Vault integration, deployment policies, and validation automation will be implemented incrementally.
