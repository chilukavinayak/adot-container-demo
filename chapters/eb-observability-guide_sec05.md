## 5. Architecture 1 — In-House Prometheus and Grafana

### 5.1 Architecture Overview

Architecture 1 implements a fully self-hosted observability stack in which every component — the Java application, the OpenTelemetry (OTEL) collector, Prometheus, and Grafana — runs as a co-located container on a single AWS Elastic Beanstalk (EB) instance. No metric data leaves the Virtual Private Cloud (VPC). No AWS-managed observability service is consumed. This design is appropriate for environments with strict data-sovereignty requirements, air-gapped networks, or policies that prohibit managed telemetry services.

The four containers are defined in a single `docker-compose.yml` file and deployed on the "Docker running on 64bit Amazon Linux 2023" platform branch. Docker Compose creates a default bridge network that allows all services to resolve each other by service name [^28^][^34^]. The Java application emits metrics via OTLP/HTTP to the collector, the collector forwards those metrics to Prometheus using the Prometheus remote write protocol, and Grafana queries Prometheus for dashboard rendering. Because all traffic occurs on the container network or over `localhost` inside the same EC2 instance, no metric-bearing request traverses a public IP address, a NAT gateway, or an AWS service endpoint.

The architecture diagram below illustrates the component layout and data flow:

```mermaid
flowchart LR
    subgraph "Elastic Beanstalk Instance (Private Subnet)"
        direction TB
        APP["Java App<br/>(OTLP/HTTP 4318)"]
        OTEL["OTEL Collector<br/>(4318 → remote write)"]
        PROM["Prometheus<br/>(9090 + remote-write-receiver)"]
        GRAF["Grafana<br/>(3000)"]
    end

    APP -->|"OTLP/HTTP<br/>http://otel-collector:4318"| OTEL
    OTEL -->|"Prometheus Remote Write<br/>http://prometheus:9090/api/v1/write"| PROM
    GRAF -->|"PromQL Query<br/>http://localhost:9090"| PROM

    subgraph "Access Control"
        ACCESS["VPN / Bastion / Internal ALB<br/>(IP-restricted)"]
    end

    ACCESS -->|"HTTPS 3000"| GRAF

    style APP fill:#6B7B8D,stroke:#4A5568,color:#fff
    style OTEL fill:#8899AA,stroke:#4A5568,color:#fff
    style PROM fill:#7C8EA0,stroke:#4A5568,color:#fff
    style GRAF fill:#5C6E7F,stroke:#4A5568,color:#fff
    style ACCESS fill:#A0AEC0,stroke:#4A5568,color:#000
```

**Figure 5.1 — Architecture 1: All observability components co-located on a single Elastic Beanstalk instance. Metric data never leaves the VPC.**

#### 5.1.1 Component Placement and Networking

All four containers run on the same EC2 instance provisioned by Elastic Beanstalk. The Docker platform on Amazon Linux 2023/2023 uses Docker Compose v3 format, and containers defined in the same `docker-compose.yml` share a default bridge network [^30^][^41^]. This shared network enables two communication patterns: service-name DNS resolution (`http://prometheus:9090`) and localhost access for ports bound to `127.0.0.1` inside a container. The OTEL collector exposes port `4318` for OTLP ingestion; Prometheus exposes port `9090` for remote-write ingestion and PromQL queries; Grafana exposes port `3000` for the web user interface. Only Grafana's port `3000` is mapped to the host; Prometheus binds to `127.0.0.1:9090` so that it accepts only local connections from the Grafana container.

#### 5.1.2 Data Flow

The metric path follows three hops, all internal to the EB instance. First, the Java application, instrumented with the OTEL Java agent, emits OTLP/HTTP metric payloads to `http://otel-collector:4318` (v1/metrics). Second, the OTEL collector — running as a sidecar — receives the OTLP data, applies any configured processors (batch, filter, resource enrichment), and exports via the `prometheusremotewrite` exporter to `http://prometheus:9090/api/v1/write` [^126^][^130^]. Third, Prometheus stores the samples in its local Time-Series Database (TSDB) and serves queries at `/api/v1/query` and `/api/v1/query_range`. Grafana, provisioned with a Prometheus datasource pointing to `http://localhost:9090`, renders dashboards without any external dependency.

