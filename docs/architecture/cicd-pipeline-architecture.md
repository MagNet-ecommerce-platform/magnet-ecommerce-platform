
# CI/CD Pipeline Architecture

## 1. Purpose

This document defines the target Continuous Integration and Continuous Delivery architecture for the MagNet eCommerce Platform.

GitHub Actions will automate software compilation, testing, security validation, container image creation, and publication.

Deployment configuration will be maintained in the GitOps repository and synchronized to Kubernetes through Argo CD.

## 2. Architecture Objectives

- Automate application builds.
- Enforce code quality.
- Execute automated tests.
- Identify security vulnerabilities.
- Build and publish Docker images.
- Standardize application releases.
- Automate GitOps configuration updates.
- Support environment promotion.
- Enable controlled rollback.

## 3. Technology Stack

| Component | Technology |
|---|---|
| CI/CD | GitHub Actions |
| Build Tool | Maven |
| Programming Language | Java 21 |
| Testing | JUnit 5, Mockito |
| Code Quality | SonarQube |
| Dependency Scanning | OWASP Dependency-Check |
| Container Security | Trivy |
| Containerization | Docker |
| Container Registry | GHCR |
| Deployment Packaging | Helm |
| GitOps | Argo CD |
| Orchestration | Kubernetes |

## 4. Git Branching Strategy

Proposed branches:

