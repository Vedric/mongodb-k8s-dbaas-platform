![MongoForge — Self-service MongoDB on Kubernetes](.github/project-banner.svg)

# MongoForge · Self-service MongoDB on Kubernetes

[![Lint](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/lint.yaml/badge.svg)](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/lint.yaml) [![Tests](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/test.yaml/badge.svg)](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/test.yaml) [![Release](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/release.yaml/badge.svg)](https://github.com/Vedric/mongodb-k8s-dbaas-platform/actions/workflows/release.yaml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

A product team needs a staging database for its orders service. With MongoForge, the team submits one YAML claim. Crossplane translates the request into Kubernetes resources, and the Percona Operator manages the replica set. Platform engineers can then test failover and restore the data to a specific point in time.

<p align="center">
  <img src="https://github.com/mongodb.png?size=64" height="32" alt="MongoDB" title="MongoDB"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/kubernetes/icon/color/kubernetes-icon-color.svg" height="32" alt="Kubernetes" title="Kubernetes"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/crossplane/icon/color/crossplane-icon-color.svg" height="32" alt="Crossplane" title="Crossplane"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/helm/icon/color/helm-icon-color.svg" height="32" alt="Helm" title="Helm"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/30269780?s=200&v=4" height="32" alt="Argo" title="Argo"> &nbsp;
  <img src="https://github.com/debezium.png?size=64" height="32" alt="Debezium" title="Debezium"> &nbsp;
  <img src="https://kafka.apache.org/logos/kafka_logo--simple.png" height="32" alt="Kafka" title="Kafka"> &nbsp;
  <img src="https://github.com/golang.png?size=64" height="32" alt="Go" title="Go"> &nbsp;
  <img src="https://github.com/cncf/artwork/raw/main/projects/prometheus/icon/color/prometheus-icon-color.svg" height="32" alt="Prometheus" title="Prometheus"> &nbsp;
  <img src="https://avatars.githubusercontent.com/u/7195757?s=200&v=4" height="32" alt="Grafana" title="Grafana">
</p>

[Architecture](#architecture) · [Quick start](#quick-start) · [Database claim](#database-claim) · [Recovery](#recovery) · [Testing](#testing) · [Documentation](#documentation)

## Architecture

```mermaid
flowchart TD
  A[Product team] -->|YAML claim| B[Crossplane]
  C[Git] --> D[Argo CD]
  D -->|Sync platform manifests| E[Percona Operator]
  B -->|Database resources| E
  E --> F[Replica set or sharded cluster]
  F --> G[Percona Backup for MongoDB]
  G --> H[MinIO]
  F --> I[Debezium]
  I --> J[Kafka]
  J --> K[Go consumer]
  F --> L[Metrics and logs]
  L --> M[Grafana]
```

| Responsibility | How it works |
| --- | --- |
| Platform delivery | Argo CD reconciles platform manifests from Git. Crossplane handles individual database requests. |
| Availability | Choose a three-member replica set or a sharded deployment with routers, config servers and multiple shards. |
| Tenant boundaries | Namespaces, resource quotas, limit ranges and network policies constrain workloads. |
| Data protection | PBM sends snapshots and oplog chunks to S3-compatible storage for point-in-time recovery. |
| Change events | Debezium reads MongoDB change streams. Strimzi manages Kafka and a Go consumer processes events. |

[Architecture guide](docs/architecture.md) · [Scaling runbook](docs/runbook-scaling.md) · [Failover runbook](docs/runbook-failover.md)

## Quick start

Use a disposable local environment with Docker, Git and Make. Check your Kubernetes context before installing components or running tests.

<details>
<summary><strong>Required tools and minimum versions</strong></summary>

| Purpose | Tools |
| --- | --- |
| Cluster | kind 0.20.0, kubectl 1.28 |
| Deployment | Helm 3.13, Kustomize 5.0 |
| Automation | jq 1.6, bats 1.10 |
| Quality checks | yamllint 1.33, ShellCheck 0.9, pre-commit 3.6 |

</details>

```bash
git clone https://github.com/Vedric/mongodb-k8s-dbaas-platform.git
cd mongodb-k8s-dbaas-platform
make help
make bootstrap
kubectl config current-context
kubectl get pods -A
```

Check the operator and replica set before loading data. Inspect the services already running and choose the targets you need.

### 🍃 Choose a workflow

| Goal | Make target |
| --- | --- |
| Install Crossplane, definitions and compositions | `make deploy-self-service` |
| Explore a sharded cluster | `make deploy-sharded` |
| Configure PBM, MinIO and backup schedules | `make deploy-backup` |
| Install metrics, dashboards and log collection | `make deploy-observability` |
| Deploy Kafka and Debezium | `make deploy-cdc` |
| Manage platform resources through GitOps | `make deploy-argocd` |
| Browse the OpenAPI definition | `make deploy-api-docs` |

With monitoring installed, load sample records and forward the local dashboard port.

```bash
make seed-data
make port-forward
# Grafana: http://localhost:3000
```

## Database claim

Once the Crossplane definition and composition are ready, this example requests a medium staging database. Review the namespace, version and connection secret name before applying it.

```yaml
apiVersion: dbaas.platform.local/v1alpha1
kind: MongoDBInstanceClaim
metadata:
  name: team-alpha-orders-db
  namespace: default
spec:
  parameters:
    teamName: alpha
    environment: staging
    size: M
    version: "7.0"
    backupEnabled: true
    monitoringEnabled: true
  compositionSelector:
    matchLabels:
      dbaas.platform.local/provider: percona
  writeConnectionSecretToRef:
    name: team-alpha-orders-db-conn
```

| Profile | CPU | Memory | Storage |
| --- | --- | --- | --- |
| S | 500m | 1 Gi | 10 Gi |
| M | 1 | 2 Gi | 20 Gi |
| L | 2 | 4 Gi | 50 Gi |

After reconciliation, check the tenant namespace, replica set, quotas, backup schedules and ServiceMonitor. Confirm that the connection secret exists without printing its contents.

## Observability

Prometheus collects metrics, Fluent Bit forwards logs to Loki, and Grafana brings both into the investigation.

| Question | Dashboard | Signals |
| --- | --- | --- |
| Is the secondary falling behind? | Replication | Lag, oplog window, elections and member states |
| Is memory pressure increasing? | WiredTiger | Cache use, dirty pages, evictions and checkpoint duration |
| Is the pool saturated? | Connections | Active and available connections by client |
| Which tenant is affected? | Tenant overview | Request rates, storage growth and resource usage |

Alert conditions include lag above 10 seconds, an oplog window below two hours, disk usage above 80%, a primary step-down or an unavailable member.

## Recovery

Daily snapshots provide a baseline. PBM archives oplog chunks every ten minutes so a restore can replay changes up to the requested point. Compare `dbHash` results as part of the integrity check.

| Lab objective | Target | What to measure |
| --- | --- | --- |
| Recovery point | 15 minutes | Gap between the incident and the newest recoverable write |
| Recovery time | 30 minutes | Time to restore the snapshot, replay the oplog and verify data |

Measure both in your environment before relying on them for a workload. Follow the [backup and restore runbook](docs/runbook-backup-restore.md).

## Security

Review [security configuration](security/) for cert-manager TLS, SCRAM-SHA-256, Vault credential rotation, WiredTiger encryption and audit logging. Check tenant network policies against the actual cluster network plugin.

## Testing

```bash
make lint
make test
```

> **Use an isolated cluster.** The following suites exercise restore operations, primary deletion, persistent volume loss and network partitions. Confirm the target context and recovery plan first.

```bash
make test-backup
make test-chaos
```

## Documentation

[Operator](operator/) · [Claims](self-service/) · [Clusters](clusters/) · [Backups](backup/) · [CDC](cdc/) · [Observability](observability/) · [GitOps](gitops/argocd/) · [Tests](tests/)

<details>
<summary><strong>Architecture decisions · ADR 001–008</strong></summary>

- [ADR 001 · Operator selection](docs/decisions/ADR-001-percona-vs-community-operator.md)
- [ADR 002 · Storage classes](docs/decisions/ADR-002-storage-class-selection.md)
- [ADR 003 · Crossplane and ApplicationSets](docs/decisions/ADR-003-crossplane-vs-argocd-appset.md)
- [ADR 004 · Backup strategy](docs/decisions/ADR-004-backup-strategy-pbm.md)
- [ADR 005 · Self-service schema](docs/decisions/ADR-005-self-service-xrd-design.md)
- [ADR 006 · Change data capture](docs/decisions/ADR-006-cdc-debezium-vs-change-streams.md)
- [ADR 007 · Chaos testing](docs/decisions/ADR-007-chaos-testing-approach.md)
- [ADR 008 · Argo CD and Crossplane responsibilities](docs/decisions/ADR-008-argocd-crossplane-complementary.md)

</details>

## Contributing

Branch from `develop`, use [Conventional Commits](https://www.conventionalcommits.org/), run `make lint` and open a pull request against `develop`. See the [changelog](CHANGELOG.md) for release history.

## License

[Apache License 2.0](LICENSE)