#### 5.1.3 Security Model

The security posture rests on three controls. First, **network containment**: the EB environment resides in private subnets with `AssociatePublicIpAddress: false` and an internal Application Load Balancer (ALB); no route from the public internet reaches the instance [^32^][^152^]. Second, **service isolation**: Prometheus binds exclusively to `127.0.0.1:9090`, so even a process running on the same host cannot reach its API or UI from an external interface. Only Grafana, which runs in the same network namespace, can query it via `localhost`. Third, **access control for Grafana**: the web UI is exposed on port `3000` but is reachable only through an internal ALB with a corporate IP whitelist, an AWS SSO proxy, or a VPN/bastion host. Grafana's admin password is injected through an environment variable; anonymous access and user signup are disabled.

### 5.2 Prometheus Container Configuration

Prometheus operates in "receiver" mode in this architecture. It does not scrape targets — all metric data arrives via remote write from the OTEL collector. This simplifies the scrape configuration but requires enabling the remote-write-receiver feature.

#### 5.2.1 Prometheus Configuration File

Create a file named `prometheus.yml` in the source bundle. The configuration defines a 30-second global scrape interval but contains no `scrape_configs` entries because the collector pushes data rather than waiting for Prometheus to pull it. The `external_labels` block identifies the environment for any future federation or remote-read scenario.

```yaml
# prometheus.yml — Architecture 1: Receiver-mode Prometheus

global:
  scrape_interval: 30s
  evaluation_interval: 30s
  external_labels:
    environment: 'production'
    replica: 'eb-instance-1'

# No scrape_configs — data arrives via remote write from OTEL collector

# Storage and retention settings are passed as command-line flags
# in docker-compose.yml, not in this file.
```

The `scrape_interval` of `30s` is retained as a default even though no scraping occurs. If you later add a `scrape_configs` entry for node-exporter or other local targets, Prometheus will use this interval. All storage-related parameters — retention time, TSDB path, and feature flags — are supplied as container command-line arguments because they are runtime flags rather than YAML configuration [^231^][^227^].

#### 5.2.2 Remote Write Receiver and Lifecycle Flags

The Prometheus container must start with two additional flags. The `--web.enable-remote-write-receiver` flag activates the `/api/v1/write` endpoint so the collector can push samples [^231^][^233^]. The `--web.enable-lifecycle` flag enables the `/-/reload` endpoint, allowing configuration changes without container restart (useful when updating rules via a sidecar). In Prometheus versions prior to 3.0, this feature was enabled via `--enable-feature=remote-write-receiver`; current versions use the dedicated web flag [^231^][^228^].

The full flag set passed to the Prometheus container is:

| Flag | Purpose |
|------|---------|
| `--config.file=/etc/prometheus/prometheus.yml` | Path to the configuration file inside the container |
| `--storage.tsdb.path=/prometheus` | TSDB storage directory (backed by a Docker volume) |
| `--storage.tsdb.retention.time=30d` | Retain samples for 30 days |
| `--web.enable-remote-write-receiver` | Accept remote write requests from the collector |
| `--web.enable-lifecycle` | Allow runtime configuration reload via `/-/reload` |
| `--web.listen-address=127.0.0.1:9090` | Bind exclusively to localhost; external access blocked |

Prometheus TSDB creates 2-hour blocks by default and compacts them over time into larger blocks for efficient querying [^226^]. A 30-day retention window means Prometheus will discard blocks older than 30 days. On a moderately active Java application emitting ~5,000 samples per minute, 30 days of retention typically consumes 10–20 GB of disk, though actual consumption depends on label cardinality and scrape rate.

#### 5.2.3 Container Resource Allocation and Storage

