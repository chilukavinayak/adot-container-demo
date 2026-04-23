## 6. Architecture 2 - Amazon Managed Prometheus and Managed Grafana

Chapter 5 described a fully self-hosted Prometheus-and-Grafana stack running on Elastic Beanstalk instances. That architecture avoids per-sample ingestion charges but places every operational burden on your team: scaling storage, replacing failed instances, upgrading binaries, and managing Grafana access through VPN tunnels. This chapter presents the managed alternative: Amazon Managed Service for Prometheus (AMP) and Amazon Managed Grafana (AMG). This architecture shifts operational responsibility for the metrics backend to AWS in exchange for usage-based pricing, yielding zero infrastructure to manage for storage, scaling, or high availability. All communication with AWS services flows through VPC PrivateLink endpoints, and IAM handles all authentication—no passwords, no API keys stored in containers.

### 6.1 Architecture Overview

#### 6.1.1 Managed Services Architecture Pattern

The fully managed architecture replaces the self-hosted Prometheus server and Grafana instance from Architecture 1 with their AWS-managed equivalents. The Java application and OpenTelemetry collector sidecar remain on Elastic Beanstalk—the instrumentation strategy from Chapter 3 and the collector configuration principles from Chapter 4 carry forward unchanged. What changes is the destination for metrics: instead of writing to a Prometheus container on the same instance, the collector exports via Prometheus Remote Write to an AMP workspace endpoint, and visualization moves to an AMG workspace that queries AMP as a native data source.

```mermaid
flowchart LR
    subgraph EB["Elastic Beanstalk (Private Subnet)"]
        direction TB
        APP["Java Application<br/>OTLP localhost:4318"]
        COLL["OTEL Collector Sidecar<br/>SigV4 Signed Requests"]
        APP -->|"OTLP/HTTP"| COLL
    end

    subgraph VPC["AWS PrivateLink (VPC)"]
        direction TB
        EP1["VPC Endpoint<br/>aps-workspaces"]
        EP2["VPC Endpoint<br/>grafana-workspace"]
    end

    subgraph AWS["AWS Managed Services"]
        direction TB
        AMP["Amazon Managed<br/>Prometheus"]
        AMG["Amazon Managed<br/>Grafana"]
    end

    COLL -->|"HTTPS 443"| EP1
    EP1 -->|"Remote Write"| AMP
    AMG -->|"PromQL Query<br/>SigV4 Auth"| EP1
    EP1 -->|"Query Response"| AMG
    USER["User (SSO/SAML)"] -->|"HTTPS 443"| EP2
    EP2 -->|"Dashboard UI"| AMG

    style EB fill:#f5f5f5,stroke:#4A5568
    style VPC fill:#e8e8e8,stroke:#6B7B8D
    style AWS fill:#e8e8e8,stroke:#6B7B8D
```

All traffic between Elastic Beanstalk and the managed services traverses interface VPC endpoints, never leaving the AWS network. The collector's outbound requests to the `aps-workspaces` endpoint and the user's browser sessions to the `grafana-workspace` endpoint both resolve to internal IP addresses within your VPC through PrivateLink DNS resolution. No NAT Gateway, internet gateway, or public IP is required for the metrics pipeline [^91^][^145^].

#### 6.1.2 Data Flow

The telemetry path follows four stages. First, the Java application emits OTLP metrics to `localhost:4318`, exactly as described in Chapter 4. The application container and collector sidecar share a network namespace through Docker Compose on the Elastic Beanstalk platform, so this hop remains within the instance boundary. Second, the collector's `prometheusremotewrite` exporter transforms OTLP to Prometheus Remote Write protocol and constructs an HTTPS POST request. The `sigv4auth` extension signs the request using AWS Signature Version 4, drawing temporary credentials from the EC2 instance metadata service (IMDSv2). Third, the signed request travels through the `aps-workspaces` VPC endpoint to the AMP workspace, where the service authenticates and indexes the time series. Fourth, when a user opens a dashboard in AMG, the workspace issues PromQL queries against the same AMP workspace endpoint via SigV4 authentication through the AMG workspace IAM role [^19^][^102^].

#### 6.1.3 Security Model

Every authentication decision in this architecture flows through IAM. The Elastic Beanstalk EC2 instance profile assumes an IAM role scoped to `aps:RemoteWrite` on the specific workspace ARN. The collector holds no access key or password; the `sigv4auth` extension queries the instance metadata service for temporary credentials that rotate automatically. For Grafana access, AMG supports AWS IAM Identity Center and SAML 2.0 identity providers—no local user database exists in the workspace, and no credentials are stored within it. The workspace is configured for VPC-endpoint-only network access [^25^][^71^][^146^].

