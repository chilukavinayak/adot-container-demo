## 7. Architecture 3 — Grafana Mimir as Centralized Backend

The third architecture pattern installs Grafana Mimir on Amazon EKS (or alternatively ECS) as a self-hosted, horizontally scalable metrics backend, while the Java application and OpenTelemetry Collector remain on Elastic Beanstalk. This arrangement gives teams full control over ingestion costs at high volume, supports retention periods measured in years via Amazon S3 lifecycle policies, and offers native multi-tenancy for platform teams that serve multiple engineering groups from a single cluster. The trade-off is operational complexity: a Mimir cluster requires Kubernetes or container expertise, regular capacity planning, and proactive monitoring of its own component health [^85^].

This chapter assumes the reader has already instrumented the Java application with the OpenTelemetry Java agent and configured the collector sidecar as described in Chapters 4 and 5. The only changes required for Architecture 3 are the collector's exporter endpoint (pointing to Mimir instead of Amazon Managed Service for Prometheus) and the Grafana datasource configuration. The path to a production Mimir deployment is presented in three stages: deciding whether Mimir is the right choice, deploying it on EKS with Helm, and connecting the EB-based application to it.

---

### 7.1 When to Choose Mimir Over AMP

Amazon Managed Service for Prometheus (AMP) is the correct default for most teams: it eliminates backend operations entirely and scales automatically. However, three conditions make self-hosted Mimir the more rational choice despite the additional operational burden.

#### 7.1.1 Cost Crossover at High Ingestion Volume

AMP pricing is tiered per sample ingested. As of the latest published rates, the first 2 billion samples per month cost $0.90 per 10 million samples, the next 250 billion cost $0.35 per 10 million, and ingestion beyond 252 billion samples costs $0.16 per 10 million [^109^]. Additional charges apply for stored metric data at $0.03 per GB-month and for query samples processed at $0.10 per billion samples [^109^].

At 50,000 samples per second sustained (approximately 130 billion samples per month), AMP ingestion alone costs roughly $3,900 per month [^58^]. At that same volume, a self-hosted Mimir deployment on a 3-node EKS cluster with S3 for long-term storage typically costs between $500 and $800 per month in infrastructure, plus the time of the engineers who operate it [^58^]. The crossover point where Mimir becomes cheaper depends on instance pricing and S3 usage, but experience across multiple production deployments places it between 500,000 and 2 million active series, or roughly 50,000 samples per second of sustained ingestion. Below that volume, AMP's operational simplicity justifies the per-sample premium. Above it, the linear scaling of AMP pricing eventually outweighs the fixed infrastructure cost of an EKS-based Mimir cluster.

#### 7.1.2 Retention Beyond the AMP Default

AMP stores metric data for 150 days by default. Extended retention is available at additional cost, but the pricing model treats storage as a metered resource tied to the managed service [^128^]. Mimir, by contrast, stores TSDB blocks in an S3 bucket that the team controls directly. S3 lifecycle policies can transition blocks to Infrequent Access after 30 days, to Glacier after 90 days, and expire them after any arbitrary period — measured in years if necessary [^10^]. The compactor component enforces retention through the `compactor_blocks_retention_period` setting, which is specified as a duration string such as `8760h` for one year [^1^]. This makes Mimir the better fit for organizations with compliance requirements that mandate multi-year metrics retention.

#### 7.1.3 Multi-Tenancy for Platform Teams

Mimir supports native multi-tenancy: every write request carries an `X-Scope-OrgID` header that identifies the tenant, and each tenant's data is isolated at the storage layer [^12^]. A platform team running a centralized observability service can ingest metrics from ten distinct engineering groups into a single Mimir cluster, with each group seeing only its own data. Queries across tenants are also supported via tenant federation when global dashboards are required. AMP offers workspace-level isolation, but each workspace is a separate managed resource with its own endpoint and cost stream. For organizations that need to isolate dozens of teams, Mimir's header-based tenancy is operationally simpler and more cost-effective than managing a corresponding number of AMP workspaces.

---

### 7.2 Mimir Deployment Options on AWS

Grafana Mimir is distributed as a single binary. The `-target` parameter determines which component or components run in a given process [^8^]. On AWS, three deployment patterns are possible; this section explains which one the guide recommends and why.