Prometheus requires a minimum of 512 MB of memory for TSDB operations, including head-block maintenance, WAL (Write-Ahead Log) compaction, and query execution [^226^]. The Docker volume `prometheus-data` mounts to `/prometheus` inside the container so that data persists across container restarts. However, this volume is host-local: when the Auto Scaling Group (ASG) replaces the EC2 instance — whether due to a scaling event, health-check failure, or deployment — the historical data on the old instance's local disk is lost [^28^].

The mitigation is to mount an Amazon Elastic File System (EFS) volume at `/prometheus` instead of a local Docker volume. EFS provides network-attached storage that survives instance replacement. To use EFS, create an EFS file system in the same VPC, mount it on the EB instance via `.ebextensions/efs-mount.config`, and adjust the volume definition in `docker-compose.yml` to reference the host mount point. If EFS is not available, accept that historical data is bounded by the instance lifecycle and treat Prometheus as an operational monitoring tool rather than a long-term metrics archive.

#### 5.2.4 Security: Binding to Localhost

The `--web.listen-address=127.0.0.1:9090` flag is the critical security control for the Prometheus container. By default, Prometheus listens on all interfaces (`0.0.0.0:9090`), which would expose the UI and API to any process that can reach the EC2 instance on port 9090 — including other instances in the VPC if the security group allows it. Binding to `127.0.0.1` restricts access to processes on the same host. Because Grafana runs in a container on the same Docker bridge network, it reaches Prometheus via the service name (`http://prometheus:9090`) internally, or the Prometheus container can be configured to listen on `0.0.0.0` within the bridge while relying on Docker network isolation. The recommended approach for this architecture is to bind Prometheus to `0.0.0.0:9090` on the Docker bridge but **not** publish port 9090 to the host, keeping it entirely inside the container network. The `web.listen-address=127.0.0.1:9090` configuration is applied when Prometheus needs to be reachable only from containers on the same host that access it via `localhost` mapping.

### 5.3 Grafana Container Configuration

Grafana is provisioned entirely through configuration files mounted into the container. No manual UI setup is required on first launch. The provisioning system reads YAML files from `/etc/grafana/provisioning/` at startup and creates datasources and dashboards automatically [^238^][^225^].

#### 5.3.1 Grafana Provisioning: Datasource Configuration

Create a file at `provisioning/datasources/prometheus.yml` in your source bundle. Grafana mounts this directory into `/etc/grafana/provisioning/datasources`.

```yaml
# provisioning/datasources/prometheus.yml — Auto-configured Prometheus datasource

apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      manageAlerts: true
      prometheusType: Prometheus
      prometheusVersion: "3.0.0"
      timeInterval: "30s"
      incrementalQueryOverlapWindow: "10m"
```

The `url` field uses the Docker Compose service name `prometheus`, which resolves to the Prometheus container's internal IP via Docker's embedded DNS server [^235^]. The `access: proxy` setting instructs Grafana to proxy all queries through its own backend rather than exposing the Prometheus URL directly to the browser. Setting `editable: false` prevents users from modifying the datasource through the UI, ensuring that version-controlled provisioning remains the source of truth [^225^]. The `timeInterval: 30s` value should match Prometheus's global scrape interval so that Grafana's query frontend does not request more granular data than exists.

For dashboard provisioning, create a provider file at `provisioning/dashboards/dashboards.yml`:

```yaml
# provisioning/dashboards/dashboards.yml — Dashboard provider

apiVersion: 1

providers:
  - name: default
    orgId: 1
    folder: ""
    type: file
    disableDeletion: false
    editable: false
    options:
      path: /etc/grafana/provisioning/dashboards
```

Place exported dashboard JSON files in the same `provisioning/dashboards/` directory. Grafana loads them at startup and refreshes them on interval.

#### 5.3.2 Security Hardening

Grafana's default security settings are unsuitable for production. The container must be configured through environment variables to override the default admin credentials and disable public signup.