The IAM policy chain requires three distinct trust relationships: the EC2 instance profile for metric ingestion, the AMG workspace role for metric querying, and the AMP workspace resource policy that grants the Grafana service principal read access. This separation ensures that a compromise of the ingestion path cannot traverse to query capabilities, and a Grafana user session cannot issue remote write requests.

### 6.2 AMP Workspace Setup

#### 6.2.1 Workspace Creation

An AMP workspace is the logical container for storing and querying Prometheus metrics. Each workspace receives a unique identifier (for example, `ws-a1b2c3d4-e5f6g7h8`), a remote write endpoint for ingestion, and a query endpoint for PromQL. Workspaces are regional; create them in the same AWS region as your Elastic Beanstalk environment [^72^][^128^]:

```bash
# Create workspace with a human-readable alias
aws amp create-workspace \
    --alias "eb-observability" \
    --region us-east-1

# Response contains workspaceId:
# {
#   "arn": "arn:aws:aps:us-east-1:123456789012:workspace/ws-a1b2c3d4-e5f6g7h8",
#   "status": {
#     "statusCode": "ACTIVE"
#   },
#   "workspaceId": "ws-a1b2c3d4-e5f6g7h8"
# }

# Store workspace ID for later use
export AMP_WORKSPACE_ID="ws-a1b2c3d4-e5f6g7h8"
export AWS_REGION="us-east-1"

# Verify workspace status
aws amp describe-workspace \
    --workspace-id "$AMP_WORKSPACE_ID" \
    --region "$AWS_REGION"

# List all workspaces in the region
aws amp list-workspaces --region "$AWS_REGION"
```

The `alias` parameter accepts up to 100 alphanumeric characters and hyphens; it is optional but recommended for operational clarity when managing multiple workspaces. The `kms_key_arn` parameter, if omitted, defaults to AWS-owned encryption keys for data at rest. You may specify a customer-managed KMS key at creation time for compliance requirements, but this value is immutable after workspace creation—you cannot change the encryption key on an existing workspace [^128^][^133^].

After creation, two endpoints become available [^72^]:

| Purpose | Endpoint Format | Example |
|---------|-----------------|---------|
| Remote Write (ingestion) | `https://aps-workspaces.{region}.amazonaws.com/workspaces/{id}/api/v1/remote_write` | `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-a1b2c3d4-e5f6g7h8/api/v1/remote_write` |
| Query (PromQL) | `https://aps-workspaces.{region}.amazonaws.com/workspaces/{id}/` | `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-a1b2c3d4-e5f6g7h8/` |

Grafana and other query clients append `/api/v1/query` automatically [^72^].

#### 6.2.2 VPC Endpoint Configuration

Private connectivity to AMP requires an interface VPC endpoint for the `aps-workspaces` service. The endpoint creates Elastic Network Interfaces (ENIs) in the subnets you specify, presenting the AMP service endpoints as resolvable internal DNS names within your VPC.

```bash
# Identify your VPC and subnet IDs (same VPC as Elastic Beanstalk)
export VPC_ID="vpc-0a1b2c3d4e5f6g7h8"
export PRIVATE_SUBNET_A="subnet-0a1b2c3d"
export PRIVATE_SUBNET_B="subnet-0d4e5f6g"
export EB_SECURITY_GROUP="sg-0a1b2c3d4e5f6g7h8"

# Create the VPC endpoint for AMP
aws ec2 create-vpc-endpoint \
    --vpc-id "$VPC_ID" \
    --vpc-endpoint-type Interface \
    --service-name "com.amazonaws.${AWS_REGION}.aps-workspaces" \
    --subnet-ids "$PRIVATE_SUBNET_A" "$PRIVATE_SUBNET_B" \
    --security-group-ids "$EB_SECURITY_GROUP" \
    --private-dns-enabled \
    --region "$AWS_REGION"
```

The security group must allow inbound HTTPS (port 443) from the Elastic Beanstalk instance security groups. The `private-dns-enabled` flag is critical: without it, the DNS name `aps-workspaces.us-east-1.amazonaws.com` resolves to public IP addresses, and traffic bypasses the endpoint. With private DNS enabled, the Route 53 resolver within your VPC returns the private IPs of the endpoint ENIs [^91^].