#### 7.2.1 Recommended: EKS with the Official Helm Chart

The `mimir-distributed` Helm chart from Grafana deploys Mimir in microservices mode on Kubernetes [^18^]. Each component — distributor, ingester, querier, query-frontend, store-gateway, compactor, ruler, and optional alertmanager — runs as a separate StatefulSet or Deployment, enabling independent scaling and failure domains. For teams that do not yet need microservices complexity, the same chart supports monolithic mode (`-target=all`) with a smaller resource footprint [^8^]. The Helm chart handles service discovery via Kubernetes DNS, persistent volume claims for stateful components, and the memberlist gossip ring configuration that replaces an external Consul or etcd dependency [^57^]. This is the path documented in Section 7.3.

#### 7.2.2 Alternative: ECS with Monolithic Mode

For teams without Kubernetes expertise, Mimir can run as a single ECS service in monolithic mode with an S3 backend. Amazon ECS Service Connect provides service discovery, and an Application Load Balancer handles ingress from the EB VPC. The limitation is that monolithic mode cannot scale individual components independently: if the ingester needs more memory, the entire task definition must be resized, which also scales the querier, compactor, and all other co-located components [^8^]. This pattern is practical for workloads below one million active series and teams that prefer ECS operational semantics. The configuration is a subset of the EKS path: the same S3 buckets, the same IRSA model (via ECS task roles), and the same Mimir configuration file, but with a single ECS task definition instead of a Helm release.

#### 7.2.3 Not Recommended: Mimir Directly on the EB Docker Platform

Running Mimir on Elastic Beanstalk's multi-container Docker platform is not recommended. The EB Docker platform provides Docker Compose orchestration on a single EC2 instance or Auto Scaling Group, but it lacks the service discovery, persistent volume management, and rolling update semantics that Mimir requires in microservices mode. Monolithic mode would function in principle, but the loss of an entire EB instance (for example, during a platform update or Auto Scaling replacement) would also discard the local TSDB head block and any data not yet uploaded to S3, creating gaps in the metrics stream. Mimir belongs on a container platform designed for stateful distributed workloads: EKS or ECS.

---

### 7.3 EKS Deployment with Helm (Recommended Path)

This section walks through the complete deployment of Mimir on a new or existing EKS cluster, using the official Helm chart in monolithic mode for simplicity. Teams that outgrow monolithic mode can transition to microservices by changing Helm values rather than redesigning the architecture.

#### 7.3.1 Cluster Requirements

The minimum viable EKS cluster for a monolithic Mimir deployment serving metrics from Elastic Beanstalk consists of three nodes running `t3.large` instances (2 vCPU, 8 GiB memory each) spread across three availability zones. This provides sufficient headroom for the Mimir process, the nginx gateway, and cluster-level services such CoreDNS and the AWS VPC CNI. The nodes must be deployed in private subnets with outbound internet access via NAT Gateway or VPC endpoints for ECR image pulls and S3 API calls. IAM Roles for Service Accounts (IRSA) must be enabled on the cluster so that Mimir pods can assume an IAM role for S3 access without static credentials [^11^].

To verify IRSA is enabled:

```bash
aws eks describe-cluster --name $CLUSTER_NAME --query 'cluster.identity.oidc.issuer'
```

If this returns an OIDC issuer URL, IRSA is available.

#### 7.3.2 S3 Backend Setup

Create three separate S3 buckets before deploying Mimir. The blocks, ruler, and alertmanager stores must not share a bucket or prefix; Mimir will fail to start if they overlap [^10^].

```bash
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Blocks storage — the largest bucket, holds TSDB blocks
aws s3 mb s3://mimir-blocks-${ACCOUNT_ID}-${REGION}

# Ruler storage — recording and alerting rule definitions
aws s3 mb s3://mimir-ruler-${ACCOUNT_ID}-${REGION}

# Alertmanager storage — alertmanager state and silences
aws s3 mb s3://mimir-alertmanager-${ACCOUNT_ID}-${REGION}
```

Apply lifecycle policies to the blocks bucket to manage long-term cost. The following example transitions blocks to S3 Standard-Infrequent Access after 30 days and to S3 Glacier Flexible Retrieval after 180 days:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket mimir-blocks-${ACCOUNT_ID}-${REGION} \
  --lifecycle-configuration file://lifecycle.json