| Environment Variable | Value | Effect |
|----------------------|-------|--------|
| `GF_SECURITY_ADMIN_PASSWORD__FILE` | `/run/secrets/admin_password` | Admin password read from a secret file (preferred) or use `GF_SECURITY_ADMIN_PASSWORD` directly |
| `GF_USERS_ALLOW_SIGN_UP` | `false` | Disables user registration; only pre-created accounts can access |
| `GF_USERS_ALLOW_ORG_CREATE` | `false` | Prevents users from creating new organizations |
| `GF_AUTH_ANONYMOUS_ENABLED` | `false` | Disables anonymous dashboard access |
| `GF_AUTH_BASIC_ENABLED` | `true` | Enables basic authentication (behind VPN/SSO proxy) |
| `GF_SERVER_HTTP_PORT` | `3000` | Grafana listens on port 3000 |
| `GF_SERVER_ROOT_URL` | `https://grafana.internal.company.com` | External URL for callback links |

For environments with AWS SSO, configure Grafana's generic OAuth integration pointing to the AWS SSO SAML endpoint, or place Grafana behind an authentication proxy (such as AWS Application Load Balancer with Amazon Cognito or a custom nginx reverse proxy) that handles identity verification before requests reach port 3000. The Grafana container itself is exposed on port `3000` mapped to the host, but access is restricted by the internal ALB's security group rules to corporate IP ranges or VPN CIDR blocks only.

#### 5.3.3 Container Port and Access Pattern

Grafana is the only observability component that exposes a port to the host: `3000:3000` in the `docker-compose.yml`. This port is reached through the internal ALB, which terminates TLS and forwards to the instance. The ALB listener rule should restrict source addresses to the organization's IP ranges. No direct path from the internet to Grafana exists when the EB environment uses `ELBScheme: internal` [^32^].

### 5.4 Complete docker-compose.yml for Architecture 1

The `docker-compose.yml` below defines all four services with explicit memory limits, health checks, volume mounts, and dependency ordering. This file is the complete, deployable configuration for Architecture 1. Place it at the root of your Elastic Beanstalk source bundle.

```yaml
# docker-compose.yml — Architecture 1: In-House Prometheus + Grafana
# Platform: Docker running on 64bit Amazon Linux 2023
# File format: Docker Compose v3.8

version: '3.8'

services:

  # ---------------------------------------------------------------------------
  # Service: Java Application
  # Emits OTLP/HTTP metrics to the OTEL collector sidecar
  # ---------------------------------------------------------------------------
  app:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/my-java-app:${VERSION:-latest}"
    ports:
      - "8080:8080"
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
      - OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
      - OTEL_METRICS_EXPORTER=otlp
      - OTEL_RESOURCE_ATTRIBUTES=service.name=my-java-app,deployment.environment=production
      - JAVA_TOOL_OPTIONS=-javaagent:/opt/otel/opentelemetry-javaagent.jar
    depends_on:
      otel-collector:
        condition: service_started
    mem_limit: 1G
    restart: always
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s

  # ---------------------------------------------------------------------------
  # Service: OTEL Collector (Sidecar)
  # Receives OTLP on port 4318, exports via Prometheus remote write
  # ---------------------------------------------------------------------------
  otel-collector:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/otel-collector-contrib:${OTEL_VERSION:-0.96.0}"
    command: ["--config=/etc/otel-collector-config.yaml"]
    environment:
      - AWS_REGION=${AWS_REGION}
    volumes:
      - ./otel-collector-config.yaml:/etc/otel-collector-config.yaml:ro
    mem_limit: 256m
    restart: always
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:13133/"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s

  # ---------------------------------------------------------------------------
  # Service: Prometheus (Metrics Backend)
  # Receives remote write from collector; serves PromQL queries to Grafana
  # ---------------------------------------------------------------------------
  prometheus:
    image: "prom/prometheus:v3.0.0"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'
      - '--storage.tsdb.wal-compression'
      - '--web.enable-remote-write-receiver'
      - '--web.enable-lifecycle'
      - '--web.listen-address=0.0.0.0:9090'
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    mem_limit: 512m
    restart: always
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:9090/-/healthy"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s

  # ---------------------------------------------------------------------------
  # Service: Grafana (Visualization)
  # Queries Prometheus; UI exposed on port 3000
  # ---------------------------------------------------------------------------
  grafana:
    image: "grafana/grafana:11.0.0"
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_USERS_ALLOW_ORG_CREATE=false
      - GF_AUTH_ANONYMOUS_ENABLED=false
      - GF_AUTH_BASIC_ENABLED=true
      - GF_SERVER_HTTP_PORT=3000
      - GF_PATHS_PROVISIONING=/etc/grafana/provisioning
    volumes:
      - ./provisioning/datasources:/etc/grafana/provisioning/datasources:ro
      - ./provisioning/dashboards:/etc/grafana/provisioning/dashboards:ro
      - grafana-data:/var/lib/grafana
    depends_on:
      prometheus:
        condition: service_started
    mem_limit: 256m
    restart: always
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s

# -----------------------------------------------------------------------------
# Volumes
# -----------------------------------------------------------------------------
volumes:
  prometheus-data:
    driver: local
  grafana-data:
    driver: local
```