- main: stable and production-ready code.
- develop: integration branch.
- feature/*: new feature development.
- bugfix/*: defect corrections.
- hotfix/*: urgent production fixes.
- release/*: release preparation.

All changes should go through pull requests and automated validation.

## 5. CI/CD Pipeline Stages

### Stage 1: Source Code Checkout

GitHub Actions retrieves the source code.

### Stage 2: Build

Maven compiles the application and resolves dependencies.

### Stage 3: Unit Testing

JUnit and Mockito execute automated unit tests.

### Stage 4: Code Quality

SonarQube analyzes:

- Code quality.
- Code coverage.
- Maintainability.
- Potential defects.
- Security hotspots.

### Stage 5: Security Scanning

Perform:

- Dependency vulnerability scanning.
- Secret scanning.
- Static analysis.
- Container image scanning.

### Stage 6: Docker Build

Build a versioned Docker image.

### Stage 7: Image Publication

Publish approved images to GitHub Container Registry.

### Stage 8: GitOps Update

Update the image version in the GitOps repository through an approved automation process.

### Stage 9: Deployment

Argo CD detects the GitOps change and synchronizes Kubernetes.

## 6. CI/CD Architecture Diagram

```mermaid id="b4v8d2"
flowchart TD
    DEV[Developer]
    GH[GitHub Repository]
    PR[Pull Request]
    CI[GitHub Actions]
    BUILD[Maven Build]
    TEST[Automated Tests]
    QUALITY[Code Quality and Security]
    DOCKER[Docker Build]
    SCAN[Container Scan]
    REG[GitHub Container Registry]
    GITOPS[GitOps Repository]
    ARGO[Argo CD]
    K8S[Kubernetes]

    DEV --> GH
    GH --> PR
    PR --> CI
    CI --> BUILD
    BUILD --> TEST
    TEST --> QUALITY
    QUALITY --> DOCKER
    DOCKER --> SCAN
    SCAN --> REG
    REG --> GITOPS
    GITOPS --> ARGO
    ARGO --> K8S
```

## 7. GitHub Actions Workflow Structure

Proposed repository structure:

```text
.github/
  workflows/
    ci.yml
    pull-request.yml
    security-scan.yml
    docker-build.yml
    release.yml
    update-gitops.yml
```

Workflows should be separated when this improves security, reuse, and maintainability.

## 8. Example CI Workflow

Example for a Maven-based Spring Boot service:

```yaml
name: MagNet CI

on:
  pull_request:
    branches:
      - main
      - develop
  push:
    branches:
      - develop

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Build and Test
        run: mvn -B clean verify

      - name: Upload Test Results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: '**/target/surefire-reports/*.xml'
```

Action versions should be reviewed and pinned to verified commit SHAs for production supply-chain security.

## 9. Docker Image Versioning

Recommended tagging:

- Commit SHA for traceability.
- Semantic version for releases.
- Immutable image digest for production deployment.

Example:

```text
ghcr.io/magnet-ecommerce-platform/product-service:1.2.0
ghcr.io/magnet-ecommerce-platform/product-service:sha-abc1234
```

Avoid using the latest tag as the production deployment reference.

## 10. Environment Promotion

The proposed release flow:

Development → QA → Staging → Production

Each promotion should use an approved and tested image artifact.

The same image should be promoted between environments rather than rebuilding it separately.

Production deployment requires an approved release change.

## 11. Pipeline Security

- Use least-privilege GitHub Actions permissions.
- Protect main and production branches.
- Require pull request approvals.
- Use GitHub OIDC where supported.
- Avoid long-lived credentials.
- Never print secrets in workflow logs.
- Scan dependencies and container images.
- Pin third-party actions.
- Protect GitOps update permissions.
- Require approval for production deployment.

## 12. Rollback Strategy

Rollback should use a previously approved image version or digest.

The GitOps repository should be updated through a reviewed revert or release change.

Database schema changes must be backward-compatible where possible. Application rollback alone does not reverse database migrations.

## 13. Monitoring and Reporting

Track:

- Build success rate.
- Test success rate.
- Code coverage.
- Security vulnerabilities.
- Image build duration.
- Deployment frequency.
- Deployment failure rate.
- Recovery time after failed deployment.

## 14. Implementation Status

This document describes the target CI/CD architecture.

Individual workflows, security integrations, image publishing, GitOps updates, environment promotion, and rollback automation will be implemented incrementally.
```

## 3. Commit the documentation

Commit message:

`Add CI/CD pipeline architecture with GitHub Actions`

Click **Commit changes**.

## 4. Understand the complete pipeline

<box border radius="lg" padding={3} gap={2}>
  <title size="lg">MagNet CI/CD pipeline</title>
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **Developer commits code**

      <text color="secondary" size="xs">GitHub source repository</text>
    </list-item>
    <list-item>
      **GitHub Actions**

      <text color="secondary" size="xs">Build and test Java application</text>
    </list-item>
    <list-item>
      **Quality and security validation**

      <text color="secondary" size="xs">SonarQube · Dependency scanning · Trivy</text>
    </list-item>
    <list-item>
      **Docker image creation**

      <text color="secondary" size="xs">Versioned container artifact</text>
    </list-item>
    <list-item>
      **GitHub Container Registry**

      <text color="secondary" size="xs">Store approved image</text>
    </list-item>
    <list-item>
      **GitOps repository update**

      <text color="secondary" size="xs">Update deployment image reference</text>
    </list-item>
    <list-item>
      **Argo CD**

      <text color="secondary" size="xs">Synchronize Kubernetes deployment</text>
    </list-item>
    <list-item>
      **Kubernetes**

      <text color="secondary" size="xs">Run the new application version</text>
    </list-item>
  </list>
</box>

## 5. One important engineering principle

Do not rebuild a different image for every environment.

For example:

| Environment | Application image |
|---|---|
| Development | product-service:1.2.0 |
| QA | product-service:1.2.0 |
| Staging | product-service:1.2.0 |
| Production | product-service:1.2.0 |

Promote the same tested image, ideally referenced by its immutable digest. Only the environment configuration should change.

---

## Step 17 — Observability Architecture

Now we will design the monitoring and observability platform for MagNet.

We will cover:

1. Metrics with Prometheus.
2. Dashboards with Grafana.
3. Logs with Loki.
4. Distributed tracing with OpenTelemetry.
5. Trace visualization.
6. Alerting and incident management.
7. Business transaction monitoring.
8. Service-level indicators and objectives.

This is essential for operating an enterprise microservices platform where a single customer transaction may pass through several independent services.