```

Where `lifecycle.json` contains:

```json
{
  "Rules": [
    {
      "ID": "mimir-blocks-transition",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 180, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 2555 }
    }
  ]
}
```

The 2,555-day expiration (seven years) can be adjusted to match organizational retention requirements. Ruler and alertmanager buckets typically remain small and do not require aggressive lifecycle policies.

#### 7.3.3 IRSA Role and IAM Policy

Create an IAM policy that grants Mimir the S3 actions it requires:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::mimir-blocks-*",
        "arn:aws:s3:::mimir-blocks-*/*",
        "arn:aws:s3:::mimir-ruler-*",
        "arn:aws:s3:::mimir-ruler-*/*",
        "arn:aws:s3:::mimir-alertmanager-*",
        "arn:aws:s3:::mimir-alertmanager-*/*"
      ],
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ]
    }
  ]
}
```

Create the IAM role with a trust policy that allows the Mimir service account in the EKS cluster to assume it via IRSA. Annotate the Kubernetes service account with the role ARN. The Helm values in Section 7.3.4 include this annotation.

#### 7.3.4 Helm Values Override

The following `values-mimir.yaml` configures monolithic mode with S3 backends, IRSA authentication, memberlist-based ring discovery, and resource limits appropriate for a `t3.large`-based cluster. This file is the complete override; no other configuration is required to produce a working deployment.

```yaml
# values-mimir.yaml — Monolithic Mimir on EKS with S3 (IRSA)
# Helm chart: grafana/mimir-distributed

mimir:
  structuredConfig:
    # Target 'all' runs distributor, ingester, querier, query-frontend,
    # store-gateway, compactor, ruler, and alertmanager in one process.
    target: all

    # Disable multi-tenancy for a single-team setup.
    # Set to true and add X-Scope-OrgID headers when serving multiple tenants.
    multitenancy_enabled: false

    # Common S3 storage configuration — credentials provided by IRSA.
    common:
      storage:
        backend: s3
        s3:
          endpoint: s3.us-east-1.amazonaws.com
          region: us-east-1
          # IRSA injects temporary credentials; no static keys required.

    blocks_storage:
      backend: s3
      s3:
        bucket_name: mimir-blocks-<ACCOUNT_ID>-us-east-1
      tsdb:
        dir: /data/tsdb
        block_ranges_period: [2h]
        retention_period: 6h
      bucket_store:
        sync_dir: /data/tsdb-sync

    ruler_storage:
      backend: s3
      s3:
        bucket_name: mimir-ruler-<ACCOUNT_ID>-us-east-1

    alertmanager_storage:
      backend: s3
      s3:
        bucket_name: mimir-alertmanager-<ACCOUNT_ID>-us-east-1

    # Compactor workspace and retention enforcement.
    compactor:
      data_dir: /data
      # Retain blocks for 1 year (8760 hours). Adjust as needed.
      sharding_ring:
        kvstore:
          store: memberlist

    limits:
      compactor_blocks_retention_period: 8760h
      ingestion_rate: 100000
      max_global_series_per_user: 0
      max_global_series_per_metric: 0
      max_label_names_per_series: 40

    # Memberlist gossip ring — uses Kubernetes headless service DNS.
    memberlist:
      abort_if_cluster_join_fails: false
      compression_enabled: true
      bind_port: 7946
      join_members:
        - dns+mimir-gossip-ring.mimir.svc.cluster.local:7946

    # Query-frontend tuning for Grafana dashboard workloads.
    frontend:
      align_queries_with_step: true
      log_queries_longer_than: 10s
      cache_results: true

    # Server limits to handle bursty writes from multiple EB instances.
    server:
      log_level: info
      http_listen_port: 8080
      grpc_server_max_concurrent_streams: 1000
      grpc_server_max_recv_msg_size: 104857600
      grpc_server_max_send_msg_size: 104857600

    # Ingester ring settings for single-zone monolithic mode.
    ingester:
      ring:
        final_sleep: 0s
        num_tokens: 512
        replication_factor: 1
      instance_limits:
        max_ingestion_rate: 0

    # Distributor forwarding to local ingester.
    distributor:
      ring:
        instance_addr: 127.0.0.1
        kvstore:
          store: memberlist

    # Store-gateway and ruler ring participation.
    store_gateway:
      sharding_ring:
        kvstore:
          store: memberlist
        replication_factor: 1

    ruler:
      ring:
        kvstore:
          store: memberlist
        replication_factor: 1
      alertmanager_url: http://localhost:8080/alertmanager

# Disable the bundled MinIO chart — using S3 instead.
minio:
  enabled: false

# Service account annotated for IRSA.
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/mimir-s3-access-role

# Deploy a single monolithic replica. Increase to 2-3 for HA behind
# the nginx gateway once the initial deployment is stable.
ingester:
  replicas: 1
  persistentVolume:
    enabled: true
    size: 50Gi

# The nginx gateway provides a single endpoint for reads and writes.
nginx:
  enabled: true
  replicas: 1

# Gateway component (alternative to nginx; only one is needed).
gateway:
  enabled: false

# Resource requests and limits sized for t3.large nodes.
ingester:
  resources:
    requests:
      cpu: 1000m
      memory: 2Gi
    limits:
      cpu: 1500m
      memory: 3Gi

# Disable components that are bundled into the monolithic target.
distributor:
  enabled: false
querier:
  enabled: false
query_frontend:
  enabled: false
store_gateway:
  enabled: false
compactor:
  enabled: false
ruler:
  enabled: false
alertmanager:
  enabled: false
```