#### 6.2.3 Endpoint Verification

After the VPC endpoint reaches `available` state, verify DNS resolution returns internal IPs:

```bash
# From an EC2 instance in the same VPC
nslookup aps-workspaces.us-east-1.amazonaws.com
# Expected: addresses in your VPC CIDR range (e.g., 10.0.x.x), NOT public IPs
```

If `nslookup` returns public IPs, check three causes: the endpoint is not yet `available`, private DNS is not enabled, or the instance is not using the VPC DNS resolver [^91^].

#### 6.2.4 Optional: Alert Manager and Recording Rules

AMP supports workspace-level alert manager definitions for routing fired alerts to SNS or PagerDuty, and recording rules for precomputing frequently queried aggregations. These capabilities are not required for the primary pipeline but become relevant as observability requirements mature [^239^][^240^].

### 6.3 Collector Configuration for AMP

Chapter 4 established the full collector YAML for a generic Prometheus Remote Write backend. When the backend is AMP, only the exporter section changes—the receiver, processor, and service pipeline configurations remain identical. The modifications are: (1) the endpoint URL now points to your specific AMP workspace, (2) the `sigv4auth` extension specifies the `aps` service name, and (3) the `external_labels` block adds organizational metadata for metric organization within the workspace.

#### 6.3.1 Exporter Endpoint

The `prometheusremotewrite` exporter targets the workspace-specific remote write URL constructed from the workspace ID captured during creation:

```yaml
# otel-collector-config-amp.yaml
# Exporter section modified for Amazon Managed Prometheus
# Receivers, processors, and service pipeline identical to Chapter 4 base config

extensions:
  sigv4auth:
    region: "us-east-1"          # Must match AMP workspace region
    service: "aps"               # Amazon Managed Prometheus service identifier

  health_check:
    endpoint: 0.0.0.0:13133

exporters:
  prometheusremotewrite/amp:
    # Workspace-specific endpoint (replace with your workspace ID)
    endpoint: "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-a1b2c3d4-e5f6g7h8/api/v1/remote_write"

    auth:
      authenticator: sigv4auth   # References the extension defined above

    # Organizational labels applied to every metric sample
    external_labels:
      cluster: "eb-production"
      environment: "production"
      service: "payment-api"

    # Convert OTel resource attributes to Prometheus labels
    resource_to_telemetry_conversion:
      enabled: true

    # Performance tuning for remote write
    timeout: 30s
    max_concurrent_requests: 5
    compression: snappy           # Default; alternative: gzip

    # Retry configuration for transient failures
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s      # 5 minutes of retry before dropping

    # Persistent queue for resilience during backend outages
    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

processors:
  # Filter processor: drop high-cardinality metrics before remote write
  filter/cardinality_control:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*_user_id.*"       # Drop per-user metrics
          - ".*_request_id.*"    # Drop per-request metrics
          - ".*_trace_id.*"      # Drop per-trace metrics
          - ".*_session_id.*"    # Drop per-session metrics
          - "go_.*"              # Drop Go runtime metrics from collector itself

  # Memory limiter and resource processors from Chapter 4 base config
  memory_limiter:
    check_interval: 1s
    limit_mib: 96
    spike_limit_mib: 32

  resource:
    attributes:
      - key: deployment.environment
        value: "production"
        action: upsert
      - key: host.name
        value: "${HOSTNAME}"
        action: insert

  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

service:
  extensions: [health_check, sigv4auth]
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, filter/cardinality_control, resource, batch]
      exporters: [prometheusremotewrite/amp]
```

The `service: "aps"` parameter in the `sigv4auth` extension is the service identifier that AMP expects in the SigV4 signature. This value is distinct from the endpoint hostname; it tells the signing algorithm which service namespace to use when computing the signature. Omitting it or using an incorrect service name results in `403 Forbidden` responses from the AMP endpoint with a `SignatureDoesNotMatch` error code [^19^][^126^].

#### 6.3.2 SigV4 Authentication and Credential Chain

The `sigv4auth` extension uses the AWS default credential provider chain: environment variables, shared credentials file, and finally EC2 instance metadata (IMDSv2) on Elastic Beanstalk [^126^]. The extension receives temporary credentials valid for approximately six hours and refreshes them automatically.

