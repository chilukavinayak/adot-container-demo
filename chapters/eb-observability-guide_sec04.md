## 4. OpenTelemetry Collector Sidecar Configuration

The OpenTelemetry Collector is the central routing component of the observability pipeline. Running as a sidecar container on each Elastic Beanstalk instance, it receives telemetry from the Java application via the OpenTelemetry Protocol (OTLP), processes and batches that data, and exports it to the metrics backend through Prometheus Remote Write. This chapter provides a complete, production-ready collector configuration that serves as the shared foundation for all three backend architectures described in Chapters 5 through 7. Those chapters modify only the remote write endpoint and authentication parameters while reusing the configuration structure defined here.

### 4.1 Sidecar Pattern on Elastic Beanstalk

#### 4.1.1 Why the Sidecar Pattern Is Required

Elastic Beanstalk's Docker platform runs containers independently on each EC2 instance using Docker Compose. Unlike Kubernetes, which provides a DaemonSet controller for deploying a single collector agent per node, Elastic Beanstalk offers no equivalent mechanism [^72^]. Each instance in an Auto Scaling group is autonomous, with no host-level agent deployment path that automatically covers newly launched instances.

The sidecar pattern addresses this gap by co-locating the collector container within the same Docker Compose stack as the application container. Both containers run on the same EC2 instance and share a Docker bridge network, enabling direct inter-container communication without traffic leaving the host [^28^][^66^]. Each application instance gets its own isolated collector, eliminating cross-service head-of-line blocking. No service discovery is required because the application addresses the collector by its Docker Compose service name. The collector's lifecycle is bound to the application deployment, ensuring version compatibility between the OpenTelemetry Java agent and the collector [^72^].

The collector is marked as non-essential to application availability. If the collector exits or becomes unhealthy, the application continues serving requests. Telemetry is lost during the outage, but service availability is preserved — a trade-off appropriate because metrics are eventually consistent, whereas application downtime directly impacts users [^72^].

#### 4.1.2 Docker Compose Service Definition for the Collector

The collector service requires several specific attributes. The `depends_on` directive ensures the collector starts before the application container, preventing the Java agent from sending metrics to a non-existent endpoint [^72^]. A shared Docker bridge network enables communication using service names as hostnames [^28^]. The `restart: unless-stopped` policy restarts the collector on failure while allowing deliberate shutdowns during deployments [^209^]. Resource limits of 256 MB memory and 128 CPU units (0.125 vCPU) suffice for a medium-throughput Java application emitting hundreds to thousands of metrics per second [^72^][^96^].

#### 4.1.3 Container Communication Model

The Java application sends OTLP data to the collector using the collector's Docker Compose service name and port. The recommended path uses HTTP/protobuf on port 4318, with gRPC available on port 4317 [^52^]:

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
```

Within the Docker bridge network created by Docker Compose, the name `otel-collector` resolves to the collector container's internal IP address [^28^][^99^]. The collector's OTLP receiver binds to `0.0.0.0` to accept connections from any interface within the bridge network. The collector uses `expose` rather than `ports` in the compose file, making OTLP endpoints available to other containers on the same network while preventing external access from outside the host [^74^]. Even though the receiver binds to all interfaces, no traffic can reach it from outside the Docker network.

```mermaid
flowchart LR
    subgraph EB["Elastic Beanstalk Instance"]
        direction LR
        subgraph DN["Docker Bridge Network"]
            APP["Java App<br/>(OTEL Agent)"]
            COL["OTEL Collector<br/>Sidecar"]
        end
        APP -->|"OTLP/HTTP<br/>otel-collector:4318"| COL
    end
    COL -->|"Prometheus Remote Write<br/>SigV4 + HTTPS"| AMP["Backend<br/>(AMP / Mimir / Prometheus)"]
    style DN fill:#f5f5f5,stroke:#8899AA
    style APP fill:#ffffff,stroke:#4A5568
    style COL fill:#ffffff,stroke:#4A5568
    style AMP fill:#ffffff,stroke:#4A5568,stroke-dasharray: 5 5