Deploy with Helm:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm upgrade --install mimir grafana/mimir-distributed \
  --namespace mimir --create-namespace \
  --values values-mimir.yaml \
  --wait
```

Wait for the ingester pod to become ready. The first startup may take one to two minutes as Mimir initializes the local TSDB and verifies S3 connectivity.

#### 7.3.5 Internal ALB for Cross-VPC Access

Elastic Beanstalk instances in a separate VPC (or the same VPC in a different subnet range) reach Mimir through an internal Application Load Balancer. The ALB must be configured as internal-only, with a security group that allows ingress only from the EB VPC CIDR block on port 80 or 443. Do not expose the Mimir endpoint to the public internet.

```bash
aws elbv2 create-load-balancer \
  --name mimir-internal-alb \
  --type application \
  --scheme internal \
  --subnets subnet-private-1a subnet-private-1b \
  --security-groups sg-mimir-internal-only
```

The ALB target group points to the nginx service NodePort or, if using the AWS Load Balancer Controller, to the nginx pods directly via TargetGroupBinding. The exact target group configuration depends on whether the cluster uses the AWS Load Balancer Controller or the in-tree Kubernetes service controller; either pattern is valid.

---

### 7.4 Collector Configuration for Mimir

The OpenTelemetry Collector configuration for Mimir differs from the AMP configuration in two respects only: the exporter endpoint URL changes from the AMP workspace remote-write URL to the Mimir push gateway, and the `sigv4auth` extension is removed because Mimir does not use AWS Signature Version 4 authentication. If Mimir has no authentication enabled (the default in monolithic mode with `multitenancy_enabled: false`), the collector sends standard HTTP POST requests to the remote write endpoint.

#### 7.4.1 Endpoint Configuration

Within the EKS cluster, the Mimir nginx gateway is reachable at `http://mimir-nginx.mimir.svc.cluster.local/api/v1/push`. From Elastic Beanstalk instances outside the cluster, use the internal ALB DNS name: `http://mimir-internal-alb.<REGION>.elb.amazonaws.com/api/v1/push` [^56^].

The following collector configuration replaces the AMP-specific exporter section while retaining all processors and receivers unchanged. The `sigv4auth` extension has been removed entirely.