The IAM policy attached to the Elastic Beanstalk instance profile must grant `aps:RemoteWrite` scoped to the workspace ARN [^71^]:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMPRemoteWriteOnly",
      "Effect": "Allow",
      "Action": ["aps:RemoteWrite"],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-a1b2c3d4-e5f6g7h8"
    }
  ]
}
```

`aps:QueryMetrics` and other read actions are deliberately excluded—the ingestion role should not query the data it writes, preventing a compromised instance from extracting historical metrics.

#### 6.3.3 Filter Processor for Cardinality Control

The `filter/cardinality_control` processor performs cost-critical preprocessing. AMP pricing is consumption-based on samples ingested, and high-cardinality labels multiply volume by orders of magnitude. A metric with a `request_id` label containing a unique UUID per request generates one new time series per request—at 1,000 requests per second, this becomes 1,000 active series for a single metric family, retained for 150 days [^109^][^137^].

The filter processor drops metric names matching configured regular expressions before the exporter sees them. The patterns `.*_user_id.*`, `.*_request_id.*`, `.*_trace_id.*`, and `.*_session_id.*` catch the most common sources of cardinality explosion in web services.

#### 6.3.4 External Labels for Metric Organization

The `external_labels` block attaches static key-value pairs to every sample. These labels enable query-time filtering in Grafana (`cluster="eb-production"` restricts a dashboard to a specific EB fleet) and prevent metric name collisions when multiple environments write to the same workspace. The minimum recommended label set includes `cluster`, `environment`, and `service`.

### 6.4 AMG Workspace Setup

#### 6.4.1 Workspace Creation

Amazon Managed Grafana (AMG) workspaces provide fully managed Grafana instances with built-in AWS data source integrations [^148^]:

```bash
# Create AMG workspace
aws grafana create-workspace \
    --name "eb-observability" \
    --account-access-type "CURRENT_ACCOUNT" \
    --authentication-providers "AWS_SSO" \
    --permission-type "SERVICE_MANAGED" \
    --data-sources "[PROMETHEUS, CLOUDWATCH]" \
    --grafana-version "10.4" \
    --region us-east-1

# Response contains workspace ID and endpoint:
# {
#   "workspace": {
#     "id": "g-a1b2c3d4e5",
#     "name": "eb-observability",
#     "endpoint": "g-a1b2c3d4e5.grafana-workspace.us-east-1.amazonaws.com",
#     "status": "CREATING",
#     "authentication": {
#       "providers": ["AWS_SSO"]
#     }
#   }
# }

# Store workspace details
export AMG_WORKSPACE_ID="g-a1b2c3d4e5"
export AMG_ENDPOINT="g-a1b2c3d4e5.grafana-workspace.us-east-1.amazonaws.com"

# Wait for workspace to reach ACTIVE status
aws grafana describe-workspace \
    --workspace-id "$AMG_WORKSPACE_ID" \
    --region us-east-1 \
    --query 'workspace.status'
```

The `account-access-type` parameter controls whether the workspace accesses the current AWS account only (`CURRENT_ACCOUNT`) or the entire Organization. The `permission-type` parameter selects who manages IAM roles: `SERVICE_MANAGED` allows AMG to create policies automatically; `CUSTOMER_MANAGED` requires explicit role definition. Start with `SERVICE_MANAGED` for rapid setup and migrate to `CUSTOMER_MANAGED` when fine-grained control is required [^146^].

#### 6.4.2 VPC Endpoint and Network Access Restriction

After workspace creation, the next step restricts network access to VPC-endpoint-only mode, eliminating public internet exposure of the Grafana user interface.

```bash
# Create VPC endpoint for AMG workspace access
aws ec2 create-vpc-endpoint \
    --vpc-id "$VPC_ID" \
    --vpc-endpoint-type Interface \
    --service-name "com.amazonaws.${AWS_REGION}.grafana-workspace" \
    --subnet-ids "$PRIVATE_SUBNET_A" "$PRIVATE_SUBNET_B" \
    --security-group-ids "$EB_SECURITY_GROUP" \
    --private-dns-enabled \
    --region "$AWS_REGION"

# Update AMG workspace to restrict access to VPC endpoints only
aws grafana update-workspace-authentication \
    --workspace-id "$AMG_WORKSPACE_ID" \
    --authentication-providers "AWS_SSO" \
    --region "$AWS_REGION"