```

### 4.2 Collector Configuration for Prometheus Remote Write

The collector configuration has five sections: `receivers`, `processors`, `exporters`, `extensions`, and `service`. Each is fully specified below with comments explaining every parameter. This configuration requires the `otel/opentelemetry-collector-contrib` distribution, which includes the Prometheus Remote Write exporter and SigV4 authentication extension [^134^].

```yaml
# ---------------------------------------------------------------------------
# otel-collector-config.yaml
# OpenTelemetry Collector sidecar configuration for Elastic Beanstalk
# Receives OTLP from Java app, exports via Prometheus Remote Write
# Compatible with: AMP, Grafana Mimir, self-hosted Prometheus
# ---------------------------------------------------------------------------

extensions:
  # Health check endpoint for container orchestrator probing.
  # Returns HTTP 200 at / when collector is operational.
  health_check:
    endpoint: 0.0.0.0:13133

  # SigV4 authentication extension for AWS Managed Prometheus.
  # Signs outgoing remote write requests using AWS Signature Version 4.
  # No credentials specified: uses default credential chain
  # (EC2 instance metadata → IAM role attached to EB instance).
  sigv4auth:
    region: "${AWS_REGION}"
    service: "aps"

receivers:
  otlp:
    protocols:
      grpc:
        # Bind to all interfaces for Docker bridge inter-container
        # routing. Restricted to Docker network by compose file (no
        # host port mapping). Not accessible externally.
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
        cors:
          # Restrict to collector service name and localhost within
          # the Docker internal network.
          allowed_origins:
            - "http://otel-collector:4318"
            - "http://localhost:4318"

processors:
  # Memory limiter prevents OOM kills during traffic spikes.
  # limit_mib: 75% of container memory limit (192 MB of 256 MB).
  # spike_limit_mib: one-third of limit_mib for burst headroom.
  memory_limiter:
    check_interval: 1s
    limit_mib: 192
    spike_limit_mib: 64

  # Filter processor drops high-cardinality metrics before export.
  # Per-request and per-user identifiers cause cardinality explosion
  # in Prometheus backends, driving up storage and query costs.
  filter/drop_noisy:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*\\.user_id"
          - ".*\\.request_id"
          - ".*\\.trace_id"
          - ".*\\.session_id"
          - ".*\\.client_ip"

  # Resource processor adds environment-level labels for dashboard
  # filtering and grouping in Grafana.
  resource:
    attributes:
      - key: deployment.environment
        value: "${DEPLOYMENT_ENV:production}"
        action: upsert
      - key: service.namespace
        value: "${SERVICE_NAMESPACE:default}"
        action: upsert
      - key: host.name
        value: "${HOSTNAME}"
        action: insert

  # Batch processor groups metrics for efficient remote write.
  # timeout: max wait before sending a partial batch.
  # send_batch_size: target metrics per batch.
  # send_batch_max_size: hard cap to prevent oversized requests.
  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500

exporters:
  # Prometheus Remote Write exporter. Sends metrics to any Prometheus-
  # compatible backend. The endpoint is provided via environment variable
  # and varies by architecture (Chapters 5-7 specify endpoint formats).
  prometheusremotewrite:
    endpoint: "${PROMETHEUS_REMOTE_WRITE_ENDPOINT}"
    auth:
      authenticator: sigv4auth

    # External labels attached to every time series for source identification.
    external_labels:
      cluster: "${CLUSTER_NAME:eb-cluster}"
      environment: "${DEPLOYMENT_ENV:production}"

    # Convert OTel resource attributes to Prometheus labels.
    # Preserves service.name, deployment.environment, etc.
    resource_to_telemetry_conversion:
      enabled: true

    timeout: 30s
    compression: snappy

    # Retry with exponential backoff for transient failures.
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

    # In-memory queue buffers metrics during backend outages.
    # 1000 batches = ~2.5 min buffer at 1000 metrics per 10s batch.
    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

  # Debug exporter for troubleshooting. Enable only during development.
  debug:
    verbosity: basic

service:
  extensions: [health_check, sigv4auth]

  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop_noisy, resource, batch]
      exporters: [prometheusremotewrite]

  telemetry:
    logs:
      level: info
    metrics:
      level: normal
      address: 0.0.0.0:8888
