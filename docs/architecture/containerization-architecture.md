
# Containerization Architecture

## 1. Purpose

This document defines the target containerization architecture for the MagNet eCommerce Platform using Docker.

The objective is to package each microservice into a consistent, portable, secure, and independently deployable container image.

## 2. Architecture Objectives

- Containerize individual microservices.
- Ensure consistent development and deployment environments.
- Support independent service deployment.
- Reduce environment-related configuration issues.
- Enable automated CI/CD pipelines.
- Support Kubernetes orchestration.
- Improve application scalability and portability.
- Apply container security best practices.

## 3. Proposed Technology Stack

| Component | Technology |
|---|---|
| Container Runtime | Docker |
| Local Development | Docker Compose |
| Application Runtime | Java 21 |
| Application Framework | Spring Boot |
| Container Registry | GitHub Container Registry |
| Orchestration | Kubernetes |
| Package Management | Helm |
| Deployment Automation | Argo CD |
| CI/CD | GitHub Actions |
| Security Scanning | Trivy |

## 4. Containerization Strategy

Each business microservice should have its own Docker image.

Proposed services:

- Identity Service
- Customer Service
- Product Service
- Inventory Service
- Cart Service
- Checkout Service
- Order Service
- Payment Service
- Fulfillment Service
- Notification Service
- Promotion Service
- Review Service

Each service image must be independently versioned and deployed.

## 5. Container Architecture

```mermaid
flowchart TD
    SRC[Microservice Source Code]
    CI[GitHub Actions]
    BUILD[Docker Build]
    SCAN[Container Security Scan]
    REG[GitHub Container Registry]
    K8S[Kubernetes]
    APP[Running Microservice Containers]

    SRC --> CI
    CI --> BUILD
    BUILD --> SCAN
    SCAN --> REG
    REG --> K8S
    K8S --> APP
```

## 6. Dockerfile Standards

Spring Boot services should use multi-stage Docker builds.

Example:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre

WORKDIR /app

RUN useradd -r -u 10001 appuser

COPY --from=builder /app/target/*.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Production builds should execute tests in CI and should not rely on skipping tests as a release validation strategy.

Use a pinned, maintained base image and consider image digest pinning for production releases.

## 7. Image Naming Convention

Recommended format:

```text
ghcr.io/magnet-ecommerce-platform/<service-name>:<version>
```

Examples:

```text
ghcr.io/magnet-ecommerce-platform/identity-service:1.0.0
ghcr.io/magnet-ecommerce-platform/product-service:1.0.0
ghcr.io/magnet-ecommerce-platform/order-service:1.0.0
ghcr.io/magnet-ecommerce-platform/payment-service:1.0.0
```

Use immutable release tags for production deployments. Avoid relying on latest as a deployment reference.

## 8. Docker Compose Local Development

Docker Compose will provide a consistent local environment for developers.

Proposed supporting services:

- PostgreSQL
- Redis
- Apache Kafka
- Kafka UI
- HashiCorp Vault, when required for local integration testing
- Individual MagNet microservices

Each service should have its own environment configuration and persistent data requirements.

Do not place production credentials in Docker Compose files.

## 9. Container Security

- Use minimal runtime images.
- Run containers as non-root users.
- Scan images for vulnerabilities.
- Avoid embedding secrets in images.
- Keep base images updated.
- Use read-only filesystems where practical.
- Drop unnecessary Linux capabilities.
- Define CPU and memory limits in Kubernetes.
- Use trusted container registries.
- Generate and retain image provenance and software bill of materials where practical.

## 10. Container Health Management

Applications should expose health endpoints.

For Spring Boot applications, use Spring Boot Actuator.

Recommended endpoints:

```text
/actuator/health
/actuator/health/liveness
/actuator/health/readiness
```

Kubernetes liveness and readiness probes should use suitable application health indicators.

## 11. Container Resource Management

Define resource requests and limits for each workload based on performance testing.

Example:

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

These are initial examples, not validated production sizing values.

## 12. Logging and Monitoring

Applications should write structured logs to standard output and standard error.

The platform should collect:

- Application logs.
- Container metrics.
- CPU and memory utilization.
- Container restart counts.
- Health-check failures.
- Application latency.
- Error rates.

Proposed tools:

- Prometheus
- Grafana
- Loki
- OpenTelemetry

## 13. CI/CD Integration

The GitHub Actions pipeline should:

1. Check out source code.
2. Compile the application.
3. Execute automated tests.
4. Perform code and dependency security checks.
5. Build the Docker image.
6. Scan the image.
7. Publish the approved image to GHCR.
8. Update the GitOps deployment configuration.
9. Allow Argo CD to deploy the approved version.

## 14. Implementation Status

This document defines the target containerization architecture.

Dockerfiles, Compose configuration, image publishing workflows, security scanning, and Kubernetes deployment readiness will be tracked as implementation progresses.
```

## 3. Commit the file

Use this commit message:

`Add Docker containerization architecture`

Click **Commit changes**.

## 4. Understand the containerization workflow

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Java / Spring Boot Source Code**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Docker Build**
    <text color="secondary" size="xs">Compile and package application</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Security Scan**
    <text color="secondary" size="xs">Trivy and dependency checks</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(32,140,220,0.10)" border={{size:1,color:"#278BD0"}} radius="md" padding={3} align="center">
    **GitHub Container Registry**
    <text color="secondary" size="xs">Stores versioned container images</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Kubernetes**
    <text color="secondary" size="xs">Runs and manages containers</text>
  </box>
</box>

## 5. Important distinction

| Technology | Main responsibility |
|---|---|
| Docker | Packages applications |
| Docker Compose | Runs local multi-container environments |
| Kubernetes | Orchestrates containers |
| Helm | Packages Kubernetes configurations |
| Argo CD | Synchronizes Git-defined deployments |
| GitHub Actions | Automates build, test, and release |

---

## Step 13 — Kubernetes Architecture

Next, we will design the Kubernetes platform for MagNet, including:

1. Cluster architecture.
2. Control plane and worker nodes.
3. Namespaces and environment separation.
4. Deployments, Services and Ingress.
5. ConfigMaps and Secrets.
6. Horizontal Pod Autoscaling.
7. Persistent storage.
8. Network policies.
9. High availability and disaster recovery.
10. Helm-based application deployment.

This will establish the foundation for running MagNet as a cloud-native enterprise eCommerce platform.
