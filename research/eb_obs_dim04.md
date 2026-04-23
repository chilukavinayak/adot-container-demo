# Research: Grafana Mimir Deployment Options on AWS and Architecture for Centralized Metrics Storage

> **Dimension:** EB-OBS-DIM04 | **Scope:** Grafana Mimir deployment modes, AWS architecture, S3 configuration, Helm/K8s deployment, Docker Compose, licensing, and operational complexity  
> **Sources:** 12+ authoritative sources including grafana.com/docs (T1), Grafana Labs blogs, GitHub discussions, Medium guides, and technical references. All citations in [^N^] format.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Mimir Architecture Components](#2-mimir-architecture-components)
3. [Deployment Modes](#3-deployment-modes)
4. [AWS S3 Object Storage Configuration](#4-aws-s3-object-storage-configuration)
5. [Helm Chart Deployment on EKS](#5-helm-chart-deployment-on-eks)
6. [Docker Compose / Single-Node Deployment](#6-docker-compose--single-node-deployment)
7. [Remote Write Configuration](#7-remote-write-configuration)
8. [Grafana Datasource Configuration](#8-grafana-datasource-configuration)
9. [Licensing: GEM vs Open Source Mimir](#9-licensing-gem-vs-open-source-mimir)
10. [Mimir vs Amazon Managed Prometheus (AMP)](#10-mimir-vs-amazon-managed-prometheus-amp)
11. [Memberlist / Gossip Ring Configuration](#11-memberlist--gossip-ring-configuration)
12. [Operational Complexity Estimates](#12-operational-complexity-estimates)
13. [References](#13-references)

---

## 1. Executive Summary

Grafana Mimir is an open-source, horizontally scalable, multi-tenant time-series database designed for long-term storage of Prometheus metrics. It was started at Grafana Labs in 2022 (forked from Cortex) and is released under the AGPLv3 license [^85^]. Mimir addresses Prometheus's key limitations: single-node storage constraints, limited retention, and lack of native multi-tenancy. It supports 1 billion+ active series, uses object storage (S3, GCS, Azure Blob) for durable long-term retention, and is 100% compatible with Prometheus remote write, PromQL, and alerting [^85^].

For AWS deployments, Mimir can run in:
- **Monolithic mode** (single binary, all components in one process) for small scale or evaluation
- **Microservices mode** (each component deployed separately) for production at scale, typically on EKS using the `mimir-distributed` Helm chart
- **Docker Compose** for local development and testing

Starting with version 3.0, Mimir supports two architectures: **Ingest Storage** (preferred, uses Kafka to decouple read/write) and **Classic** (stateful ingesters with WAL) [^12^] [^84^].

---

## 2. Mimir Architecture Components

Mimir uses a microservices-based architecture where all components compile into a single binary, and the `-target` parameter determines which component(s) run [^12^]. The key components are [^76^] [^78^]:

| Component | Responsibility | Stateful? |
|---|---|---|
| **Distributor** | Entry point for write path. Receives remote write requests, validates samples, enforces rate limits, shards/ingests data | Stateless |
| **Ingester** | Batches samples in memory, creates compressed TSDB blocks, uploads to object storage. In classic mode also handles WAL recovery | Stateful (WAL + local TSDB) |
| **Querier** | Executes PromQL queries by fetching data from ingesters (recent) and store-gateways (historical) | Stateless |
| **Query-Frontend** | Splits/shards long-range queries, caches results (via Memcached), provides Prometheus-compatible API. Primary read path entry point | Stateless |
| **Query-Scheduler** | Optional component that maintains an in-memory query queue (alternative to query-frontend's internal queue) | Stateless |
| **Store-Gateway** | Serves historical data from object storage. Downloads bucket index and index headers to local disk for fast querying | Stateful (index-header cache) |
| **Compactor** | Merges/deduplicates TSDB blocks, updates bucket index, deletes expired blocks. Reduces storage costs and improves query speed | Stateless |
| **Ruler** | Evaluates recording and alerting rules at configurable intervals. Supports internal and remote evaluation modes | Stateless |
| **(Optional) Alertmanager** | Handles alert routing and notifications for firing alerts from the ruler | Stateless |

### Data Flow Diagram

```
Write Path:
Prometheus/Alloy --[remote_write]--> Distributor --> Ingester --> Object Storage (S3)
                                           |
                                    (In ingest storage:
                                     Distributor --> Kafka --> Ingester)

Read Path:
Grafana/Client --> Query-Frontend --> Query-Scheduler --> Querier --> Ingester (recent)
                                                          |
                                                          --> Store-Gateway (historical) --> S3
```

### Key Component Details

**Distributor** [^81^]:
- Stateless entry point for writes
- Supports Prometheus remote write v1/v2, OTLP, Influx protocols
- Validates incoming data (label lengths, sample timestamps, exemplars)
- Enforces per-tenant rate limits (request rate and ingestion rate)
- Returns HTTP 429 when limits exceeded; clients should retry

**Ingester** [^83^] [^87^]:
- In **classic architecture**: Stateful component receiving writes directly from distributors. Maintains in-memory series + WAL on persistent disk (EBS for AWS). Each series replicated to 3 ingesters by default. Creates TSDB blocks every 2 hours, uploads to S3 [^87^].
- In **ingest storage architecture** (preferred since v3.0): Ingesters consume from Kafka partitions instead of receiving direct writes. This decouples read and write paths, improving reliability. Each ingester owns exactly one Kafka partition; assign 2 ingesters per partition for HA (replication factor of 2 at Kafka level) [^83^] [^84^].

**Query-Frontend** [^136^]:
- Splits long-range queries by time interval (default 24h)
- Shards queries across multiple queriers for parallel execution
- Caches query results in Memcached for reuse
- Aligns queries with step parameter to improve cacheability (violates strict PromQL conformance but improves performance)
- Supports query sharding based on cardinality estimation [^127^]

**Store-Gateway** [^89^]:
- Required for historical queries (data older than what's in ingesters)
- Downloads bucket index periodically to discover tenant blocks
- Downloads index headers to local disk (recommend persistent disk, e.g., EBS or StatefulSet PVC in K8s)
- Only downloads required chunks at query time (not full blocks)
- Can share Memcached metadata cache with queriers [^132^]

**Compactor** [^80^]:
- Stateless but requires significant disk space and CPU
- **Vertical compaction**: Merges blocks from same time range across ingesters, deduplicates replicated samples
- **Horizontal compaction**: Merges adjacent time-range blocks into larger blocks
- Configurable concurrency (`-compactor.compaction-concurrency`)
- Supports shuffle sharding for multi-tenant environments
- Tested to 500M+ active series with split-and-merge compaction algorithm [^86^]

**Ruler** [^130^]:
- Optional component for recording rules (pre-compute expensive queries) and alerting rules
- Two operational modes:
  - **Internal** (default): Built-in querier/distributor, connects directly to ingesters/store-gateways
  - **Remote**: Delegates evaluation to query-frontend (enables query sharding acceleration)
- Rules stored in object storage (S3, GCS, Azure, Swift, or local filesystem)
- Horizontal scalability via hash ring sharding of rule groups [^126^]
- Supports `mimirtool` CLI and HTTP API for rule management

---

## 3. Deployment Modes

Grafana Mimir offers two deployment modes controlled by the `-target` parameter [^8^] [^4^]:

### 3.1 Monolithic Mode (`-target=all`)

All required components run in a **single process**. Ideal for getting started, development environments, and small-scale production.

**Trade-offs:**
- **Pros**: Simplest to deploy, minimal configuration, single binary to manage, works well for <1M active series
- **Cons**: Cannot scale components independently; scaling requires scaling the entire binary together; not recommended for large-scale deployments
- **Can be horizontally scaled** by running multiple monolithic binaries behind a load balancer (e.g., nginx) for HA, but all components scale together [^8^]

**When to use**: Small teams, single-cluster monitoring, evaluation/poc, <10K samples/sec, limited SRE bandwidth.

### 3.2 Microservices Mode

Each component runs in a **separate process** (e.g., `-target=ingester`, `-target=distributor`, `-target=querier`). Enables independent scaling and granular failure domains. Recommended for production environments [^8^].

**Trade-offs:**
- **Pros**: Independent horizontal scaling per component (scale ingesters for write load, queriers for query load), granular failure domains, optimal resource allocation, recommended for >1M active series
- **Cons**: Higher operational complexity, more components to monitor, requires Kubernetes (typically), more configuration

**When to use**: Production environments, multi-cluster centralized metrics, >100K samples/sec, teams with dedicated platform/SRE resources.

### 3.3 Read-Write Mode (Experimental)

A third experimental mode that groups components into read, write, and backend services [^4^]. Not yet recommended for production.

### 3.4 Architecture Selection (Classic vs Ingest Storage)

Starting with Mimir 3.0, there are two internal architectures [^12^] [^84^]:

| Architecture | Description | Best For |
|---|---|---|
| **Ingest Storage** (preferred) | Uses Kafka as central pipeline. Distributors write to Kafka; ingesters consume. Decouples read/write paths. | New deployments, high reliability requirements, large scale |
| **Classic** | Stateful ingesters with local WAL participate in both writes and reads. Simpler but less resilient. | Smaller deployments, simpler operational requirements |

The Helm chart defaults to ingest storage architecture as of recent versions [^88^].

---

## 4. AWS S3 Object Storage Configuration

Mimir requires object storage for three distinct purposes [^10^]:
- **blocks_storage**: TSDB blocks containing the actual metrics data
- **ruler_storage**: Recording and alerting rule definitions
- **alertmanager_storage**: Alertmanager state and configuration

> **Important**: Blocks storage CANNOT be in the same bucket/path as ruler or alertmanager stores. Mimir will fail to start if they overlap [^10^].

### 4.1 Common S3 Configuration Pattern

Use the `common` configuration block to avoid repetition, then override per-component bucket names [^7^] [^10^]:

```yaml
# mimir.yaml - S3 configuration for AWS
common:
  storage:
    backend: s3
    s3:
      endpoint: s3.us-east-2.amazonaws.com      # Do NOT prefix with bucket name
      region: us-east-2
      secret_access_key: "${AWS_SECRET_ACCESS_KEY}"  # Injected via env var
      access_key_id: "${AWS_ACCESS_KEY_ID}"          # Injected via env var

blocks_storage:
  backend: s3
  s3:
    bucket_name: mimir-blocks
    # Inherits endpoint, region, credentials from common
  tsdb:
    dir: /data/tsdb                          # Local WAL and head block dir
  bucket_store:
    sync_dir: /data/tsdb-sync                # Sync directory for bucket index

alertmanager_storage:
  backend: s3
  s3:
    bucket_name: mimir-alertmanager

ruler_storage:
  backend: s3
  s3:
    bucket_name: mimir-ruler
```

### 4.2 Using IAM Roles for Service Accounts (IRSA) on EKS

For EKS deployments, the recommended approach is IRSA instead of static credentials [^11^] [^90^]:

```yaml
# Helm values.yaml snippet for IRSA
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<account-id>:role/mimir-s3-access-role

mimir:
  structuredConfig:
    common:
      storage:
        backend: s3
        s3:
          endpoint: s3.us-east-1.amazonaws.com
          region: us-east-1
          # No access keys needed - IRSA provides credentials
    blocks_storage:
      s3:
        bucket_name: my-mimir-blocks
    ruler_storage:
      s3:
        bucket_name: my-mimir-ruler
    alertmanager_storage:
      s3:
        bucket_name: my-mimir-alertmanager
```

### 4.3 Required S3 IAM Permissions

The IAM policy attached to the role needs these S3 actions [^11^]:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::mimir-blocks-bucket",
        "arn:aws:s3:::mimir-blocks-bucket/*",
        "arn:aws:s3:::mimir-ruler-bucket",
        "arn:aws:s3:::mimir-ruler-bucket/*",
        "arn:aws:s3:::mimir-alertmanager-bucket",
        "arn:aws:s3:::mimir-alertmanager-bucket/*"
      ],
      "Action": [
        "s3:GetAccountPublicAccessBlock",
        "s3:GetBucketAcl",
        "s3:GetBucketLocation",
        "s3:GetBucketPolicyStatus",
        "s3:GetBucketPublicAccessBlock",
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetLifecycleConfiguration",
        "s3:PutLifecycleConfiguration",
        "s3:*Object"
      ]
    }
  ]
}
```

### 4.4 Endpoint Format Notes

- Do **NOT** prefix the endpoint with the bucket name. Use `s3.us-east-1.amazonaws.com`, NOT `my-bucket.s3.amazonaws.com` [^10^]
- For VPC endpoint/private S3 access, use the VPC endpoint DNS name
- Mimir does **NOT** create buckets automatically; pre-create them with appropriate lifecycle policies [^10^]

---

## 5. Helm Chart Deployment on EKS

The official `mimir-distributed` Helm chart deploys Mimir in microservices mode on Kubernetes [^18^] [^88^]. It is the same chart for both OSS Mimir and Grafana Enterprise Metrics (GEM).

### 5.1 Helm Repository Setup

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 5.2 Key values.yaml Overrides for AWS

```yaml
# values.yaml for AWS EKS deployment with S3 and ingest storage
mimir:
  structuredConfig:
    # Common storage configuration
    common:
      storage:
        backend: s3
        s3:
          endpoint: s3.us-east-1.amazonaws.com
          region: us-east-1

    # Separate buckets for each storage type
    blocks_storage:
      backend: s3
      s3:
        bucket_name: my-mimir-blocks
      tsdb:
        dir: /data/tsdb
      bucket_store:
        sync_dir: /data/tsdb-sync

    ruler_storage:
      backend: s3
      s3:
        bucket_name: my-mimir-ruler

    alertmanager_storage:
      backend: s3
      s3:
        bucket_name: my-mimir-alertmanager

    # Compactor settings
    compactor:
      data_dir: /data

    # Multi-tenancy (enable for shared clusters)
    multitenancy_enabled: false

    # Query frontend optimizations
    frontend:
      align_queries_with_step: true
      log_queries_longer_than: 10s

    # Ingester ring settings
    ingester:
      ring:
        final_sleep: 0s
        num_tokens: 512
      instance_limits:
        max_ingestion_rate: 0

    # Memberlist configuration for ring coordination
    memberlist:
      abort_if_cluster_join_fails: false
      compression_enabled: true

    # Server tuning for high throughput
    server:
      log_level: info
      grpc_server_max_concurrent_streams: 1000
      grpc_server_max_recv_msg_size: 104857600
      grpc_server_max_send_msg_size: 104857600

    # Per-tenant limits
    limits:
      ingestion_rate: 80000
      max_global_series_per_user: 0
      max_global_series_per_metric: 0
      max_label_names_per_series: 40

# Disable bundled MinIO (use S3 instead)
minio:
  enabled: false

# Service account with IRSA
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<account-id>:role/mimir-s3-role

# Component replicas (adjust for scale)
ingester:
  replicas: 3
  persistentVolume:
    enabled: true
    size: 50Gi
  zoneAwareReplication:
    enabled: true

distributor:
  replicas: 2

querier:
  replicas: 2

query_frontend:
  replicas: 2

store_gateway:
  replicas: 3
  persistentVolume:
    enabled: true
    size: 20Gi
  zoneAwareReplication:
    enabled: true

compactor:
  replicas: 1
  persistentVolume:
    enabled: true
    size: 100Gi

ruler:
  enabled: true
  replicas: 1

alertmanager:
  enabled: true
  replicas: 1
```

### 5.3 Sizing Plans

The Helm chart includes example values files for different scales [^88^]:

| File | Scale | Use Case |
|---|---|---|
| `values.yaml` | Default/testing | Non-production, bundled MinIO |
| `small.yaml` | ~1M active series | Higher scale testing, single replicas |
| `large.yaml` | ~10M active series | Production use, HA enabled |

### 5.4 Production Helm Deployment Considerations [^18^]

1. **Object storage**: Configure S3 (or GCS/Azure) before deploying; disable MinIO
2. **Ingest storage**: Configure external Kafka or use the embedded Kafka for demo only
3. **High availability**: Deploy redundant Prometheus/Alloy instances before Mimir for write-path redundancy
4. **Zone awareness**: Enable for ingesters and store-gateways across availability zones
5. **Persistent volumes**: Required for ingesters (WAL), store-gateways (index headers), and compactors (compaction workspace)
6. **Rollout operator**: The Helm chart includes a rollout operator for safe rolling updates of stateful components

### 5.5 Deploying with Flux CD (GitOps) [^1^]

For GitOps workflows, the Helm chart can be managed via Flux CD:

```yaml
# HelmRelease for Flux CD
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: mimir
  namespace: monitoring
spec:
  interval: 15m
  chart:
    spec:
      chart: mimir-distributed
      version: ">=5.0.0 <6.0.0"
      sourceRef:
        kind: HelmRepository
        name: grafana
        namespace: flux-system
  values:
    mimir:
      structuredConfig:
        common:
          storage:
            backend: s3
            s3:
              bucket_name: my-mimir-blocks
              endpoint: s3.us-east-1.amazonaws.com
              region: us-east-1
        blocks_storage:
          s3:
            bucket_name: my-mimir-blocks
        ruler_storage:
          s3:
            bucket_name: my-mimir-ruler
        alertmanager_storage:
          s3:
            bucket_name: my-mimir-alertmanager
        limits:
          compactor_blocks_retention_period: 8760h  # 1 year retention
    minio:
      enabled: false
```

---

## 6. Docker Compose / Single-Node Deployment

For evaluation, development, or small-scale deployments, Docker Compose provides a quick path to a working Mimir stack [^15^] [^16^] [^14^] [^3^].

### 6.1 Single-Process Monolithic with Filesystem Storage (Evaluation Only)

```yaml
# demo.yaml - NOT for production
multitenancy_enabled: false

blocks_storage:
  backend: filesystem
  filesystem:
    dir: /tmp/mimir/data/tsdb
  tsdb:
    dir: /tmp/mimir/tsdb

compactor:
  data_dir: /tmp/mimir/compactor
  sharding_ring:
    kvstore:
      store: memberlist

distributor:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist

ingester:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
    replication_factor: 1

ruler_storage:
  backend: filesystem
  filesystem:
    dir: /tmp/mimir/rules

server:
  http_listen_port: 9009
  log_level: error

store_gateway:
  sharding_ring:
    replication_factor: 1
```

```bash
docker run -d \
  --name mimir \
  -p 9009:9009 \
  -v $(pwd)/demo.yaml:/etc/mimir/demo.yaml \
  grafana/mimir:latest \
  -config.file=/etc/mimir/demo.yaml
```

### 6.2 Docker Compose Stack with Prometheus, Grafana, and S3-Compatible MinIO

The official tutorial provides a complete stack [^15^]:

```bash
# Clone the Mimir repo for the official tutorial
git clone https://github.com/grafana/mimir.git
cd mimir/docs/sources/mimir/get-started/play-with-grafana-mimir/
docker-compose up
```

This starts:
- 3 Mimir instances in monolithic mode (HA with replication factor 3)
- MinIO (S3-compatible storage)
- Prometheus (scrapes Mimir, remote writes back)
- Grafana (preinstalled datasource and dashboards)
- NGINX load balancer
- Multi-tenancy enabled (tenant ID: `demo`)

Exposed ports:
- Grafana: `http://localhost:9000`
- Mimir API: `http://localhost:9009`

### 6.3 Production-Oriented Docker Compose (Monolithic with S3)

```yaml
# docker-compose.yml
version: "3.8"

services:
  mimir:
    image: grafana/mimir:latest
    command:
      - -config.file=/etc/mimir.yaml
      - -target=all
    ports:
      - "9009:9009"
    volumes:
      - ./mimir.yaml:/etc/mimir.yaml
      - mimir_data:/data
    environment:
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
    restart: unless-stopped
    networks:
      - mimir-net

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yaml:/etc/prometheus/prometheus.yml
    depends_on:
      - mimir
    networks:
      - mimir-net

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: Admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - mimir
    networks:
      - mimir-net

volumes:
  mimir_data:
  grafana_data:

networks:
  mimir-net:
    driver: bridge
```

With corresponding `mimir.yaml`:
```yaml
target: all
multitenancy_enabled: false

common:
  storage:
    backend: s3
    s3:
      endpoint: s3.us-east-1.amazonaws.com
      region: us-east-1
      access_key_id: "${AWS_ACCESS_KEY_ID}"
      secret_access_key: "${AWS_SECRET_ACCESS_KEY}"

blocks_storage:
  s3:
    bucket_name: my-mimir-blocks
  tsdb:
    dir: /data/tsdb

ruler_storage:
  s3:
    bucket_name: my-mimir-ruler

alertmanager_storage:
  s3:
    bucket_name: my-mimir-alertmanager

server:
  http_listen_port: 9009
  log_level: info

memberlist:
  bind_port: 7946
  join_members: []
```

---

## 7. Remote Write Configuration

Mimir receives metrics via the Prometheus remote write API. The endpoint format is standard [^56^] [^3^]:

### 7.1 Basic Remote Write URL Format

```
http://<mimir-distributor-address>:<port>/api/v1/push
```

**Common endpoint examples:**

| Deployment Type | Remote Write URL |
|---|---|
| Monolithic (Docker) | `http://mimir:9009/api/v1/push` |
| Monolithic (K8s via nginx) | `http://mimir-nginx.mimir.svc:80/api/v1/push` |
| Microservices (direct to distributor) | `http://mimir-distributor.mimir.svc:8080/api/v1/push` |
| External (with ingress) | `https://mimir.example.com/api/v1/push` |

### 7.2 Prometheus Configuration

```yaml
# prometheus.yaml
remote_write:
  - url: http://mimir-distributor.mimir.svc.cluster.local:8080/api/v1/push
    
    # Required when multi-tenancy is enabled
    headers:
      X-Scope-OrgID: "tenant-1"
    
    # Queue configuration for throughput tuning
    queue_config:
      capacity: 10000
      max_shards: 50
      min_shards: 1
      max_samples_per_send: 5000
      batch_send_deadline: 5s
      min_backoff: 30ms
      max_backoff: 5s
    
    # Optional: filter metrics with relabeling
    write_relabel_configs:
      - sourceLabels: [__name__]
        regex: '(up|node_.*|container_.*)'
        action: keep
```

### 7.3 Grafana Alloy Configuration

```hcl
// alloy-config.river
prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir:9009/api/v1/push"
    
    headers = {
      "X-Scope-OrgID" = "tenant-1"  # For multi-tenancy
    }
    
    queue_config {
      capacity             = 10000
      max_shards           = 10
      min_shards           = 1
      max_samples_per_send = 5000
      batch_send_deadline  = "5s"
    }
  }
}

prometheus.scrape "targets" {
  targets = [
    {"__address__" = "localhost:9090"},
  ]
  forward_to = [prometheus.remote_write.mimir.receiver]
  scrape_interval = "15s"
}
```

### 7.4 Multi-Tenancy Header

When `multitenancy_enabled: true`, every request must include the `X-Scope-OrgID` header to identify the tenant [^12^] [^56^]. Authentication/authorization is handled by an external reverse proxy (nginx, ingress, etc.).

---

## 8. Grafana Datasource Configuration

Mimir exposes a Prometheus-compatible query API. In Grafana, add Mimir as a **Prometheus** datasource type (NOT a native Mimir type) [^3^] [^56^].

### 8.1 Basic Datasource Configuration

**Via Grafana UI:**
1. Navigate to Configuration -> Data Sources
2. Click "Add data source"
3. Select **Prometheus**
4. URL: `http://mimir-nginx.mimir.svc:80/prometheus` (or `http://mimir:9009/prometheus` for monolithic)
5. Click "Save & Test"

**Via Provisioning (YAML):**

```yaml
# grafana-datasources.yaml
apiVersion: 1
datasources:
  - name: Mimir
    type: prometheus
    access: proxy
    url: http://mimir-query-frontend.mimir.svc.cluster.local:8080/prometheus
    jsonData:
      httpHeaderName1: X-Scope-OrgID
      timeInterval: 30s
    secureJsonData:
      httpHeaderValue1: "tenant-1"   # Your tenant ID
    isDefault: true
```

### 8.2 Query Endpoint Notes

| Deployment Mode | Query URL |
|---|---|
| Monolithic | `http://mimir:9009/prometheus` |
| Microservices (via nginx) | `http://mimir-nginx.mimir.svc:80/prometheus` |
| Microservices (direct query-frontend) | `http://mimir-query-frontend.mimir.svc:8080/prometheus` |

The `/prometheus` path exposes the Prometheus-compatible API for queries, metadata, and label values [^3^].

---

## 9. Licensing: GEM vs Open Source Mimir

### 9.1 Open Source Mimir

- **License**: AGPLv3 [^85^]
- **Cost**: Free to use, self-hosted
- **Features**: All core metrics storage, querying, multi-tenancy, horizontal scaling, S3/GCS/Azure backends
- **Support**: Community (GitHub, Grafana Labs community forums)
- **When to use**: Cost-sensitive, have SRE expertise, need full control, comfortable with AGPL obligations

### 9.2 Grafana Enterprise Metrics (GEM)

- **License**: Commercial (requires license from Grafana Labs) [^79^]
- **Cost**: Contact Grafana Labs Sales for pricing [^79^]
- **Base**: Built on open-source Mimir; the `enterprise-metrics` binary can drop into an existing Mimir deployment [^79^]
- **Additional Features** [^79^]:
  - **Tenant management**: Built-in API and Grafana plugin for managing hundreds of tenants
  - **Token-based authentication**: Create/manage tokens with configurable access parameters
  - **Remote-write rule forwarding**: Forward series from metrics tenant to any Prometheus remote-write endpoint
  - **Fine-grained access control**: Granular control over user data access
  - **Scalability enhancements**: Time-based sharding during compaction for tenants with hundreds of millions of active series
  - **Out-of-the-box self-monitoring**: Built-in metrics and dashboards for deployment health
  - **Per-tenant usage insights**: Compare read/write volumes across tenants
  - **OSS compatible**: Can migrate between OSS and Enterprise
- **Support**: Grafana Labs commercial support
- **When to use**: Need enterprise support, advanced tenant management, compliance requirements, or scalability beyond typical OSS deployments

### 9.3 Grafana Cloud Metrics

- **License**: SaaS offering from Grafana Labs [^85^]
- **Cost**: Free tier up to 10K metrics; paid tiers for larger volumes
- **When to use**: Want fully managed, no operational overhead

---

## 10. Mimir vs Amazon Managed Prometheus (AMP)

| Factor | Self-Hosted Grafana Mimir | Amazon Managed Service for Prometheus (AMP) |
|---|---|---|
| **Operational Model** | Self-managed on your infrastructure | Fully managed by AWS |
| **Deployment** | EKS (Helm), ECS, EC2, or Docker Compose | AWS-managed backend; you run scrapers/collectors |
| **Cost Model** | Infrastructure (EC2/EBS/S3) + SRE labor | Per-sample ingestion (~$0.03/million samples) + storage |
| **Cost at 50K samples/sec** | ~$2,500/month (infra + SRE labor) [^58^] | ~$3,900-4,000/month (ingestion + storage) [^58^] |
| **Scale Economics** | Better at very high volume (>500K samples/sec) | Linear with ingestion; predictable but can spike |
| **Multi-tenancy** | Built-in with X-Scope-OrgID header | Workspace-scoped; limited cross-tenant features |
| **Retention** | Configurable (years) via S3 lifecycle | Default + extended storage costs |
| **Query Engine** | Full PromQL + query sharding + caching | PromQL-compatible; some API nuances [^128^] |
| **High Availability** | Configurable (replication factor, zone awareness) | AWS-managed HA |
| **Data Sovereignty** | Full control over data location/encryption | AWS-controlled; regional workspaces |
| **Alerting/Rules** | Built-in Ruler + Alertmanager | Managed alerting; verify rule support [^128^] |
| **Operational Burden** | High: upgrades, scaling, troubleshooting, compaction tuning | Low: AWS handles backend operations |
| **Required Team** | Platform/SRE team (2-5 FTE for large deployments) | Minimal: just configure scrapers |
| **Networking** | Full control: VPC, PrivateLink, ingress rules | VPC endpoint support varies by region [^128^] |
| **Vendor Lock-in** | Low (open source, portable) | Medium (AWS-specific APIs, IAM integration) |
| **Best For** | Large scale, cost optimization at volume, custom retention, full control | Small-medium scale, quick start, minimal ops, AWS-native |

### 10.1 Decision Guidance

**Choose Mimir when**:
- You ingest >100K samples/sec and want to optimize costs at scale
- You need years of retention with S3 lifecycle control
- You have a platform/SRE team (2+ engineers) to operate it
- You need advanced multi-tenancy with tenant federation
- You want query sharding, custom compaction, and full control over the query path
- You prefer open-source with no vendor lock-in

**Choose AMP when**:
- You want to get started immediately without managing a metrics backend
- Your ingestion is <50K samples/sec and costs are manageable
- You have limited SRE/platform engineering resources
- You want AWS-native IAM authentication and integration
- You prefer predictable per-sample pricing over infrastructure management

---

## 11. Memberlist / Gossip Ring Configuration

Mimir uses a distributed hash ring for component coordination (ingesters, distributors, rulers, compactors, store-gateways) [^57^]. The ring enables consistent hashing for data distribution and work sharding.

### 11.1 KV Store Backends

Mimir supports three ring backends [^57^]:

| Backend | Description | Best For |
|---|---|---|
| **Memberlist** (recommended) | Gossip protocol, peer-to-peer, no external dependencies | Most deployments, especially Kubernetes |
| **Consul** | External Consul cluster | Existing Consul infrastructure |
| **etcd** | External etcd cluster | Existing etcd infrastructure (e.g., from Kubernetes) |

### 11.2 Memberlist Configuration (Recommended for EKS)

```yaml
# mimir.yaml - Memberlist configuration for Kubernetes
common:
  ring:
    kvstore:
      store: memberlist

memberlist:
  # Bind to all interfaces
  bind_addr: ["0.0.0.0"]
  bind_port: 7946
  
  # Advertise pod IP (required in Kubernetes)
  advertise_addr: "${POD_IP}"
  advertise_port: 7946
  
  # DNS-based discovery using headless service
  join_members:
    - "dns+mimir-gossip-ring.mimir.svc.cluster.local:7946"
  
  # Cluster isolation (prevents cross-cluster gossip)
  cluster_label: "production-mimir"
  cluster_label_verification_disabled: false
  
  # Gossip tuning
  gossip_interval: 200ms
  gossip_nodes: 3
  pull_push_interval: 30s
  
  # Compression for reduced bandwidth
  compression_enabled: true
  
  # Failure detection
  max_join_backoff: 1m
  max_join_retries: 10
  dead_node_reclaim_time: 0s
```

### 11.3 Per-Component Ring Configuration

```yaml
# Ingester ring
ingester:
  ring:
    kvstore:
      store: memberlist
      prefix: "collectors/"
    replication_factor: 3
    num_tokens: 128
    heartbeat_period: 15s
    heartbeat_timeout: 1m
    instance_id: "${POD_NAME}"
    instance_addr: "${POD_IP}"
    instance_port: 9095
    zone_awareness_enabled: true
    instance_availability_zone: "${AVAILABILITY_ZONE}"

# Store-gateway ring
store_gateway:
  sharding_ring:
    kvstore:
      store: memberlist
      prefix: "collectors/"
    replication_factor_for_each_tenant: 3
    zone_awareness_enabled: true
    heartbeat_period: 15s
    heartbeat_timeout: 1m

# Compactor ring
compactor:
  ring:
    kvstore:
      store: memberlist
      prefix: "collectors/"
    wait_stability_min_duration: 1m
    wait_stability_max_duration: 5m

# Ruler ring
ruler:
  ring:
    kvstore:
      store: memberlist
      prefix: "rulers/"
    replication_factor: 2
    num_tokens: 128
    heartbeat_period: 15s
    heartbeat_timeout: 1m
```

### 11.4 Helm Values for Memberlist

```yaml
# In values.yaml for mimir-distributed Helm chart
mimir:
  structuredConfig:
    memberlist:
      abort_if_cluster_join_fails: false
      compression_enabled: true
    ingester:
      ring:
        num_tokens: 512
        final_sleep: 0s
```

### 11.5 Troubleshooting Ring Issues [^57^]

```bash
# Check memberlist connectivity
kubectl exec -it mimir-ingester-0 -n mimir -- \
  wget -q -O- http://localhost:8080/memberlist

# View ingester ring state
kubectl exec -it mimir-ingester-0 -n mimir -- \
  wget -q -O- http://localhost:8080/ingester/ring

# Check store-gateway ring
kubectl exec -it mimir-store-gateway-0 -n mimir -- \
  wget -q -O- http://localhost:8080/store-gateway/ring
```

---

## 12. Operational Complexity Estimates

### 12.1 Team Requirements by Scale

| Scale | Active Series | Samples/sec | Team Size | Skills Required |
|---|---|---|---|---|
| **Small** | <100K | <10K | 0.5-1 FTE (part-time) | Docker, basic Prometheus |
| **Medium** | 100K-1M | 10K-100K | 1-2 FTE | Kubernetes, Helm, S3, Prometheus |
| **Large** | 1M-10M | 100K-1M | 2-4 FTE (Platform/SRE) | K8s, Kafka, S3 tuning, PromQL optimization, capacity planning |
| **Very Large** | 10M+ | 1M+ | 4-8 FTE (dedicated team) | All above + custom compaction tuning, query optimization, multi-tenant governance |

### 12.2 Key Operational Tasks

**Regular tasks** [^77^]:
- Capacity planning: Monitor ingestion rate, series cardinality, disk usage
- Compactor monitoring: Ensure compaction keeps up with ingestion
- Query performance: Identify slow queries, optimize sharding
- Retention management: Configure S3 lifecycle policies
- Upgrade management: Helm chart upgrades, Mimir version updates
- Ring health: Monitor memberlist convergence, token distribution

**Incident response**:
- Ingester failures: WAL recovery, partition reassignment (for ingest storage)
- Query overload: Scale queriers, tune query-frontend caching
- Storage issues: S3 latency, bucket index synchronization
- Ring split-brain: Memberlist rejoin, network connectivity

### 12.3 SRE Burden Comparison

| Aspect | Mimir (Self-Hosted) | AMP (Managed) |
|---|---|---|
| **Setup** | 1-2 weeks (Helm, S3, networking, tuning) | Hours (workspace creation, IAM setup) |
| **Daily Operations** | Monitor ring health, compaction lag, query latency, capacity | Minimal (monitor collector health) |
| **Upgrades** | Manual: Test in staging, rolling update via Helm | Automatic (AWS-managed) |
| **Scaling** | Manual: Adjust replica counts, node sizes | Automatic (ingestion-based) |
| **Troubleshooting** | Deep: Ring state, WAL recovery, query plans | Limited: Collector config, IAM issues |
| **On-call** | Required for cluster health incidents | Minimal (backend handled by AWS) |

---

## 13. References

All citations are derived from the web search results and formatted as [^N^] throughout this document. Key sources include:

- [^8^] grafana.com/docs - Mimir deployment modes (monolithic vs microservices)
- [^10^] grafana.com/docs - Configure Mimir object storage backend (S3, GCS, Azure)
- [^11^] Medium - Grafana Mimir Setup with EKS Helm and S3 IRSA
- [^12^] grafana.com/docs - Grafana Mimir architecture overview
- [^15^] grafana.com/tutorials - Play with Mimir (Docker Compose tutorial)
- [^16^] grafana.com/docs - Get started with Grafana Mimir
- [^18^] grafana.com/docs - Run Mimir in production using Helm chart
- [^57^] oneuptime.com - Mimir ring configuration with memberlist
- [^58^] dev.to - Hosted Prometheus vs Self-Managed cost guide
- [^76^] oneuptime.com - Grafana Mimir architecture components explained
- [^78^] grafana.com/docs - Grafana Mimir components reference
- [^79^] grafana.com/docs - Grafana Enterprise Metrics documentation
- [^80^] grafana.com/docs - Compactor component documentation
- [^81^] grafana.com/docs - Distributor component documentation
- [^83^] grafana.com/docs - Ingester in ingest storage architecture
- [^84^] grafana.com/docs - About ingest storage architecture
- [^85^] grafana.com/oss/mimir - Mimir OSS overview and licensing
- [^86^] grafana.com/blog - Scaling Mimir to 500M active series with GEM
- [^89^] grafana.com/docs - Store-gateway component documentation
- [^126^] oneuptime.com - Mimir Ruler configuration guide
- [^128^] devopsschool.com - AWS AMP limitations and comparison
- [^130^] grafana.com/docs - Ruler component documentation
- [^131^] grafana.com/blog - How Mimir store-gateway overcame OOM errors
- [^132^] grafana.com/docs - Querier component documentation
- [^136^] grafana.com/docs - Query-frontend component documentation

---

> **Document Status:** Research Complete | **Author:** Deep Research Agent | **Date:** 2025  
> **Disclaimer:** Configuration examples are synthesized from documentation and community sources. Always validate against the latest official Grafana Mimir documentation at https://grafana.com/docs/mimir/latest/ before production deployment.