```

#### 4.2.1 Receivers: OTLP with gRPC and HTTP

The OTLP receiver exposes gRPC on port 4317 and HTTP on port 4318 [^52^]. Both bind to `0.0.0.0`, required for Docker bridge inter-container routing. This is secured by using `expose` (not `ports`) in the compose file, which prevents external access [^74^]. The CORS configuration restricts allowed origins to the collector service name within the Docker network and localhost, preventing unauthorized cross-origin requests [^211^]. For server-side Java applications, CORS is not functionally required, but this restrictive configuration provides defense in depth.

#### 4.2.2 Processors: Memory Limiter, Filter, Resource, and Batch

The `memory_limiter` processor monitors collector memory usage and drops data when consumption exceeds `limit_mib` (192 MB, 75% of the 256 MB container limit). The `spike_limit_mib` of 64 MB allows brief bursts before throttling. A `check_interval` of 1 second ensures rapid response to memory pressure [^96^].

The `filter/drop_noisy` processor uses regular expression matching to exclude high-cardinality metrics before they reach the backend. Metrics containing user IDs, request IDs, trace IDs, session IDs, or client IPs can generate millions of unique time series, increasing storage costs and degrading query performance [^129^]. Customize the patterns to match metrics your application produces. The `regexp` match type provides flexibility to match multiple patterns with a single rule [^129^].

The `resource` processor adds three labels: `deployment.environment` (stage identification), `service.namespace` (service grouping), and `host.name` (EC2 instance identifier). The `batch` processor groups data points into larger payloads for efficient remote write, waiting up to 10 seconds to accumulate 1000 metrics, with a hard cap of 1500 to prevent oversized batches [^19^].

#### 4.2.3 Exporters: Prometheus Remote Write

The `prometheusremotewrite` exporter pushes metrics to any Prometheus-compatible backend [^19^]. The `endpoint` receives the remote write URL via the `PROMETHEUS_REMOTE_WRITE_ENDPOINT` environment variable. Chapters 5, 6, and 7 provide specific endpoint values for self-hosted Prometheus, Amazon Managed Prometheus, and Grafana Mimir.

Authentication uses the `sigv4auth` extension, which signs each HTTP request with AWS Signature Version 4. No credentials appear in the configuration; the extension retrieves temporary credentials from the EC2 instance metadata service, provided by the IAM instance profile attached to the Elastic Beanstalk environment [^126^]. The `resource_to_telemetry_conversion` setting converts OpenTelemetry resource attributes into Prometheus labels, preventing loss of `service.name` and `deployment.environment` during format conversion [^19^].

The `retry_on_failure` block handles transient errors with exponential backoff starting at 5 seconds, capping at 30 seconds, and stopping after 5 minutes. The `sending_queue` provides an in-memory buffer of 1000 batches, absorbed by five parallel consumer workers during short backend outages [^19^][^212^].

#### 4.2.4 Extensions: Health Check and SigV4 Authentication

The `health_check` extension exposes an HTTP endpoint on port 13133 that returns 200 when the collector is operational. Docker Compose uses this for container health probes, detecting and restarting unhealthy collectors [^72^].

The `sigv4auth` extension signs requests for the Prometheus Remote Write exporter. It requires `region` (AWS region of the backend) and `service` (set to `"aps"` for Amazon Managed Prometheus). The extension follows the AWS credential provider chain: environment variables, shared credentials file, then EC2 instance metadata service (IMDS), which is the source in this deployment because the EB EC2 instance has an IAM role attached [^126^].

#### 4.2.5 Service Pipeline

The `service` section assembles components into a pipeline. The `metrics` pipeline flows through `memory_limiter` (safeguard), `filter/drop_noisy` (cardinality control), `resource` (label enrichment), and `batch` (efficiency optimization) before reaching `prometheusremotewrite`. Both extensions are activated in the `extensions` list [^52^].

### 4.3 Security Hardening for Collector

#### 4.3.1 Network Isolation on the Docker Bridge

The OTLP receiver binds to `0.0.0.0:4318`. In Kubernetes with shared network namespaces, `127.0.0.1` would be preferred [^74^], but on Elastic Beanstalk's Docker bridge network, containers have separate network namespaces connected to the bridge. Inter-container communication requires the receiver to listen on all interfaces [^127^][^133^].

Security is enforced through two mechanisms. First, the compose file uses `expose` rather than `ports` for all collector ports, making them available only to containers on the same Docker network [^74^]. Second, the Elastic Beanstalk security group allows inbound traffic only on port 80 from the load balancer. No rule permits external traffic on ports 4317 or 4318. This combination ensures the OTLP endpoint is reachable only by the application container on the same instance.

#### 4.3.2 SigV4 Authentication with IAM Roles

The Prometheus Remote Write exporter uses AWS SigV4 to authenticate every request. No access keys or tokens are stored in the configuration. The `sigv4auth` extension retrieves credentials from the EC2 instance metadata service (IMDSv2), providing temporary credentials derived from the IAM instance profile [^126^].

The IAM policy attached to the instance profile must include `aps:RemoteWrite` scoped to the AMP workspace ARN. For self-hosted Prometheus or Grafana Mimir (Chapters 5 and 7), the `auth` block is omitted or replaced with the backend's authentication mechanism. The minimal IAM policy for Amazon Managed Prometheus:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aps:RemoteWrite",
        "aps:GetSeries",
        "aps:GetLabels",
        "aps:GetMetricMetadata"
      ],
      "Resource": "arn:aws:aps:${AWS_REGION}:${ACCOUNT_ID}:workspace/${WORKSPACE_ID}"
    }
  ]
}
```