#### 5.4.1 Service Dependencies and Startup Order

The `depends_on` directives establish a startup sequence: Grafana waits for Prometheus, and the application container waits for the collector. Note that Docker Compose `depends_on` with `condition: service_started` ensures the dependency container has entered the running state before the dependent container starts; it does not guarantee that the service inside the container is ready to accept connections [^30^]. The health checks defined on each service provide readiness signals. For production deployments, consider adding a startup script in the application container that retries the OTLP endpoint until the collector responds.

#### 5.4.2 Volume Definitions

Two named volumes are declared. `prometheus-data` persists TSDB blocks and WAL files across container restarts. `grafana-data` stores Grafana's SQLite database (user sessions, preferences, annotation history). Both use the `local` driver, meaning data resides on the EC2 instance's root volume or attached Elastic Block Store (EBS). As noted in Section 5.2.3, this data is lost on ASG replacement. For Grafana, the loss is typically acceptable because dashboards are provisioned from files and user accounts can be re-created from SSO. For Prometheus, the impact is the loss of historical metrics, which may or may not be acceptable depending on operational requirements.

#### 5.4.3 Network Configuration

All services run on Docker's default bridge network created by Compose. This network provides DNS resolution by service name: the `app` container can resolve `otel-collector` to the collector's container IP, and the collector can resolve `prometheus` to the Prometheus container IP [^28^][^66^]. No explicit `networks` block is required in the Compose file for this pattern. The default bridge network is internal to the host; containers are not reachable from other EC2 instances unless their ports are explicitly mapped to the host via the `ports` directive. Only Grafana's port `3000` and the application's port `8080` are published to the host.

### 5.5 Resource Allocation and Sizing

Running four containers on a single EC2 instance requires careful resource allocation. The table below summarizes memory limits, CPU expectations, and storage requirements for a typical small-to-medium Java application emitting JVM and Micrometer metrics.

| Service | Memory Limit | vCPU Share | Storage | Notes |
|---------|-------------|------------|---------|-------|
| Java Application | 1,024 MB | 1.0 | — | Includes JVM heap, OTEL agent overhead (~50 MB), and application code |
| OTEL Collector | 256 MB | 0.25 | — | Sufficient for 5,000–10,000 samples/minute with batch processor |
| Prometheus | 512 MB | 0.5 | 20 GB (30d retention) | TSDB head block + WAL compression; scales with series cardinality |
| Grafana | 256 MB | 0.25 | 1 GB | Dashboard rendering; minimal for small user counts |
| **Total Reserved** | **2,048 MB** | **2.0** | **21 GB** | Minimum for stable operation |

**Table 5.1 — Per-container resource allocation for Architecture 1 on Elastic Beanstalk.**