```yaml
# otel-collector-config-mimir.yaml
# OpenTelemetry Collector sidecar for EB — writing to Mimir (no SigV4)

extensions:
  health_check:
    endpoint: 0.0.0.0:13133

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 192
    spike_limit_mib: 64

  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500

  resource:
    attributes:
      - key: deployment.environment
        value: "${DEPLOYMENT_ENV:production}"
        action: upsert
      - key: service.namespace
        value: "${SERVICE_NAMESPACE}"
        action: upsert
      - key: host.name
        value: "${HOSTNAME}"
        action: insert

  filter/drop_noisy:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*\\.user_id"
          - ".*\\.request_id"
          - ".*\\.trace_id"

exporters:
  prometheusremotewrite/mimir:
    # Use the internal ALB DNS when writing from EB instances.
    # Use http://mimir-nginx.mimir.svc.cluster.local/api/v1/push
    # when the collector runs inside the same EKS cluster.
    endpoint: "http://${MIMIR_HOST}/api/v1/push"

    # No auth block — Mimir in monolithic mode accepts unsigned writes.
    # If Mimir has basic auth enabled, add:
    #   headers:
    #     Authorization: "Basic ${MIMIR_AUTH_TOKEN}"

    external_labels:
      cluster: "${CLUSTER_NAME}"
      environment: "${DEPLOYMENT_ENV:production}"
      task_arn: "${ECS_TASK_ARN:unknown}"

    resource_to_telemetry_conversion:
      enabled: true

    timeout: 30s
    max_concurrent_requests: 5
    compression: snappy

    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

  debug:
    verbosity: basic

service:
  extensions: [health_check]

  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop_noisy, resource, batch]
      exporters: [prometheusremotewrite/mimir]
```

Set the environment variable `MIMIR_HOST` to the internal ALB DNS name in the EB environment configuration. No other changes are required to the collector Docker image, the Java agent configuration, or the `docker-compose.yml` that defines the EB multi-container deployment.

#### 7.4.2 Authentication When Mimir Has Auth Enabled

If `multitenancy_enabled` is set to `true`, every write request must include the `X-Scope-OrgID` header [^12^]. The collector supports this through the `headers` field in the exporter configuration or through the `headers_setter` extension when tenant IDs vary per service. For a single-tenant deployment, add the header directly to the exporter:

```yaml
exporters:
  prometheusremotewrite/mimir:
    endpoint: "http://${MIMIR_HOST}/api/v1/push"
    headers:
      X-Scope-OrgID: "platform-team"
    # ... remainder unchanged
```

For multi-tenant routing where different services must write to different tenants, use the `headers_setter` extension with a `resource` attribute that carries the tenant ID, or deploy separate collector pipelines per tenant with hardcoded headers.

#### 7.4.3 Multi-Tenancy via headers_setter

The `headers_setter` extension (available in the contrib distribution) reads a resource attribute and injects it as a header:

```yaml
extensions:
  headers_setter:
    headers:
      - key: X-Scope-OrgID
        from_attribute: mimir.tenant

processors:
  resource/tenant:
    attributes:
      - key: mimir.tenant
        from_attribute: service.namespace
        action: upsert

exporters:
  prometheusremotewrite/mimir:
    endpoint: "http://${MIMIR_HOST}/api/v1/push"
    auth:
      authenticator: headers_setter
```

This approach maps each service's `service.namespace` resource attribute to a Mimir tenant automatically, eliminating the need for per-service exporter duplication.

---

### 7.5 Grafana Configuration for Mimir

Grafana connects to Mimir using the Prometheus datasource type. Mimir exposes a fully compatible Prometheus query API at the `/prometheus` path on the query-frontend (or nginx gateway in monolithic mode) [^3^]. No native "Mimir" datasource type is required or exists.

#### 7.5.1 Datasource Provisioning

The following provisioning file adds Mimir as the default datasource in Grafana. For self-hosted Grafana running on EKS, mount this file at `/etc/grafana/provisioning/datasources/mimir.yaml`. For Amazon Managed Grafana (AMG), add the datasource through the AWS Console or API.

```yaml
# grafana-datasources.yaml — provision Mimir as Prometheus datasource

apiVersion: 1

datasources:
  - name: Mimir
    type: prometheus
    access: proxy
    # For Grafana running in the same EKS cluster:
    url: http://mimir-nginx.mimir.svc.cluster.local:80/prometheus
    # For Grafana outside the cluster (e.g., AMG via VPC peering):
    # url: http://mimir-internal-alb.us-east-1.elb.amazonaws.com/prometheus

    jsonData:
      # Prometheus API version compatibility. 2.40.x covers Mimir's
      # supported PromQL feature set including subqueries and exemplars.
      prometheusVersion: "2.40.0"

      # Interval at which the datasource was scraped. Should match the
      # collector batch timeout or scrape interval, whichever is larger.
      timeInterval: "30s"

      # HTTP method for queries. POST is required for large label matchers.
      httpMethod: POST

      # Alerting rule and recording rule management via Grafana UI.
      manageAlerts: true

      # Enable if Mimir has multi-tenancy; sends X-Scope-OrgID header.
      httpHeaderName1: "X-Scope-OrgID"

    secureJsonData:
      # Tenant ID when multi-tenancy is enabled. Omit for single-tenant.
      httpHeaderValue1: "platform-team"

    isDefault: true
    editable: false
```