#### 4.3.3 Filter Processor for Cardinality Control

High-cardinality metrics are the primary driver of unexpected costs in Prometheus-compatible backends. A single metric tagged with a unique identifier per request (such as `http_server_request_duration_seconds{path="/users/12345"}`) can generate millions of time series [^129^]. The `filter/drop_noisy` processor prevents these from reaching the backend by matching and dropping them at the collector level.

Beyond the default patterns, review the metrics your application produces after initial deployment. The Java auto-instrumentation agent generates metrics for HTTP requests, database connections, JVM memory, and thread pools. Most are low-cardinality and safe to export. If your application includes custom metrics embedding variable identifiers, add corresponding patterns to the filter configuration [^129^].

### 4.4 docker-compose.yml for Elastic Beanstalk

#### 4.4.1 Complete Docker Compose Structure

The following `docker-compose.yml` uses Docker Compose file format v3.8, which Elastic Beanstalk's "Docker running on 64bit Amazon Linux 2023" platform accepts natively [^30^][^41^].

```yaml
# ---------------------------------------------------------------------------
# docker-compose.yml
# Elastic Beanstalk multi-container deployment
# Java application + OpenTelemetry Collector sidecar
# ---------------------------------------------------------------------------
version: '3.8'

services:
  web:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/myapp:${VERSION:-latest}"
    ports:
      - "80:8080"
    environment:
      - PORT=8080
      - SPRING_PROFILES_ACTIVE=${DEPLOYMENT_ENV:production}
      # OpenTelemetry Java agent configuration
      - JAVA_TOOL_OPTIONS=-javaagent:/app/opentelemetry-javaagent.jar
      - OTEL_SERVICE_NAME=my-java-service
      - OTEL_SERVICE_NAMESPACE=${SERVICE_NAMESPACE:default}
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
      - OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
      - OTEL_METRICS_EXPORTER=otlp
      - OTEL_TRACES_EXPORTER=otlp
      - OTEL_LOGS_EXPORTER=otlp
      - OTEL_RESOURCE_ATTRIBUTES=deployment.environment=${DEPLOYMENT_ENV:production},host.type=elasticbeanstalk
      - OTEL_TRACES_SAMPLER=parentbased_traceidratio
      - OTEL_TRACES_SAMPLER_ARG=0.1
    depends_on:
      otel-collector:
        condition: service_started
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1024M
        reservations:
          cpus: '0.5'
          memory: 512M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s

  otel-collector:
    # Contrib distribution includes Prometheus remote write and SigV4
    image: otel/opentelemetry-collector-contrib:0.96.0
    command: ["--config=/etc/otelcol-contrib/config.yaml"]
    environment:
      - AWS_REGION=${AWS_REGION}
      - DEPLOYMENT_ENV=${DEPLOYMENT_ENV:production}
      - CLUSTER_NAME=${CLUSTER_NAME:eb-cluster}
      - SERVICE_NAMESPACE=${SERVICE_NAMESPACE:default}
      - HOSTNAME=${HOSTNAME}
      - PROMETHEUS_REMOTE_WRITE_ENDPOINT=${PROMETHEUS_REMOTE_WRITE_ENDPOINT}
    volumes:
      # Mount configuration read-only to prevent runtime tampering
      - ./otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro
    # Expose ports only to other containers on the Docker bridge network.
    # Not published to the host or accessible externally.
    expose:
      - "4317"   # OTLP gRPC
      - "4318"   # OTLP HTTP
      - "13133"  # Health check
      - "8888"   # Collector internal metrics
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:13133"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 15s
    deploy:
      resources:
        limits:
          cpus: '0.125'
          memory: 256M
        reservations:
          cpus: '0.0625'
          memory: 128M
    restart: unless-stopped
```