The minimum EC2 instance type that can sustain this allocation is `t3.medium` (2 vCPU, 4 GB memory) [^115^]. A `t3.medium` provides 4 GB of RAM, leaving approximately 2 GB for the operating system, Docker daemon, Elastic Beanstalk host agent, and headroom for memory spikes. For production workloads with higher metric volume or concurrent Grafana users, upgrade to `t3.large` (2 vCPU, 8 GB) or `m6g.medium` (1 vCPU, 4 GB on Graviton) to reduce CPU credit exhaustion risk. The `mem_limit` values in `docker-compose.yml` are enforced by the Docker runtime; if a container exceeds its limit, the Out-of-Memory (OOM) killer terminates it [^30^]. Prometheus is the most likely candidate for OOM under high cardinality, so monitor `prometheus_tsdb_head_series` and increase the memory limit if the series count exceeds ~100,000 active series.

### 5.6 Limitations and Mitigations

Architecture 1 trades operational simplicity for durability and scale. The following limitations must be evaluated against your workload requirements before selecting this design.

#### 5.6.1 Ephemeral Prometheus Storage

Prometheus data is stored on local disk (Docker volume backed by the instance's EBS root volume). When the Auto Scaling Group replaces the instance — due to a failed health check, a scaling event, or a deployment triggering a rolling update — the new instance starts with an empty Prometheus TSDB. All historical metrics accumulated on the previous instance are lost unless the volume is snapshotted and restored, which EB does not do automatically.

**Mitigation**: Mount an EFS file system at `/var/lib/docker/volumes/prometheus-data` (or directly at `/prometheus` inside the container) to provide network-attached storage that persists across instance replacements. Alternatively, accept the limitation: for many operational monitoring use cases, 30 days of metrics is a convenience, not a hard requirement, and losing historical data during an instance replacement is an acceptable trade-off for a self-hosted stack that costs $200–400 per month versus $800–1,200 for a managed alternative.

#### 5.6.2 Single-Node Prometheus: No High Availability

This architecture runs a single Prometheus container. There is no replication, no clustering, and no horizontal scaling. If the Prometheus container crashes or the instance fails, metric ingestion stops until the container restarts or the ASG provisions a replacement. Queries against historical data are unavailable during the outage.

**Mitigation**: For development and small production workloads, this is often acceptable. Prometheus's local storage and single-binary architecture are inherently single-node; high availability requires either Prometheus's native Agent mode with remote write to a clustered backend (Amazon Managed Prometheus or Mimir) or running duplicate scrapers with external Thanos sidecars — patterns that fall outside Architecture 1's scope. If high availability is required, proceed to Architecture 2 (Chapter 6) or Architecture 3 (Chapter 7).

#### 5.6.3 Resource Contention on a Single Host

Four containers compete for CPU, memory, and disk I/O on a single EC2 instance. The Java application's garbage collection pauses, Prometheus's TSDB compaction, and Grafana's dashboard rendering all share the same physical resources. Under sustained load, this contention produces latency spikes in both the application and the observability stack.

**Mitigation**: The `t3.medium` minimum specified in Table 5.1 provides burst CPU credits that absorb transient load spikes. For steady-state production workloads, use an `m`-class instance (e.g., `m6i.large`) with dedicated CPU resources. Monitor instance-level metrics via CloudWatch (`CPUUtilization`, `mem_used_percent`, `diskops`) and Grafana's own resource dashboards. If the instance consistently exceeds 70% CPU or 80% memory utilization, vertically scale before the observability stack becomes a source of application instability.

#### 5.6.4 Summary: When to Choose Architecture 1

Architecture 1 is the appropriate baseline when: (a) organizational policy prohibits managed observability services, (b) the deployment operates in an air-gapped or data-sovereignty-sensitive environment, (c) the team has existing Prometheus and Grafana expertise, or (d) the workload is small enough that the cost of managed alternatives is not justified. The complete absence of external metric-bound traffic means this architecture passes security audits that require zero data egress from the VPC. The trade-off is operational ownership: the team manages storage capacity, retention, backups, and scaling. When these responsibilities exceed operational capacity, Architecture 2 (Amazon Managed Prometheus with Amazon Managed Grafana) provides the same functional architecture without the management burden.
