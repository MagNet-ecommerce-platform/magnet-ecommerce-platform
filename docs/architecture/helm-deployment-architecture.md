
# Helm Deployment Architecture

## 1. Purpose

This document defines the target Helm-based deployment architecture for the MagNet eCommerce Platform.

Helm will package, configure, version, and deploy Kubernetes applications consistently across development, QA, staging, and production environments.

## 2. Architecture Objectives

- Standardize Kubernetes deployment configurations.
- Reuse deployment templates across microservices.
- Separate environment-specific configuration.
- Support application versioning.
- Simplify deployment and rollback.
- Integrate with Argo CD.
- Improve deployment consistency and maintainability.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Containerization | Docker |
| Orchestration | Kubernetes |
| Packaging | Helm |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Registry | GitHub Container Registry |

## 4. Proposed Helm Repository Structure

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
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── ingress.yaml
│           ├── configmap.yaml
│           ├── serviceaccount.yaml
│           └── hpa.yaml
│
└── environments/
    ├── dev/
    ├── qa/
    ├── staging/
    └── production/
```

## 5. Reusable Helm Chart

A reusable service chart should support:

- Application image and version.
- Replica count.
- Container port.
- CPU and memory resources.
- Environment variables.
- Health probes.
- Service configuration.
- Autoscaling.
- Security context.

## 6. Chart.yaml

Example:

```yaml
apiVersion: v2
name: magnet-service
description: Reusable Helm chart for MagNet microservices
type: application
version: 0.1.0
appVersion: "1.0.0"
```

## 7. values.yaml

Example:

```yaml
replicaCount: 2

image:
  repository: ghcr.io/magnet-ecommerce-platform/product-service
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 8080

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: "1"
    memory: 1Gi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

## 8. Deployment Template

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    app: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: {{ .Release.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

## 9. Environment-Specific Configuration

Each environment should have its own values file.

Example:

```text
environments/
  dev/
    product-service-values.yaml
  qa/
    product-service-values.yaml
  staging/
    product-service-values.yaml
  production/
    product-service-values.yaml
```

Development and QA may use smaller resource allocations, while production values must be based on performance testing and capacity planning.

Production secrets must be retrieved through an approved secrets management mechanism, not committed as plaintext Helm values.

## 10. Argo CD Integration

Argo CD will monitor the GitOps repository and deploy Helm applications.

The GitOps repository will define:

- Application name.
- Helm chart location.
- Target namespace.
- Environment-specific values files.
- Target Git revision.
- Automated synchronization policy.
- Prune and self-healing policies.

Production synchronization should follow an approved release and promotion process.

## 11. Helm Deployment Commands

Validate a chart:

```bash
helm lint ./charts/magnet-service
```

Render Kubernetes manifests:

```bash
helm template product-service ./charts/magnet-service \
  -f environments/dev/product-service-values.yaml
```

Install a development release:

```bash
helm upgrade --install product-service \
  ./charts/magnet-service \
  --namespace magnet-dev \
  --create-namespace \
  -f environments/dev/product-service-values.yaml
```

Inspect deployed releases:

```bash
helm list --all-namespaces
```

Rollback a release when appropriate:

```bash
helm rollback product-service 1 --namespace magnet-dev
```

## 12. Deployment Validation

Before deployment, validate:

- Helm chart syntax.
- Kubernetes resource configuration.
- Container image availability.
- Environment values.
- Security policies.
- Health probes.
- Resource requests and limits.
- Service connectivity.

## 13. Versioning Strategy

Helm chart versions and application image versions should be managed independently.

Use immutable application image versions and controlled chart releases.

Avoid deploying production workloads using the latest image tag.

## 14. Implementation Status

This document defines the target Helm deployment architecture.

Reusable charts, environment values, Argo CD applications, deployment validation, and release processes will be implemented incrementally.
```

## 3. Commit your changes

Use this commit message:

`Add Helm deployment architecture documentation`

Click **Commit changes**.

## 4. Understand how Helm works

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Helm Chart**
    <text size="xs" color="secondary">Reusable Kubernetes templates</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Dev Values**
        <text color="secondary" size="xs">Development</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **QA Values**
        <text color="secondary" size="xs">Testing</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Staging Values**
        <text color="secondary" size="xs">Pre-production</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Production Values**
        <text color="secondary" size="xs">Live environment</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(32,140,220,0.10)" border={{size:1,color:"#278BD0"}} radius="md" padding={3} align="center">
    **Kubernetes Deployment**
    <text color="secondary" size="xs">Configured workloads and services</text>
  </box>
</box>

One reusable chart can deploy multiple services, with different image names, resource allocations, replicas, and configuration.

---

## Step 15 — GitOps Architecture with Argo CD

Now we will connect the deployment architecture to your existing GitOps repository:

[MagNet GitOps Repository](https://github.com/MagNet-ecommerce-platform/magnet-ecommerce-gitops)

We will design:

1. Git as the deployment source of truth.
2. Argo CD architecture.
3. Application and environment repositories.
4. Automated synchronization.
5. Deployment promotion from Dev to QA to Staging to Production.
6. Drift detection and self-healing.
7. Rollback and release management.
8. GitHub Actions integration.

This is where the MagNet development, containerization, Kubernetes, and deployment workflows start coming together.