#### 4.4.2 Memory Limits and Instance Sizing

The memory limits in the compose file determine the minimum EC2 instance type for stable operation.

| Container | Memory Limit | CPU Limit | Memory Reservation | CPU Reservation | Role |
|---|---|---|---|---|---|
| `web` (Java app) | 1024 MB | 1.0 vCPU | 512 MB | 0.5 vCPU | Application server with OTEL agent |
| `otel-collector` | 256 MB | 0.125 vCPU | 128 MB | 0.0625 vCPU | Telemetry receiver, processor, exporter |
| **Total per instance** | **1280 MB** | **1.125 vCPU** | **640 MB** | **0.5625 vCPU** | **Minimum required capacity** |

The 1280 MB combined memory limit is the minimum per-instance capacity required. A `t3.small` instance (2 GB memory, 2 vCPU) satisfies this with approximately 720 MB of headroom for the OS, Docker daemon, and EB agent [^115^]. The `t3.medium` (4 GB, 2 vCPU) is recommended for production to provide buffer for JVM garbage collection overhead and traffic spikes. If container limits exceed instance capacity, deployment fails or triggers OOM kills [^115^].

CPU reservations inform Docker scheduling but do not hard-cap usage. The limits are enforced: exceeding 1024 MB terminates the Java container; exceeding 256 MB causes the `memory_limiter` processor to drop data before the hard limit is reached.

#### 4.4.3 Volume Mapping and Read-Only Mounts

The collector configuration file is mounted from the host into the container as a read-only volume (`:ro` suffix). This binds `./otel-collector-config.yaml` (relative to the source bundle root) to `/etc/otelcol-contrib/config.yaml`, the default path for the contrib distribution [^52^]. The read-only flag prevents the collector process from modifying its configuration at runtime, a defense-in-depth measure [^74^].

The configuration file must be included in the Elastic Beanstalk source bundle alongside `docker-compose.yml`. EB extracts both files to the instance's application directory, and Docker Compose resolves the relative path from that directory [^28^]. No volume persistence is required for the collector: the in-memory sending queue is ephemeral by design, and the restart policy ensures recovery after exit.

The `depends_on` directive with `condition: service_started` ensures the collector container has reached the started state before Docker begins starting the application container. While Docker Compose does not natively wait for health checks to pass, this condition guarantees the collector process is running and binding to its OTLP ports, preventing initial telemetry loss during startup [^72^].

For Amazon Managed Prometheus (Chapter 6), set `PROMETHEUS_REMOTE_WRITE_ENDPOINT` to the AMP workspace remote write URL. For self-hosted Prometheus (Chapter 5), point it to the Prometheus server in the same VPC. For Grafana Mimir (Chapter 7), target the Mimir `/api/v1/push` endpoint. All other configuration elements — processors, extensions, and pipeline definitions — require no modification across the three architectures.
