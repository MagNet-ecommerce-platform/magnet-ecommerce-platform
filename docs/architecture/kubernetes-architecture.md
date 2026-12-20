
# Kubernetes Architecture

## 1. Purpose

This document defines the target Kubernetes architecture for the MagNet eCommerce Platform.

Kubernetes will provide container orchestration, service discovery, deployment automation, scaling, workload management, and application recovery.

This document describes the proposed architecture, not a claim that all components have already been deployed.

## 2. Architecture Objectives

- Run microservices in a Kubernetes environment.
- Support independent application deployment.
- Provide service discovery and internal communication.
- Enable horizontal scaling.
- Support rolling updates and rollback.
- Improve application availability.
- Isolate workloads using namespaces.
- Integrate with Helm and Argo CD.
- Provide centralized monitoring and logging.
- Establish secure workload communication.

## 3. Proposed Technology Stack

| Component | Technology |
|---|---|
| Container Runtime | containerd |
| Orchestration | Kubernetes |
| Application Packaging | Helm |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Ingress | Kubernetes Ingress or Gateway API |
| Persistent Storage | CSI-compatible storage |
| Secrets Management | HashiCorp Vault |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Logging | Loki |
| Tracing | OpenTelemetry |

## 4. Kubernetes Cluster Architecture

The target environment will contain:

- Kubernetes Control Plane
- Worker Nodes
- Container Runtime
- Cluster Networking
- Persistent Storage
- Ingress Controller or Gateway
- Monitoring and Logging Components

### High-Level Architecture

```mermaid
flowchart TD
    USER[Customer and Admin Applications]
    LB[External Load Balancer]
    ING[Ingress Controller / Gateway]

    subgraph K8S[Kubernetes Cluster]
        subgraph CP[Control Plane]
            API[API Server]
            ETCD[(etcd)]
            SCHED[Scheduler]
            CTRL[Controller Manager]
        end

        subgraph WORKERS[Worker Nodes]
            GW[API Gateway Pods]
            ID[Identity Service Pods]
            PR[Product Service Pods]
            OR[Order Service Pods]
            PA[Payment Service Pods]
            IN[Inventory Service Pods]
            OT[Other Microservice Pods]
        end

        MON[Monitoring and Logging]
    end

    USER --> LB
    LB --> ING
    ING --> GW
    GW --> ID
    GW --> PR
    GW --> OR
    GW --> PA
    GW --> IN
    GW --> OT

    API --> ETCD
    SCHED --> API
    CTRL --> API
    MON --> WORKERS
```

## 5. Namespace Strategy

Namespaces will separate workloads and environments.

Proposed namespaces:

| Namespace | Responsibility |
|---|---|
| magnet-dev | Development workloads |
| magnet-qa | Quality assurance workloads |
| magnet-staging | Staging workloads |
| magnet-prod | Production workloads |
| magnet-monitoring | Monitoring and logging |
| magnet-ingress | Ingress and gateway infrastructure |
| argocd | GitOps controller |
| vault | Secrets management |

Production workloads must have separate access policies and resource quotas.

## 6. Kubernetes Workload Resources

### Deployment

Used to manage stateless microservice replicas and rolling updates.

### Service

Provides stable internal networking and service discovery.

### StatefulSet

Used for stateful workloads when required by their operational design.

### Job and CronJob

Used for one-time and scheduled background tasks.

### ConfigMap

Stores non-sensitive application configuration.

### Secret

Stores Kubernetes secret objects, protected by encryption at rest and strict access controls.

### Horizontal Pod Autoscaler

Automatically adjusts pod replica counts based on configured metrics.

## 7. Service Communication

Internal microservices will communicate using Kubernetes Services and DNS.

Example:

```text
http://product-service.magnet-prod.svc.cluster.local:8080
```

External traffic will enter through the ingress or Gateway API layer and then reach the API Gateway.

## 8. Application Deployment Example