Save the file and restart Grafana, or allow the provisioning sidecar to pick it up automatically if using the Grafana Helm chart. Verify connectivity with the "Save & Test" button in the datasource configuration page; a green checkmark confirms that Grafana can reach the Mimir query API.

#### 7.5.2 Query Optimization

Mimir's query-frontend provides several optimizations that reduce query latency and load for dashboard workloads. The Helm values in Section 7.3.4 already enabled `align_queries_with_step: true`, which rounds query time ranges to the step boundary. This improves cache hit ratios when multiple users view the same dashboard with slightly different time picker offsets [^136^].

For repeated dashboard queries, the query-frontend caches results in a results cache. By default the Helm chart deploys Memcached for this purpose in microservices mode. In monolithic mode, caching is disabled in the values above; for high-read workloads, enable the bundled Memcached or connect to an external ElastiCache cluster by adding these fields to the `frontend` block:

```yaml
frontend:
  align_queries_with_step: true
  cache_results: true
  results_cache:
    backend: memcached
    memcached:
      addresses: dns+memcached.mimir.svc.cluster.local:11211
      max_item_size: 1048576
      expiration: 1h
```

Query splitting is always enabled in the query-frontend: long-range queries are automatically split into 24-hour sub-queries that execute in parallel. This behavior requires no Grafana-side configuration [^136^].

#### 7.5.3 Alerting and Recording Rules

Mimir's ruler component evaluates PromQL recording rules and alerting rules at configurable intervals. Rules are stored as YAML files in the ruler S3 bucket and loaded automatically. Upload rules using the `mimirtool` CLI:

```bash
mimirtool rules load \
  --address=http://mimir-internal-alb.us-east-1.elb.amazonaws.com \
  --id=platform-team \
  recording-rules.yaml
```

Firing alerts are sent to the internal Alertmanager (also running in the monolithic target) or to an external alert receiver such as Amazon SNS. To route alerts to SNS, configure the Alertmanager with an SNS receiver:

```yaml
alertmanager:
  external_url: http://mimir-internal-alb.us-east-1.elb.amazonaws.com/alertmanager
  receivers:
    - name: sns-platform-alerts
      sns_configs:
        - topic_arn: arn:aws:sns:us-east-1:<ACCOUNT_ID>:platform-alerts
          sigv4:
            region: us-east-1
  route:
    receiver: sns-platform-alerts
    group_by: ['alertname', 'severity']
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
```

Store this file in the alertmanager S3 bucket as `alertmanager/platform-team` for multi-tenant mode, or at the root of the bucket for single-tenant deployments [^130^].

---

### 7.6 Operational Considerations

Running Mimir shifts operational responsibility from AWS to the team. This section covers the three areas that require ongoing attention: monitoring the cluster itself, knowing when to scale, and ensuring data durability.

#### 7.6.1 Monitoring Mimir with Official Mixins

Grafana publishes a set of Jsonnet-based monitoring mixins that provide dashboards and alert rules for every Mimir component [^18^]. When deployed via the Helm chart with `metaMonitoring.serviceMonitor.enabled: true`, Prometheus-compatible scrape targets are created for all Mimir pods. The mixin dashboards cover:

- **Reads**: Query latency (p50, p99), query queue depth, cache hit ratio, and store-gateway index header load time.
- **Writes**: Ingestion rate per tenant, distributor forwarding latency, and ingester memory utilization.
- **Object Storage**: S3 operation rate, error rate, and compaction progress.
- **Ring Health**: Memberlist cluster size, ingester ring token distribution, and unhealthy instance count [^57^].

Import the mixin dashboards into Grafana by building the Jsonnet output or by importing the pre-built JSON files from the `mimir-mixin` GitHub repository. The dashboards are the primary operational interface for cluster health.

