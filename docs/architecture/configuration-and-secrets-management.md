
# Configuration and Secrets Management Architecture

## 1. Purpose

This document defines the target configuration and secrets management architecture for the MagNet eCommerce Platform.

The architecture establishes secure and consistent management of application configurations, credentials, certificates, encryption keys, and environment-specific settings.

## 2. Architecture Objectives

- Prevent sensitive information from being stored in source code.
- Centralize secrets management.
- Separate configuration across environments.
- Support automated secret rotation.
- Apply least-privilege access.
- Securely integrate applications with Kubernetes.
- Maintain audit trails for secret access.
- Support secure CI/CD pipelines.

## 3. Configuration Categories

### Application Configuration

Examples:
- Application port.
- Service URLs.
- Feature flags.
- Logging levels.
- Timeout settings.

### Database Configuration

Examples:
- Database hostname.
- Database port.
- Database name.
- Database username.
- Database password.

### Messaging Configuration

Examples:
- Kafka bootstrap servers.
- Kafka authentication credentials.
- Topic configuration.
- Consumer group identifiers.

### Security Configuration

Examples:
- JWT signing and verification keys.
- OAuth2 client credentials.
- TLS certificates.
- Encryption keys.

### Third-Party Integration Configuration

Examples:
- Payment gateway credentials.
- Email service credentials.
- SMS provider credentials.
- External API keys.

## 4. Proposed Technology Stack

| Component | Proposed Technology |
|---|---|
| Secrets Management | HashiCorp Vault |
| Container Platform | Kubernetes |
| Application Configuration | Spring Boot Configuration |
| Configuration Templates | Helm |
| CI/CD | GitHub Actions |
| GitOps | Argo CD |
| Secret Integration | Vault Kubernetes integration |
| Encryption | TLS and approved encryption algorithms |

## 5. High-Level Architecture

```mermaid
flowchart TD
    GH[GitHub Repository]
    CI[GitHub Actions]
    ARGO[Argo CD]
    K8S[Kubernetes Cluster]
    VAULT[HashiCorp Vault]
    APP[Spring Boot Microservices]
    DB[(PostgreSQL)]
    KAFKA[(Apache Kafka)]

    GH --> CI
    CI --> ARGO
    ARGO --> K8S
    VAULT --> K8S
    K8S --> APP
    APP --> VAULT
    APP --> DB
    APP --> KAFKA
```

## 6. Environment Separation

MagNet will maintain separate configurations for:

- Development
- QA
- Staging
- Production

Each environment must have independent credentials and appropriate access controls.

Production secrets must never be reused in development or testing environments.

## 7. HashiCorp Vault Integration

HashiCorp Vault will serve as the proposed centralized secrets management platform.

### Vault Responsibilities

- Secure storage of application secrets.
- Database credential management.
- API credential management.
- Encryption key management.
- Secret access policies.
- Secret rotation.
- Audit logging.

### Proposed Secret Paths

```text
secret/
  magnet/
    development/
      identity-service/
      customer-service/
      product-service/
      payment-service/
    qa/
      identity-service/
      payment-service/
    staging/
      identity-service/
      payment-service/
    production/
      identity-service/
      customer-service/
      product-service/
      payment-service/
```

These paths are illustrative and should be implemented with environment-specific access policies.

## 8. Application Integration

Spring Boot services should obtain required credentials through an approved Vault integration mechanism.

Recommended options include:

- Vault Agent.
- Spring Cloud Vault.
- Kubernetes authentication with Vault.
- External Secrets Operator, where appropriate.

Applications must not hardcode credentials in application.yml or application.properties.

## 9. Kubernetes Integration

Kubernetes workloads should authenticate to Vault using workload identity or Kubernetes authentication.

Recommended controls:

- Use dedicated service accounts.
- Apply least-privilege Vault policies.
- Avoid long-lived static tokens.
- Restrict access by namespace and workload.
- Encrypt Kubernetes Secret data at rest.
- Limit RBAC permissions.
- Prevent secret values from appearing in pod logs.

Where Kubernetes Secrets are used, they must be protected through encryption at rest and strict access control.

## 10. CI/CD Integration

GitHub Actions should:

1. Authenticate securely to the required deployment environment.
2. Obtain only the credentials needed for the deployment.
3. Build and scan application artifacts.
4. Deploy through the approved GitOps workflow.
5. Avoid exposing secrets in build logs.
6. Never commit production credentials to GitHub.

GitHub Actions OIDC federation should be preferred over long-lived cloud or Vault credentials when supported by the target environment.

## 11. Secret Rotation

Secrets should be rotated according to their sensitivity and operational requirements.

Examples:

- Database credentials.
- Payment provider credentials.
- API keys.
- Certificates.
- JWT signing keys.

Rotation must include a controlled rollout and validation process to avoid application downtime.

## 12. Security Requirements

- Never commit passwords or API keys to Git.
- Apply least-privilege access.
- Encrypt secrets in transit and at rest.
- Enable Vault audit logging.
- Restrict administrative access.
- Rotate credentials regularly.
- Scan repositories for accidentally committed secrets.
- Establish incident procedures for compromised credentials.
- Avoid placing secrets in container images.

## 13. Operational Monitoring

Monitor:

- Vault availability.
- Authentication failures.
- Secret access failures.
- Credential expiration.
- Certificate expiration.
- Secret rotation failures.
- Unauthorized access attempts.

Integrate relevant metrics and alerts with the platform monitoring stack.

## 14. Implementation Status

This document defines the target configuration and secrets management architecture.

The Vault deployment model, Kubernetes authentication method, secret delivery mechanism, policies, and rotation procedures will be finalized during implementation.
```

## 3. Commit the documentation

Use this commit message:

`Add configuration and secrets management architecture`

Click **Commit changes**.

## 4. Understand the security flow

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **GitHub Actions / Argo CD**
    <text color="secondary" size="xs">Build and deploy workloads</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Kubernetes**
    <text color="secondary" size="xs">Runs MagNet microservices</text>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <box background="rgba(32,140,220,0.10)" border={{size:1,color:"#278BD0"}} radius="md" padding={3} align="center">
    <icon name="shield-check" size="2xl" color="#278BD0"/>
    **HashiCorp Vault**
    <text color="secondary" size="xs">Secure credentials · Policies · Rotation · Audit</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **PostgreSQL**

        <text color="secondary" size="xs">Database credentials</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Kafka**

        <text color="secondary" size="xs">Messaging credentials</text>
      </box>
    </grid-item>
  </grid>
</box>

**Important:** GitHub and Argo CD should not need unrestricted access to production secrets. The application workload should retrieve only the secrets it requires through its approved identity and access policy.

---

## Step 12 — Containerization Architecture with Docker

Next, we will define:

1. Dockerfile standards for Spring Boot services.
2. Multi-stage Docker builds.
3. Docker Compose for local development.
4. Container image tagging and versioning.
5. Image security scanning.
6. Container registry strategy.
7. Kubernetes-ready container requirements.
8. Health checks and graceful shutdown.

This will move MagNet closer to practical implementation rather than documentation alone.