```

Only interface VPC endpoints for `grafana-workspace` are recognized by AMG; other endpoint types are ignored [^145^]. After configuration, the AMG endpoint URL resolves to private IP addresses within your VPC. Users access Grafana through a corporate network connection to the VPC—via AWS Client VPN, Direct Connect, or a bastion host.

#### 6.4.3 User and Group Assignment

Workspace access is governed through IAM Identity Center. Users are provisioned from your organization's identity directory into three Grafana roles [^143^][^146^]: **Admin** (full workspace management), **Editor** (create and modify dashboards and alerts), and **Viewer** (read-only). For a typical structure, assign the platform team Admin access, developers Editor access, and business stakeholders Viewer access.

#### 6.4.4 AMP Data Source Configuration

The final integration step connects AMG to AMP as a data source. In the AMG console, navigate to **Configuration > Data sources**, select **Amazon Managed Service for Prometheus**, configure the query URL, and set authentication to **SigV4 auth** with the **Workspace IAM role** provider [^102^]. For reproducible deployments, express this as provisioning YAML:

```yaml
# datasource-amp.yaml - AMG data source provisioning for AMP
apiVersion: 1
datasources:
  - name: "AMP Production"
    type: "grafana-amazonprometheus-datasource"
    url: "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-a1b2c3d4-e5f6g7h8/"
    isDefault: true
    editable: false
    jsonData:
      httpMethod: "POST"
      sigV4Auth: true
      sigV4AuthType: "default"      # Uses the AMG workspace IAM role
      sigV4Region: "us-east-1"
```

The trailing slash on the URL is significant—omitting it causes malformed query paths. The `sigV4AuthType: "default"` setting instructs AMG to use the workspace IAM role for signing requests. This role requires read permissions on the AMP workspace, which AMG configures automatically when using pre-integrated data sources with `SERVICE_MANAGED` permissions [^102^][^107^].

The AMP workspace must also have a resource policy permitting the Grafana service principal to query. AMG configures this automatically, but you can verify it exists:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "grafana.amazonaws.com"
      },
      "Action": [
        "aps:QueryMetrics",
        "aps:GetSeries",
        "aps:GetLabels",
        "aps:GetMetricMetadata"
      ],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-a1b2c3d4-e5f6g7h8"
    }
  ]
}
```

### 6.5 Grafana Dashboard Provisioning

#### 6.5.1 JVM Micrometer Dashboard Import

The Java application emits JVM metrics through the OpenTelemetry Java agent. Rather than building a dashboard from scratch, import the community **JVM (Micrometer)** dashboard (ID 4701) from Grafana.com [^253^]. In the AMG workspace, navigate to **Dashboards > Import**, enter `4701`, and select the AMP data source from Section 6.4.4. The dashboard includes 16 panels covering JVM Memory, Memory Pools (Eden, Survivor, Old Gen), Garbage Collection, Threads, Classloading, and HTTP I/O metrics. Ensure `resource_to_telemetry_conversion` is enabled so that `service.name` becomes queryable as a label in PromQL.

#### 6.5.2 Custom Application Dashboard

Create a service-level dashboard with panels for request rate (`sum(rate(http_server_requests_count[5m]))`), p99 latency (`histogram_quantile(0.99, sum(rate(http_server_requests_bucket[5m])) by (le))`), and error rate (`sum(rate(http_server_requests_count{status_code=~"5.."}[5m])) / sum(rate(http_server_requests_count[5m]))`). Add a panel for active connections (`sum(tomcat_sessions_active_current_sessions)`) to correlate throughput with concurrency. Configure thresholds against service level objectives—for example, 0.1% error rate and 500ms p99 latency for customer-facing APIs. Use Grafana variables to make dashboards reusable across services by templating the `service` label.

#### 6.5.3 Dashboard as Code

Manual dashboard creation produces configuration drift. Export every dashboard to JSON, clean it, and commit to version control:

```bash
# Remove environment-specific identifiers before committing
jq 'del(.id, .version, .uid)' dashboard-export.json > dashboards/jvm-production.json
```

Store cleaned JSON in `observability/dashboards/`. Use AMG's Git Sync feature to synchronize from a GitHub repository, or deploy via the Grafana API in CI/CD [^225^][^243^]. The provisioning YAML structure follows:

```yaml
# dashboards.yaml - Grafana dashboard provider configuration
apiVersion: 1
providers:
  - name: "EB Observability"
    orgId: 1
    folder: "Elastic Beanstalk"
    type: file
    disableDeletion: true
    updateIntervalSeconds: 30
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards
```

### 6.6 Cost Optimization and Monitoring