#### 7.6.2 Component Sizing and Scaling Indicators

The following table summarizes resource allocation and scaling signals for each Mimir component in a monolithic deployment serving 500,000 to 2 million active series from Elastic Beanstalk:

| Component | CPU Request | Memory Request | Disk | Scale-Up Signal | Scale Method |
|---|---|---|---|---|---|
| Monolithic (all-in-one) | 1000m | 2 GiB | 50 GiB EBS | Ingestion latency p99 > 2s | Vertical: larger instance; Horizontal: second replica behind nginx |
| Nginx gateway | 100m | 128 MiB | None | Request rate > 10K/sec | Horizontal: increase replicas |
| Compactor (embedded) | 500m | 1 GiB | 100 GiB EBS | Compaction lag > 6 hours | Vertical: more CPU; increase `compaction_concurrency` |
| Store-gateway (embedded) | 500m | 1 GiB | 20 GiB EBS | Query latency p99 > 5s on historical data | Vertical: more memory for index headers |
| Ingester (embedded) | 1000m | 2 GiB | 50 GiB EBS | Memory utilization > 80% | Vertical: more memory; Horizontal: transition to microservices |

The monolithic mode bundles all components into a single process, so the resource requests in the table represent shares of the total container limits defined in the Helm values. Ingesters are the first component to hit resource constraints because they hold the active time series in memory. When ingester memory exceeds 80% sustained for more than five minutes, increase the memory limit or add a second monolithic replica behind the nginx gateway. Query-frontend queue depth is the primary signal for read pressure: if the queue depth histogram shows sustained values above 10, increase the number of querier replicas by transitioning to microservices mode.

#### 7.6.3 Backup and Disaster Recovery

Mimir's TSDB blocks are immutable once uploaded to S3. This property makes backup straightforward: enable S3 cross-region replication on the blocks bucket to maintain a secondary copy in a different AWS region. Because blocks are never modified after upload, cross-region replication handles disaster recovery without the complexity of point-in-time snapshots [^10^].

The compactor includes an automated repair mechanism: if it detects inconsistent or overlapping blocks during compaction, it marks them for re-processing and re-uploads corrected versions. The `--compactor.compaction-retries` flag controls how many times the compactor attempts to process a failed block before raising an alert. The default of three is sufficient for most deployments [^80^].

For the ruler and alertmanager buckets, which contain configuration rather than bulk data, standard S3 versioning is sufficient. Enable versioning on both buckets and configure a lifecycle rule to expire non-current versions after 30 days. This protects against accidental rule deletion without the cost of cross-region replication for small configuration objects.

---

### 7.7 Architecture Diagram

The following diagram illustrates the complete data flow for Architecture 3. Elastic Beanstalk instances run the Java application and OTEL Collector sidecar as before, but metrics are written to Mimir running on EKS rather than to AMP. Mimir persists long-term blocks in S3. Grafana (self-hosted on EKS or Amazon Managed Grafana) queries Mimir through the internal ALB.