Example Kubernetes Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: magnet-dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: ghcr.io/magnet-ecommerce-platform/product-service:1.0.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
```

This is an illustrative development configuration. Production replica counts and resource values must be established through performance testing.

## 9. Horizontal Scaling

Horizontal Pod Autoscaler will be used to scale application replicas.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service
  namespace: magnet-dev
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Production scaling policies should also consider memory, request rate, latency, and other application-specific metrics.

## 10. High Availability

The production Kubernetes environment should support:

- Multiple control plane nodes.
- Multiple worker nodes.
- Redundant ingress infrastructure.
- Pod anti-affinity where appropriate.
- Pod disruption budgets.
- Health probes.
- Rolling deployments.
- Cluster-level backup and recovery.
- Storage redundancy.

Critical services should not depend on a single pod or worker node.

## 11. Persistent Storage

Stateful workloads may require persistent storage.

Kubernetes PersistentVolumeClaims and StorageClasses will be used to request storage.

Database and Kafka production deployments should use storage architectures appropriate to their durability and recovery requirements.

The platform should evaluate whether PostgreSQL, Redis, and Kafka should be managed externally or operated within Kubernetes.

## 12. Security Architecture

- Apply Kubernetes RBAC.
- Use dedicated service accounts.
- Restrict workload permissions.
- Apply NetworkPolicies.
- Use Pod Security Standards.
- Run containers as non-root.
- Restrict privileged containers.
- Integrate workloads with Vault.
- Encrypt Kubernetes secrets at rest.
- Scan container images.
- Restrict access to the Kubernetes API server.

## 13. Helm Integration

Helm will package and manage Kubernetes application resources.

Proposed Helm structure:

```text
helm/
  charts/
    identity-service/
    customer-service/
    product-service/
    inventory-service/
    cart-service/
    checkout-service/
    order-service/
    payment-service/
    fulfillment-service/
    notification-service/
  environments/
    dev/
    qa/
    staging/
    production/
```

Helm values should be separated by environment.

## 14. Argo CD Integration

Argo CD will monitor the GitOps repository and synchronize approved Kubernetes configurations.

The GitOps repository will serve as the source of truth for deployed application versions and environment configuration.

Application images should be referenced using immutable version tags or digests.

Production deployments should use an approved promotion process.

## 15. Monitoring and Logging

The Kubernetes platform will integrate with:

- Prometheus for metrics.
- Grafana for dashboards.
- Loki for log aggregation.
- OpenTelemetry for distributed tracing.

Monitor:

- Node health.
- Pod health.
- CPU and memory.
- Restart counts.
- Network utilization.
- Application availability.
- Deployment status.
- Persistent storage capacity.

## 16. Backup and Disaster Recovery

The platform should establish backup and recovery procedures for:

- Kubernetes cluster configuration.
- etcd.
- Persistent volumes.
- Application configuration.
- GitOps repository.
- Critical databases.
- Kafka data where required.

Backup schedules, retention, RPO, and RTO must be established through business impact analysis and recovery testing.

## 17. Implementation Status

This document defines the target Kubernetes architecture.

Cluster provisioning, networking, storage, Helm charts, GitOps integration, security controls, monitoring, and disaster recovery will be implemented and validated incrementally.
```

## 3. Commit your changes

Use this commit message:

`Add Kubernetes architecture documentation`

Click **Commit changes**.

## 4. Understand the Kubernetes architecture

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">MagNet Kubernetes platform</title>
  <box background="surface-secondary" padding={3} radius="md" align="center">
    **External Traffic**

    <text color="secondary" size="xs">Customer Web · Mobile · Admin Portal</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="surface-secondary" padding={3} radius="md" align="center">
    **Load Balancer / Ingress**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border radius="md" padding={3} gap={2}>
    **Kubernetes Worker Nodes**
    <grid columns={2} gap={2}>
      {#each ["API Gateway","Identity Service","Product Service","Order Service","Payment Service","Inventory Service"] as service}
        <grid-item>
          <box background="surface-secondary" padding={2} radius="md" align="center">
            <text size="sm" weight="medium">{service}</text>
          </box>
        </grid-item>
      {/each}
    </grid>
  </box>
  <box align="center">
    <icon name="arrow-down-up" color="secondary"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Argo CD**

        <text color="secondary" size="xs">GitOps deployment</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2} align="center">
        **Prometheus**

        <text color="secondary" size="xs">Metrics monitoring</text>
      </box>
    </grid-item>
  </grid>
</box>

## 5. Important architecture decision

Before implementing Kubernetes, we need to distinguish between two deployment approaches:

- **Self-managed Kubernetes:** You provision and operate the cluster infrastructure.
- **Managed Kubernetes:** A cloud or infrastructure provider manages parts of the Kubernetes control plane.

For MagNet, we can document the architecture independently of the provider, then select the actual platform based on infrastructure availability, operational capability, cost, and reliability requirements.

---

## Step 14 — Helm Charts and Kubernetes Deployment Packaging

Next, we will design how every MagNet microservice gets packaged into reusable Helm charts.

We will cover:

1. Helm chart structure.
2. `Chart.yaml` and `values.yaml`.
3. Deployment templates.
4. Service templates.
5. Ingress configuration.
6. Environment-specific values.
7. Argo CD integration.
8. Helm release versioning.

**The next objective is to move from architecture documentation toward deployable Kubernetes configurations.**