AMP pricing is consumption-based: you pay for samples ingested, storage consumed, and query samples scanned. Uncontrolled cardinality can generate unexpected bills. The following table summarizes proven cost control strategies [^109^][^137^]:

| Strategy | Implementation | Effort | Typical Savings | Trade-off |
|----------|---------------|--------|-----------------|-----------|
| Drop high-cardinality labels at collector | Add `filter` processor with regexp patterns for `user_id`, `request_id`, `trace_id` [^137^] | Low (config change) | 60-90% reduction in active series | Lose ability to query by dropped dimension |
| Increase scrape interval from 15s to 30s | Change collector batch timeout and application export interval | Low | 50% reduction in ingestion volume | Coarser granularity for troubleshooting |
| Use recording rules for frequent aggregations | Define `record` expressions in AMP rule groups namespace [^239^] | Medium | Reduces query scan costs at scale | Adds rule evaluation overhead; costs shift from query to ingestion |
| Separate workspaces per environment | Create distinct workspaces for dev, staging, and production | Low | Prevents test noise from inflating production costs | Additional workspace management overhead |
| Monitor `SamplesIngested` with CloudWatch alarm | Set alarm threshold at 120% of expected baseline [^138^] | Low | Early detection prevents billing surprises | Requires baselining period before threshold can be set |
| Drop unneeded metric families at collector | Filter out `go_*` (collector self-metrics), `process_*` if redundant | Low | 10-20% reduction in volume | May lose infrastructure visibility if filters are too broad |

The `filter` processor delivers the highest return on effort. High-cardinality labels are the single largest driver of unexpected AMP costs—a metric family exploded by a unique-per-request label can increase active series from tens to hundreds of thousands. Dropping these labels at the collector eliminates this multiplication before metrics reach AMP. The trade-off is acceptable: `user_id` and `request_id` dimensions belong in distributed tracing (Chapter 9), not time-series metrics [^137^].

Recording rules address query-time costs. When a dashboard executes a complex PromQL aggregation across millions of samples, AMP scans every sample touched. Recording rules precompute aggregations at ingestion time, shifting cost from query scanning to additional ingestion volume—typically favorable because recorded series are far fewer than raw samples scanned [^239^].

#### 6.6.1 Monitoring Ingestion Volume

Create a CloudWatch alarm on the `SamplesIngested` metric to detect cardinality explosions or traffic surges:

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name "amp-ingestion-spike" \
    --namespace "AWS/Prometheus" \
    --metric-name "SamplesIngested" \
    --dimensions Name=WorkspaceId,Value="ws-a1b2c3d4-e5f6g7h8" \
    --statistic Sum --period 300 --evaluation-periods 2 \
    --threshold 12000000 \
    --comparison-operator GreaterThanThreshold \
    --alarm-actions "arn:aws:sns:us-east-1:123456789012:alerts"
```

Set the threshold at 120% of baseline after a one-week observation period. Additional AMP CloudWatch metrics include `ActiveSeries`, `IngestionRate`, `QueryMetricsTPS`, and `DiscardedSamples` [^138^]. An alarm on `DiscardedSamples` above zero signals quota limits or malformed submissions [^144^].

#### 6.6.2 Cardinality Control Best Practices

Beyond the filter processor, standardize the label set across services and define an allowed-label registry (`service`, `environment`, `cluster`, `status_code`, `method`, `path`). Reject deployments emitting labels outside this set. Never use dynamically generated values as label values—IP addresses, container IDs, process IDs, and timestamps all explode cardinality in production. Use separate AMP workspaces for development, staging, and production to prevent test noise from inflating production costs [^137^].

#### 6.6.3 Pricing Tiers and Volume Discounts

AMP pricing operates on a tiered model. As of 2025, the first 2 billion samples per month cost $0.90 per 10 million; the next 250 billion cost $0.35 per 10 million; beyond 252 billion, $0.16 per 10 million [^109^]. Storage is $0.03 per GB-month; query processing is $0.10 per billion samples scanned. No reserved pricing exists for AMP workspaces, but AWS account teams may negotiate custom pricing for sustained high-volume usage. AMG pricing is based on license edition (Enterprise or Standard) and active user count.

The default retention period for AMP is 150 days and is not configurable per workspace. For longer retention, implement a dual-write strategy: stream metrics to AMP for operational dashboards while simultaneously archiving to Amazon S3 in Parquet format. The collector supports multiple exporters in the same pipeline, writing to both AMP and S3 without additional application instrumentation.
