
# GitOps Architecture with Argo CD

## 1. Purpose

This document defines the target GitOps architecture for the MagNet eCommerce Platform using Argo CD and GitHub.

GitOps will provide a declarative, version-controlled, auditable, and consistent approach to Kubernetes application deployment.

The GitOps repository will serve as the source of truth for the desired application and infrastructure configuration.

## 2. Architecture Objectives

- Automate Kubernetes application deployments.
- Maintain deployment configurations in Git.
- Support multiple environments.
- Detect configuration drift.
- Enable controlled deployment promotion.
- Support deployment rollback.
- Improve deployment traceability.
- Separate application development from deployment management.

## 3. Proposed Technology Stack

| Component | Technology |
|---|---|
| Source Code | GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Container Registry | GitHub Container Registry |
| Orchestration | Kubernetes |
| Deployment Packaging | Helm |
| GitOps Controller | Argo CD |
| Secrets Management | HashiCorp Vault |
| Monitoring | Prometheus and Grafana |

## 4. GitOps Repository Structure

```text
magnet-ecommerce-gitops/
│
├── applications/
│   ├── dev/
│   ├── qa/
│   ├── staging/
│   └── production/
│
├── charts/
│   └── magnet-service/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   ├── staging/
│   └── production/
│
├── infrastructure/
│   ├── ingress/
│   ├── monitoring/
│   ├── vault/
│   └── networking/
│
├── argocd/
│   ├── projects/
│   └── applications/
│
└── docs/
    └── architecture/
```

## 5. GitOps Workflow

1. Developer commits application code.
2. GitHub Actions executes tests and quality checks.
3. CI builds the Docker image.
4. CI scans and publishes the image to GHCR.
5. An approved automation process updates the image reference in the GitOps repository.
6. Argo CD detects the GitOps change.
7. Argo CD synchronizes Kubernetes resources.
8. Kubernetes deploys the new application version.
9. Deployment health is monitored.
10. Failed deployments are investigated and rolled back through a controlled Git change.

## 6. High-Level Architecture

```mermaid
flowchart TD
    DEV[Developer]
    SRC[Application Source Repository]
    CI[GitHub Actions]
    REG[GitHub Container Registry]
    GITOPS[GitOps Repository]
    ARGO[Argo CD]
    K8S[Kubernetes Cluster]
    APP[MagNet Microservices]
    MON[Prometheus and Grafana]

    DEV --> SRC
    SRC --> CI
    CI --> REG
    CI --> GITOPS
    GITOPS --> ARGO
    ARGO --> K8S
    REG --> K8S
    K8S --> APP
    APP --> MON
```

## 7. Environment Management

MagNet will maintain four deployment environments.

### Development

- Frequent deployment.
- Feature integration.
- Developer testing.
- Early validation.

### QA

- Functional testing.
- Integration testing.
- Regression testing.
- Defect validation.

### Staging

- Production-like configuration.
- Release verification.
- Performance testing.
- User acceptance testing.

### Production

- Approved releases only.
- Controlled deployment.
- Monitoring and alerting.
- Rollback readiness.

## 8. Argo CD Application Management

Argo CD Applications will define:

- Application name.
- Source Git repository.
- Target revision.
- Helm chart path.
- Values files.
- Kubernetes destination.
- Namespace.
- Synchronization policy.

An App-of-Apps pattern or ApplicationSet may be adopted to manage multiple services and environments.

## 9. Synchronization Strategy

### Development

Automated synchronization may be enabled after successful CI validation.

### QA

Automated synchronization can be used for approved integration changes.

### Staging

Deployment should follow release-candidate promotion.

### Production

Production deployment should require explicit approval and a reviewed Git change.

## 10. Configuration Drift Detection

Argo CD will continuously compare the actual Kubernetes state against the desired state in Git.

When configuration drift is detected:

- Argo CD reports the difference.
- Operators investigate the cause.
- Approved changes are committed to Git.
- Argo CD synchronizes the approved desired state.

Self-healing should only be enabled after considering workloads that legitimately modify runtime state.

## 11. Rollback Strategy

Application rollback should be performed by reverting the relevant GitOps change or promoting a previously approved image version.

Database migrations must be designed with backward compatibility and a separate recovery strategy.

Rolling back an application image does not automatically reverse database changes.

## 12. Security Requirements

- Protect GitHub repositories with branch protection.
- Require pull request reviews for sensitive deployment changes.
- Apply least-privilege Argo CD permissions.
- Restrict production deployment access.
- Protect repository credentials.
- Integrate with Vault for secrets management.
- Avoid committing plaintext credentials.
- Audit deployment activities.
- Pin application images to immutable versions or digests.

## 13. Monitoring and Observability

Monitor:

- Argo CD application synchronization.
- Deployment health.
- Kubernetes pod status.
- Image pull failures.
- Deployment errors.
- Configuration drift.
- Application availability.
- Deployment duration.

Integrate Argo CD and Kubernetes monitoring with Prometheus and Grafana.

## 14. Implementation Status

This document defines the target GitOps architecture for MagNet.

Argo CD installation, repository configuration, application definitions, synchronization policies, promotion workflows, and production controls will be implemented incrementally.
```

## 3. Commit the file

Use this commit message:

`Add GitOps architecture with Argo CD`

Click **Commit changes**.

## 4. Understand the complete deployment workflow

<box border radius="lg" padding={3} gap={2}>
  <title size="lg">MagNet GitOps delivery pipeline</title>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    <icon name="github" size="xl"/>
    **Application Repository**
    <text color="secondary" size="xs">Java · Spring Boot · Microservices</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **GitHub Actions**
    <text color="secondary" size="xs">Build · Test · Scan</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **GHCR**

        <text color="secondary" size="xs">Container images</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **GitOps Repository**

        <text color="secondary" size="xs">Deployment manifests</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(32,140,220,0.10)" border={{size:1,color:"#278BD0"}} radius="md" padding={3} align="center">
    <icon name="git-branch" size="2xl" color="#278BD0"/>
    **Argo CD**
    <text color="secondary" size="xs">Detects Git changes and synchronizes Kubernetes</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Kubernetes Cluster**
    <text color="secondary" size="xs">Dev → QA → Staging → Production</text>
  </box>
</box>

## 5. Important: CI/CD versus GitOps

| GitHub Actions | Argo CD |
|---|---|
| Builds source code | Deploys Kubernetes resources |
| Runs automated tests | Monitors Git desired state |
| Scans dependencies | Detects configuration drift |
| Builds container images | Synchronizes deployments |
| Publishes images | Supports deployment recovery |

The two tools work together rather than replacing each other.

---

## Step 16 — CI/CD Pipeline Architecture with GitHub Actions

Now we will design the complete automated software delivery pipeline.

We will cover:

1. Git branching strategy.
2. Pull request validation.
3. Maven build and testing.
4. Code quality and security scanning.
5. Docker image creation.
6. Publishing images to GHCR.
7. Updating the GitOps repository.
8. Deployment promotion.
9. Release tagging and rollback.

**Our next milestone is to connect the entire MagNet development lifecycle—from developer commit to Kubernetes deployment.**