```mermaid
flowchart TB
    subgraph EB_VPC["Elastic Beanstalk VPC (Private Subnets)"]
        direction TB
        subgraph EB_Instance_1["EB Instance 1"]
            App1["Java App + OTEL Agent"]
            Coll1["OTEL Collector Sidecar"]
            App1 -->|"OTLP (localhost)"| Coll1
        end
        subgraph EB_Instance_2["EB Instance 2"]
            App2["Java App + OTEL Agent"]
            Coll2["OTEL Collector Sidecar"]
            App2 -->|"OTLP (localhost)"| Coll2
        end
        subgraph EB_Instance_N["EB Instance N"]
            AppN["Java App + OTEL Agent"]
            CollN["OTEL Collector Sidecar"]
            AppN -->|"OTLP (localhost)"| CollN
        end
    end

    subgraph EKS_VPC["EKS VPC (Private Subnets)"]
        direction TB
        ALB["Internal ALB<br/>(Security Group: EB VPC CIDR only)"]
        subgraph Mimir_NS["Namespace: mimir"]
            direction TB
            Nginx["nginx Gateway<br/>(read/write endpoint)"]
            subgraph Mimir_Pod["Mimir Monolithic Pod"]
                Dist["Distributor"]
                Ing["Ingester"]
                Querier["Querier"]
                QF["Query-Frontend"]
                SG["Store-Gateway"]
                Comp["Compactor"]
                Ruler["Ruler"]
                AM["Alertmanager"]
            end
        end
    end

    subgraph AWS_Services["AWS Services"]
        S3_Blocks[("S3: mimir-blocks<br/>(TSDB blocks + lifecycle)")]
        S3_Ruler[("S3: mimir-ruler<br/>(recording/alerting rules)")]
        S3_AM[("S3: mimir-alertmanager<br/>(silences, config)")]
        SNS["Amazon SNS<br/>(alert notifications)"]
    end

    subgraph Grafana_Layer["Grafana Layer"]
        Graf["Grafana<br/>(self-hosted or AMG)"]
    end

    Coll1 -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB
    Coll2 -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB
    CollN -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB

    ALB -->|"HTTP"| Nginx
    Nginx -->|"write"| Dist
    Nginx -->|"read"| QF
    Dist --> Ing
    Ing -->|"upload completed blocks"| S3_Blocks
    QF --> Querier
    Querier -->|"recent data"| Ing
    Querier -->|"historical data"| SG
    SG -->|"download index headers"| S3_Blocks
    Comp -->|"compact / deduplicate"| S3_Blocks
    Ruler -->|"evaluate rules"| Querier
    Ruler -->|" firing alerts"| AM
    AM -->|"route"| SNS

    Graf -->|"PromQL query<br/>/prometheus"| ALB

    S3_Ruler -.->|"load rules"| Ruler
    S3_AM -.->|"load config"| AM

    style Mimir_Pod fill:#f5f5f5,stroke:#666
    style S3_Blocks fill:#e8f4f8,stroke:#4A5568
    style S3_Ruler fill:#e8f4f8,stroke:#4A5568
    style S3_AM fill:#e8f4f8,stroke:#4A5568
```

The diagram shows the write path (EB → ALB → nginx → distributor → ingester → S3 blocks) and the read path (Grafana → ALB → nginx → query-frontend → querier → ingester for recent data, store-gateway + S3 for historical data). The compactor runs continuously in the background, merging and deduplicating blocks in S3. The ruler evaluates recording and alerting rules stored in S3, sending firing alerts to the internal alertmanager which routes them to Amazon SNS. All traffic between EB and Mimir stays within the AWS private network; the ALB is internal-only and its security group restricts ingress to the EB VPC CIDR.

---

### 7.8 Summary of Differences from Architecture 2

The table below captures the practical differences a team will encounter when migrating from Architecture 2 (AMP + AMG) to Architecture 3 (Mimir on EKS + Grafana).

| Aspect | Architecture 2 (AMP + AMG) | Architecture 3 (Mimir + Grafana) |
|---|---|---|
| Backend deployment | AWS-managed, no infrastructure | Self-hosted on EKS, full control |
| Ingestion cost model | Per-sample, tiered pricing [^109^] | Fixed infrastructure + S3 storage |
| Cost at 50K samples/sec | ~$3,900/month [^58^] | ~$500–800/month infrastructure [^58^] |
| Metric retention | 150 days default [^128^] | Configurable via S3 lifecycle, years |
| Multi-tenancy | Workspace-level isolation | Header-based (`X-Scope-OrgID`) |
| Authentication | SigV4 (IAM) required | None by default; basic auth or bearer token optional |
| Collector config change | `sigv4auth` extension required | `sigv4auth` removed; endpoint URL changed |
| Grafana datasource | AMP workspace endpoint | Mimir nginx/query-frontend endpoint |
| Query optimization | Managed by AWS | Query-frontend splitting + caching, configurable |
| Alerting | Managed alerting [^128^] | Built-in ruler + alertmanager, SNS routing |
| Operational effort | Low | Medium to high; requires K8s/ECS expertise |

The decision between the two architectures is fundamentally a trade-off between operational simplicity and long-term cost control. Teams that expect sustained ingestion above the 50,000 samples-per-second threshold, that require multi-year retention for compliance, or that need to isolate many internal tenants from a single backend will find that Mimir's self-hosted model pays back the additional operational investment within the first few billing cycles.
