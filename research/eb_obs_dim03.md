# Research Report: OpenTelemetry Collector Sidecar Deployment for Java Applications on AWS Container Platforms

**Date**: 2025  
**Scope**: OpenTelemetry Collector deployment patterns, sidecar configurations, Java auto-instrumentation, AWS ECS/Elastic Beanstalk Docker platforms, Prometheus remote write integration  
**Sources**: opentelemetry.io official docs, AWS Distro for OpenTelemetry docs, OneUptime technical guides, Dash0 guides, AWS blogs, community tutorials  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [OpenTelemetry Collector Architecture for Sidecar Pattern](#2-opentelemetry-collector-architecture-for-sidecar-pattern)
3. [Complete Collector YAML Configuration](#3-complete-collector-yaml-configuration)
4. [Java Application Auto-Instrumentation](#4-java-application-auto-instrumentation)
5. [Sidecar Container Communication](#5-sidecar-container-communication)
6. [Docker Compose / Elastic Beanstalk Multi-Container Configuration](#6-docker-compose--elastic-beanstalk-multi-container-configuration)
7. [Security: TLS, Authentication, Secret Handling](#7-security-tls-authentication-secret-handling)
8. [Resource Limits and Performance](#8-resource-limits-and-performance)
9. [Sidecar vs DaemonSet: Deployment Pattern Comparison](#9-sidecar-vs-daemonset-deployment-pattern-comparison)
10. [AWS Managed Prometheus (AMP) Integration](#10-aws-managed-prometheus-amp-integration)
11. [Citations](#11-citations)

---

## 1. Executive Summary

The OpenTelemetry Collector sidecar pattern is the **standard and recommended approach** for deploying the collector in AWS ECS and Elastic Beanstalk Docker multi-container environments. In this pattern, the collector runs as a secondary container within the same task/pod as the Java application, sharing the network namespace. The application sends telemetry via OTLP to `localhost:4317` (gRPC) or `localhost:4318` (HTTP), and the collector forwards it to backends such as Amazon Managed Prometheus (AMP) via Prometheus Remote Write with SigV4 authentication [^72^][^126^].

For Elastic Beanstalk multi-container Docker platforms, a `docker-compose.yml` defines both the application and collector services. The key insight is that in `awsvpc` networking mode (used by ECS and EB Docker multi-container), all containers in a task share a single elastic network interface (ENI), making `localhost` communication work seamlessly between containers [^127^][^133^].

---

## 2. OpenTelemetry Collector Architecture for Sidecar Pattern

### 2.1 Why Sidecar for AWS ECS/Elastic Beanstalk

AWS ECS does **not** have a DaemonSet concept like Kubernetes. On ECS with Fargate, you cannot run a shared agent on the host at all because there is no host you control. The standard pattern for running the OpenTelemetry Collector on ECS is as a **sidecar**: a second container in the same task definition that runs alongside your application container [^72^].

**Architecture diagram (logical):**

```
+-----------------------------------------------------+
|                    ECS Task / EB Instance            |
|  +------------------+      +----------------------+  |
|  |  Java App        |      |  OTel Collector      |  |
|  |  Container       |----->|  Sidecar Container   |  |
|  |                  |      |                      |  |
|  |  -javaagent:otel |      |  receivers: [otlp] |  |
|  |  OTEL_EXPORTER_|      |  exporters: [prom...|  |
|  |  OTLP_ENDPOINT=  |      |    remotewrite]      |  |
|  |  http://localhost|      |                      |  |
|  |  :4318           |      |  auth: sigv4auth    |  |
|  +------------------+      +----------------------+  |
|           |                        |                |
|           | Shared Network NS      |                |
|           +------------------------+                |
|                      |                               |
+-----------------------------------------------------+
                       |
                       v
          +------------------------+
          |  AWS Managed Prometheus |
          |  (AMP) via Remote Write |
          +------------------------+
```

### 2.2 Key Design Decisions

| Decision | Recommendation | Rationale |
|----------|---------------|-----------|
| Collector marked `essential: false` | **Yes** | If collector crashes, app keeps running. You lose telemetry but not availability [^72^] |
| App `dependsOn` collector | **Optional** | Prevents app from sending telemetry before collector is ready [^72^] |
| Network binding | `127.0.0.1:4317/4318` | Secure: only accessible within the task's network namespace [^74^] |
| Collector image | `otel/opentelemetry-collector-contrib` | Contains Prometheus remote write exporter, SigV4 extension [^134^] |

---

## 3. Complete Collector YAML Configuration

### 3.1 Production-Ready Sidecar Configuration

This configuration receives OTLP from the local Java app, processes with batching and memory limits, and exports to Prometheus Remote Write (compatible with AMP, Grafana Cloud, or self-hosted Prometheus) [^19^][^52^][^126^]:

```yaml
# otel-collector-config.yaml
# Sidecar configuration for AWS ECS / Elastic Beanstalk

extensions:
  # Health check endpoint for container orchestrator
  health_check:
    endpoint: 0.0.0.0:13133

  # SigV4 authentication for AWS Managed Prometheus
  sigv4auth:
    region: "${AWS_REGION}"
    service: "aps"  # Amazon Managed Prometheus service identifier

receivers:
  otlp:
    protocols:
      grpc:
        # Bind to localhost only - secure within task network namespace
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  # Memory limiter prevents OOM during traffic spikes
  memory_limiter:
    check_interval: 1s
    limit_mib: 96          # 75% of 128Mi container limit
    spike_limit_mib: 32

  # Batch metrics for efficient remote write
  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500

  # Add environment/resource attributes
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

  # Filter out high-cardinality/noisy metrics
  filter/drop_noisy:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*\\.user_id"
          - ".*\\.request_id"
          - ".*\\.trace_id"

exporters:
  # Prometheus Remote Write exporter to AMP or other backend
  prometheusremotewrite:
    endpoint: "${AMP_ENDPOINT}"
    auth:
      authenticator: sigv4auth

    # External labels applied to all metrics
    external_labels:
      cluster: "${CLUSTER_NAME}"
      environment: "${DEPLOYMENT_ENV:production}"
      task_arn: "${ECS_TASK_ARN:unknown}"

    # Convert OTel resource attributes to Prometheus labels
    resource_to_telemetry_conversion:
      enabled: true

    # Performance tuning
    timeout: 30s
    max_concurrent_requests: 5
    compression: snappy  # Default: fast, low CPU

    # Retry configuration for transient failures
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

    # Persistent queue for reliability during outages
    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

  # Debug exporter (use sparingly in production)
  debug:
    verbosity: basic

service:
  extensions: [health_check, sigv4auth]

  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheusremotewrite]

    metrics:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop_noisy, resource, batch]
      exporters: [prometheusremotewrite]

    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheusremotewrite]

  telemetry:
    logs:
      level: info
    metrics:
      level: normal
      address: 0.0.0.0:8888
```

### 3.2 Minimal Configuration (Getting Started)

For initial setup and testing, a minimal configuration works [^19^][^52^]:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 512

exporters:
  prometheusremotewrite:
    endpoint: "${AMP_ENDPOINT}"
    auth:
      authenticator: sigv4auth

extensions:
  sigv4auth:
    region: "us-east-1"
    service: "aps"

service:
  extensions: [sigv4auth]
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheusremotewrite]
```

### 3.3 Configuration Component Reference

| Component | Purpose | Key Settings |
|-----------|---------|--------------|
| `otlp` receiver | Receives telemetry from instrumented apps | `grpc:127.0.0.1:4317`, `http:127.0.0.1:4318` [^52^] |
| `batch` processor | Batches telemetry for efficient export | `timeout`, `send_batch_size`, `send_batch_max_size` [^52^] |
| `memory_limiter` | Prevents OOM kills | `limit_mib`, `spike_limit_mib`, `check_interval` [^96^] |
| `resource` processor | Adds metadata attributes | `attributes` list with `upsert`/`insert` actions [^52^] |
| `filter` processor | Drops unwanted telemetry | `match_type: regexp`, `metric_names` patterns [^129^] |
| `prometheusremotewrite` | Exports to Prometheus backends | `endpoint`, `auth`, `external_labels`, `sending_queue` [^19^] |
| `sigv4auth` extension | AWS SigV4 request signing | `region`, `service` (aps/xray/logs) [^126^] |
| `health_check` extension | Container health probe | `endpoint: 0.0.0.0:13133` [^72^] |

---

## 4. Java Application Auto-Instrumentation

### 4.1 Required Environment Variables

The OpenTelemetry Java agent is configured via environment variables (recommended for containerized deployments) or JVM system properties (`-D` flags) [^51^][^53^][^55^]:

```bash
# Required: Enable the Java agent
JAVA_TOOL_OPTIONS="-javaagent:/app/opentelemetry-javaagent.jar"

# Required: Service identification
OTEL_SERVICE_NAME="my-java-service"
OTEL_RESOURCE_ATTRIBUTES="service.namespace=payment,deployment.environment=production,service.version=1.2.3"

# Required: OTLP export endpoint (points to sidecar collector)
OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
# Alternative for gRPC:
# OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4317"
OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"  # or "grpc"

# Optional: Enable/disable specific telemetry types
OTEL_TRACES_EXPORTER="otlp"        # "otlp", "none"
OTEL_METRICS_EXPORTER="otlp"       # "otlp", "none", "prometheus"
OTEL_LOGS_EXPORTER="otlp"          # "otlp", "none"

# Optional: Sampling configuration
OTEL_TRACES_SAMPLER="parentbased_traceidratio"
OTEL_TRACES_SAMPLER_ARG="0.1"      # Sample 10% of traces

# Optional: Disable the agent entirely (emergency kill switch)
OTEL_JAVAAGENT_ENABLED="true"      # Set "false" to disable [^93^]
```

### 4.2 Dockerfile Integration

A production-ready Dockerfile that includes the OpenTelemetry Java agent [^55^]:

```dockerfile
FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

# Download OpenTelemetry Java agent at build time
ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar

# Verify checksum (optional but recommended)
# RUN echo "<expected-sha256>  opentelemetry-javaagent.jar" | sha256sum -c -

# Copy application
COPY target/myapp.jar /app/myapp.jar

# Set OpenTelemetry environment variables
ENV JAVA_TOOL_OPTIONS="-javaagent:/app/opentelemetry-javaagent.jar"
ENV OTEL_SERVICE_NAME="${SERVICE_NAME:-my-java-service}"
ENV OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318"
ENV OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
ENV OTEL_METRICS_EXPORTER="otlp"
ENV OTEL_TRACES_EXPORTER="otlp"
ENV OTEL_LOGS_EXPORTER="otlp"

# Run as non-root for security
USER 1000:1000

EXPOSE 8080
CMD ["java", "-jar", "/app/myapp.jar"]
```

### 4.3 Selective Instrumentation Control

The Java agent instruments hundreds of libraries. For performance optimization or noise reduction, selectively disable instrumentations [^93^][^94^][^95^]:

```bash
# Disable ALL auto-instrumentation (manual spans still work)
OTEL_INSTRUMENTATION_COMMON_DEFAULT_ENABLED="false"

# Then selectively enable needed instrumentations
OTEL_INSTRUMENTATION_SERVLET_ENABLED="true"
OTEL_INSTRUMENTATION_JAXRS_ENABLED="true"
OTEL_INSTRUMENTATION_JDBC_ENABLED="true"

# Or disable specific noisy instrumentations
OTEL_INSTRUMENTATION_REDIS_ENABLED="false"
OTEL_INSTRUMENTATION_LOGBACK_ENABLED="false"
OTEL_INSTRUMENTATION_SPRING_SCHEDULING_ENABLED="false"
```

Configuration file approach for complex scenarios [^94^]:

```properties
# /app/otel-agent.properties
otel.instrumentation.common.default-enabled=false
otel.instrumentation.servlet.enabled=true
otel.instrumentation.jaxrs.enabled=true
otel.instrumentation.jdbc.enabled=true
otel.instrumentation.kafka.enabled=true
otel.instrumentation.redis.enabled=false
otel.instrumentation.logback.enabled=false
```

Applied via: `JAVA_TOOL_OPTIONS="-javaagent:/app/opentelemetry-javaagent.jar -Dotel.javaagent.configuration-file=/app/otel-agent.properties"`

### 4.4 Key Java Agent Environment Variables Summary

| Variable | Purpose | Example |
|----------|---------|---------|
| `JAVA_TOOL_OPTIONS` | JVM args including `-javaagent` | `-javaagent:/app/opentelemetry-javaagent.jar` [^51^] |
| `OTEL_JAVAAGENT_ENABLED` | Emergency kill switch | `true` / `false` [^93^] |
| `OTEL_SERVICE_NAME` | Service identity in traces/metrics | `payment-service` [^55^] |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Collector endpoint | `http://127.0.0.1:4318` [^55^] |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | gRPC or HTTP/protobuf | `http/protobuf` [^51^] |
| `OTEL_RESOURCE_ATTRIBUTES` | Additional resource labels | `service.namespace=prod,cluster=eb-us-east-1` [^55^] |
| `OTEL_TRACES_EXPORTER` | Trace export enable/disable | `otlp` / `none` [^54^] |
| `OTEL_METRICS_EXPORTER` | Metrics export enable/disable | `otlp` / `none` [^54^] |
| `OTEL_LOGS_EXPORTER` | Log export enable/disable | `otlp` / `none` [^54^] |
| `OTEL_INSTRUMENTATION_[NAME]_ENABLED` | Per-library control | `true` / `false` [^95^] |

---

## 5. Sidecar Container Communication

### 5.1 Network Namespace Sharing in awsvpc Mode

In AWS ECS with `awsvpc` networking mode (the default and required mode for Fargate, recommended for EC2), each task gets its own Elastic Network Interface (ENI) with a private IP address. **All containers within the same task share this network namespace** [^127^][^133^].

This means:
- The Java app container can reach the collector sidecar via `localhost:4317` or `127.0.0.1:4318`
- No service discovery, DNS resolution, or port mapping is needed
- Communication stays entirely within the task's network boundary
- The collector's OTLP receiver should bind to `127.0.0.1` (not `0.0.0.0`) for security [^74^]

**ECS Networking Modes Comparison** [^133^]:

| Mode | ENI per Task | Container-to-Container | Port Mapping | Use Case |
|------|-------------|----------------------|------------|----------|
| `awsvpc` | Yes (dedicated) | `localhost` works | Container ports only | **Fargate, secure EC2** |
| `bridge` | No (shared) | Container name/DNS | Host + container ports | Legacy Docker |
| `host` | No (uses host) | Host IP | No mapping needed | No isolation |
| `none` | No | No connectivity | N/A | Isolated tasks |

### 5.2 Elastic Beanstalk Docker Multi-Container Networking

Elastic Beanstalk's Docker multi-container platform uses Docker Compose under the hood. When deployed to EB:
- The platform creates a Docker network for the compose stack
- Containers in the same `docker-compose.yml` can reach each other by **service name**
- Alternatively, use `localhost` if containers share the network namespace (bridge mode default for compose) [^28^][^99^]

**Recommended approach for EB**: Use service name resolution within the compose network:

```yaml
# In docker-compose.yml
services:
  app:
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
```

Or if using `network_mode: host` or explicit localhost binding:

```yaml
services:
  app:
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
    network_mode: "service:otel-collector"  # Share network namespace
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
```

---

## 6. Docker Compose / Elastic Beanstalk Multi-Container Configuration

### 6.1 Complete docker-compose.yml for EB Multi-Container

Elastic Beanstalk's multi-container Docker platform uses `docker-compose.yml` [^28^][^99^]:

```yaml
version: '3.8'

services:
  # Main Java application
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "80:8080"  # EB nginx proxy forwards to port 80
    environment:
      # Application config
      - PORT=8080
      - SPRING_PROFILES_ACTIVE=production
      # OpenTelemetry Java Agent config
      - JAVA_TOOL_OPTIONS=-javaagent:/app/opentelemetry-javaagent.jar
      - OTEL_SERVICE_NAME=payment-service
      - OTEL_SERVICE_NAMESPACE=production
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
      - OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
      - OTEL_METRICS_EXPORTER=otlp
      - OTEL_TRACES_EXPORTER=otlp
      - OTEL_LOGS_EXPORTER=otlp
      - OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production,host.type=elasticbeanstalk
      # Sampling: adjust based on load
      - OTEL_TRACES_SAMPLER=parentbased_traceidratio
      - OTEL_TRACES_SAMPLER_ARG=0.1
    # Share network namespace with collector sidecar
    network_mode: "service:otel-collector"
    depends_on:
      - otel-collector
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
    # Resource limits for the main app
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 1G

  # OpenTelemetry Collector sidecar
  otel-collector:
    image: public.ecr.aws/aws-observability/aws-otel-collector:v0.42.0
    # Or use upstream: otel/opentelemetry-collector-contrib:0.95.0
    command: ["--config=/etc/otel/config.yaml"]
    environment:
      - AWS_REGION=us-east-1
      - DEPLOYMENT_ENV=production
      - CLUSTER_NAME=eb-payment-cluster
      - SERVICE_NAMESPACE=production
    volumes:
      - ./otel-collector-config.yaml:/etc/otel/config.yaml:ro
    # OTLP receiver ports (internal to task only)
    expose:
      - "4317"  # OTLP gRPC
      - "4318"  # OTLP HTTP
      - "13133" # Health check
      - "8888"  # Internal metrics
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:13133"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 10s
    # Collector is NOT essential - app continues if collector fails
    deploy:
      resources:
        limits:
          cpus: '0.25'
          memory: 256M
        reservations:
          cpus: '0.125'
          memory: 128M
    restart: unless-stopped

  # Optional: AWS X-Ray Daemon (alternative to collector traces export)
  # xray-daemon:
  #   image: amazon/aws-xray-daemon
  #   ports:
  #     - "2000:2000/udp"
```

### 6.2 Key docker-compose.yml Design Points

| Element | Value | Reason |
|---------|-------|--------|
| `network_mode: "service:otel-collector"` | App shares collector's network namespace | Enables `localhost:4318` communication |
| `depends_on` | App waits for collector | Prevents early telemetry loss during startup |
| `expose` (not `ports`) for collector | Ports not published to host | Security: collector only accessible within task |
| `ports` for app | `80:8080` | EB nginx reverse proxy requirement |
| `restart: unless-stopped` on collector | Auto-restart on failure | Self-healing for non-essential sidecar |
| No `ports` mapping for OTLP | Internal only | Prevents external telemetry injection |

### 6.3 EB Environment Configuration (.ebextensions)

Additional Elastic Beanstalk configuration [^28^]:

```yaml
# .ebextensions/01-otel.config
option_settings:
  aws:elasticbeanstalk:application:environment:
    DEPLOYMENT_ENV: production
    AWS_REGION: us-east-1
    
  aws:elasticbeanstalk:environment:proxy:
    ProxyServer: nginx
    
  aws:elasticbeanstalk:healthreporting:system:
    SystemType: enhanced
    
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 6
```

---

## 7. Security: TLS, Authentication, Secret Handling

### 7.1 TLS for OTLP Receiver (Server-Side)

In a sidecar deployment where both containers share a network namespace, **TLS is optional for the internal OTLP communication** because traffic never leaves the task boundary. However, for defense-in-depth or compliance requirements, TLS can be enabled [^52^][^71^][^74^]:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
        tls:
          cert_file: /etc/certs/server.crt
          key_file: /etc/certs/server.key
          min_version: "1.2"
          client_ca_file: /etc/certs/ca.crt  # For mTLS
          client_auth_type: RequireAndVerifyClientCert
      http:
        endpoint: 127.0.0.1:4318
        tls:
          cert_file: /etc/certs/server.crt
          key_file: /etc/certs/server.key
```

**Practical recommendation for sidecars**: Skip TLS on the internal OTLP receiver; rely on localhost binding for security. Apply TLS only on the exporter side for outbound connections.

### 7.2 TLS for Prometheus Remote Write Exporter (Client-Side)

Always use TLS when exporting to remote endpoints [^71^]:

```yaml
exporters:
  prometheusremotewrite:
    endpoint: https://aps-workspaces.us-west-2.amazonaws.com/workspaces/ws-xxxxx/api/v1/remote_write
    tls:
      ca_file: /etc/certs/ca.crt           # Verify server cert
      cert_file: /etc/certs/client.crt     # For mTLS (if required)
      key_file: /etc/certs/client.key
      insecure: false                      # NEVER true in production
      insecure_skip_verify: false          # NEVER true in production
      min_version: "1.2"
```

### 7.3 Authentication for AWS Managed Prometheus

AWS Managed Prometheus requires **SigV4 signed requests**. Use the `sigv4auth` extension [^126^][^130^]:

```yaml
extensions:
  sigv4auth:
    region: "us-west-2"
    service: "aps"  # Service identifier for AMP
    # No explicit credentials - uses default credential chain:
    # 1. Environment variables (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY)
    # 2. Shared credentials file (~/.aws/credentials)
    # 3. EC2 instance metadata (IAM role attached to EB/EC2 instance)
    # 4. ECS task role (IAM role attached to ECS task)

exporters:
  prometheusremotewrite:
    endpoint: "https://aps-workspaces.us-west-2.amazonaws.com/workspaces/ws-xxxxx/api/v1/remote_write"
    auth:
      authenticator: sigv4auth
```

**IAM Policy for AMP Remote Write** [^126^]:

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
      "Resource": "arn:aws:aps:us-west-2:123456789012:workspace/ws-xxxxx"
    }
  ]
}
```

### 7.4 Secret Management Best Practices

**Never hardcode secrets in configuration files** [^74^][^129^][^131^]:

| Secret Type | Recommended Handling |
|-------------|---------------------|
| API tokens / bearer tokens | Environment variables injected by platform [^74^] |
| TLS certificates | Mount from encrypted storage (AWS Secrets Manager, Parameter Store) |
| AWS credentials | IAM roles attached to EB instance profile or ECS task role [^126^] |
| Collector config | SSM Parameter Store, mounted as file or env var [^72^] |

**Environment variable expansion in collector config** [^52^]:

```yaml
exporters:
  prometheusremotewrite:
    endpoint: "${AMP_ENDPOINT}"                    # From env var
    headers:
      authorization: "Bearer ${PROMETHEUS_TOKEN}"   # From env var
```

**Elastic Beanstalk secret handling**:
- Use `aws:elasticbeanstalk:application:environment` namespace for non-sensitive env vars
- For sensitive values, use AWS Systems Manager Parameter Store with `aws:elasticbeanstalk:application:environment:property_name: arn:aws:ssm:...`
- Or mount secrets via `.ebextensions` files that pull from Parameter Store

### 7.5 Security Best Practices Checklist

- [ ] Bind OTLP receiver to `127.0.0.1` (not `0.0.0.0`) in sidecar deployments [^74^]
- [ ] Set `insecure: false` on all exporters in production [^71^]
- [ ] Use IAM roles (not static credentials) for AWS authentication [^126^]
- [ ] Run collector container as non-root user [^128^]
- [ ] Use minimal collector image (distroless or `aws-otel-collector`) [^128^]
- [ ] Enable `memory_limiter` processor to prevent DoS via memory exhaustion [^129^]
- [ ] Filter high-cardinality metrics to prevent metric explosion [^129^]
- [ ] Restrict collector components to only those needed (attack surface minimization) [^129^]
- [ ] Enable health checks for container orchestrator visibility [^72^]
- [ ] Use `read_only: true` on mounted volumes where possible

---

## 8. Resource Limits and Performance

### 8.1 Sidecar Resource Sizing Guidelines

Resource allocation depends on telemetry volume. These are starting recommendations [^72^][^96^]:

| Telemetry Volume | CPU (vCPU) | Memory | Use Case |
|-----------------|------------|--------|----------|
| Low (< 100 spans/sec) | 0.0625 (64 units) | 128 MB | Small microservices |
| Medium (100-1000 spans/sec) | 0.125 (128 units) | 256 MB | Standard web APIs |
| High (1000+ spans/sec) | 0.25 (256 units) | 512 MB | High-throughput services |
| Very High (10k+ spans/sec) | 0.5+ (512+ units) | 1 GB+ | Message processors, batch jobs |

### 8.2 Memory Limiter Sizing Rule

Configure the `memory_limiter` processor to approximately **75% of the container's memory limit** [^96^]:

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 96      # 75% of 128Mi container limit
    spike_limit_mib: 32
```

| Container Memory Limit | `limit_mib` | `spike_limit_mib` |
|----------------------|-------------|-------------------|
| 128 MB | 96 | 32 |
| 256 MB | 192 | 64 |
| 512 MB | 384 | 128 |
| 1 GB | 768 | 256 |

### 8.3 Batch Processor Tuning

```yaml
processors:
  batch:
    timeout: 10s              # Wait up to 10s to fill a batch
    send_batch_size: 1000     # Send when 1000 items accumulated
    send_batch_max_size: 1500 # Hard cap on batch size
```

| Metric | Recommendation |
|--------|---------------|
| `timeout` | 5-30s. Lower = more responsive, higher = more efficient [^19^] |
| `send_batch_size` | 500-1000 for typical workloads [^19^] |
| `send_batch_max_size` | 1.5x send_batch_size to prevent oversized batches |

### 8.4 Queue and Retry Configuration

For resilience during backend outages [^19^]:

```yaml
exporters:
  prometheusremotewrite:
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s  # 5 minutes
    sending_queue:
      enabled: true
      num_consumers: 5        # Parallel export workers
      queue_size: 1000        # Buffer batches during outages
```

**Queue sizing formula**: If you send 1,000 metrics/sec and want to survive a 5-minute outage:
- 1,000 metrics/sec x 300 seconds = 300,000 metrics
- Set `queue_size` to at least 300,000 (or use persistent storage) [^19^]

### 8.5 Monitoring Collector Health

Key internal metrics to monitor [^19^]:

```promql
# Successful exports
rate(otelcol_exporter_sent_metric_points_total[5m])

# Failed exports (alert if > 0)
rate(otelcol_exporter_send_failed_metric_points_total[5m])

# Queue depth (alert if > 80% capacity)
otelcol_exporter_queue_size / otelcol_exporter_queue_capacity

# Export latency P99
histogram_quantile(0.99, rate(otelcol_exporter_send_latency_bucket[5m]))
```

---

## 9. Sidecar vs DaemonSet: Deployment Pattern Comparison

### 9.1 Applicability by Platform

| Platform | Sidecar | DaemonSet | Recommendation |
|----------|---------|-----------|---------------|
| ECS Fargate | **Only option** | Not possible | Sidecar required [^72^] |
| ECS EC2 | Supported | Supported (DAEMON service) | Sidecar for simplicity; Daemon for efficiency |
| EKS Kubernetes | Supported | Supported (DaemonSet) | DaemonSet preferred for node-level metrics; sidecar for app-specific isolation |
| Elastic Beanstalk | **Only option** (Docker multi-container) | Not available | Sidecar via docker-compose.yml |

### 9.2 Sidecar Pros and Cons

**Advantages** [^72^][^96^]:
- Each service gets **isolated collector configuration**
- No cross-service telemetry interference or head-of-line blocking
- Works on Fargate (no host access required)
- Simple networking (`localhost` only)
- Independent scaling per service
- No need for service discovery

**Disadvantages** [^72^]:
- **Extra CPU/memory overhead** per task (128MB + 0.25 vCPU typical)
- More collector instances to manage and update
- Potentially higher cost at scale
- Configuration duplication across services

### 9.3 DaemonSet (or ECS Daemon Service) Pros and Cons

**Advantages**:
- Single collector per host: **better resource efficiency**
- Centralized configuration management
- Reduced total memory footprint
- Easier to upgrade (one deployment per host)

**Disadvantages**:
- Only works on EC2 (not Fargate)
- Requires host-level networking or service discovery
- Apps must send to host IP (not `localhost`)
- Single collector failure affects all apps on the host
- Potential head-of-line blocking between services

### 9.4 Elastic Beanstalk Specific Consideration

Elastic Beanstalk Docker multi-container platform **does not support DaemonSet-like deployments**. Each EB instance runs an independent Docker Compose stack. Therefore, the **sidecar pattern is the only viable option** for running the OpenTelemetry Collector alongside Java applications on EB [^28^][^99^].

To share a collector across multiple apps on the same EB instance, you would need to:
1. Run collector as a separate service within the same `docker-compose.yml`
2. Configure all app containers to send to the collector service name
3. This is still "sidecar-like" but with multiple consumers

---

## 10. AWS Managed Prometheus (AMP) Integration

### 10.1 AMP Workspace Endpoint Format

```
https://aps-workspaces.<REGION>.amazonaws.com/workspaces/<WORKSPACE_ID>/api/v1/remote_write
```

Example: `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-abc123def456/api/v1/remote_write` [^126^]

### 10.2 Complete AMP-Ready Configuration

```yaml
extensions:
  sigv4auth:
    region: "${AWS_REGION}"
    service: "aps"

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

  resourcedetection:
    detectors: [env, ec2, ecs, system]
    timeout: 5s
    override: false

  resource:
    attributes:
      - key: aws.region
        value: "${AWS_REGION}"
        action: upsert
      - key: deployment.environment
        value: "${DEPLOYMENT_ENV}"
        action: upsert

  batch:
    timeout: 30s
    send_batch_size: 1024

exporters:
  prometheusremotewrite:
    endpoint: "${AMP_ENDPOINT}"
    auth:
      authenticator: sigv4auth
    external_labels:
      cluster: "${CLUSTER_NAME}"
      environment: "${DEPLOYMENT_ENV}"
    resource_to_telemetry_conversion:
      enabled: true
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

service:
  extensions: [sigv4auth, health_check]
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resourcedetection, resource, batch]
      exporters: [prometheusremotewrite]
```

### 10.3 Migration from AWS PRW Exporter to SigV4 Extension

AWS Distro for OpenTelemetry has **deprecated** the `awsprometheusremotewrite` exporter in favor of the standard `prometheusremotewrite` exporter plus the `sigv4auth` extension [^130^]:

**Old (deprecated)**:
```yaml
exporters:
  awsprometheusremotewrite:
    endpoint: "..."
    aws_auth:
      region: "us-west-2"
```

**New (recommended)**:
```yaml
extensions:
  sigv4auth:
    region: "us-west-2"

exporters:
  prometheusremotewrite:
    endpoint: "..."
    auth:
      authenticator: sigv4auth

service:
  extensions: [sigv4auth]
```

### 10.4 Required IAM Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "aps:RemoteWrite",
        "aps:QueryMetrics",
        "aps:GetSeries",
        "aps:GetLabels",
        "aps:GetMetricMetadata"
      ],
      "Resource": "*"
    }
  ]
}
```

For Elastic Beanstalk, attach this policy to the **EC2 instance profile** IAM role that EB uses. For ECS, attach to the **task role**.

---

## 11. Citations

[^19^]: OneUptime, "How to Configure the Prometheus Remote Write Exporter," 2026-02-06. Comprehensive guide on PRW exporter configuration, authentication patterns, AWS AMP integration, retry/queue settings, and production-ready YAML. https://oneuptime.com/blog/post/2026-02-06-prometheus-remote-write-exporter-opentelemetry-collector/view

[^28^]: OneUptime, "How to Deploy a Docker App with Elastic Beanstalk," 2026-02-12. Guide covering single-container and multi-container EB deployments with docker-compose.yml, environment configuration, and persistent storage. https://oneuptime.com/blog/post/2026-02-12-deploy-docker-app-with-elastic-beanstalk/view

[^49^]: Coralogix, "Java OpenTelemetry Instrumentation," 2026-04-18. Java agent installation, environment variable configuration, and JVM options. https://coralogix.com/docs/opentelemetry/instrumentation-options/java-opentelemetry-instrumentation/

[^50^]: Dynatrace, "Configure the OpenTelemetry Collector," 2026-04-16. Basic collector configuration example with OTLP receiver, processor, and exporter structure. https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector/configuration

[^51^]: OpenTelemetry GitHub, "opentelemetry-java-instrumentation," 2026-04-21. Official Java auto-instrumentation repository. Getting started, agent download, default endpoint configuration. https://github.com/open-telemetry/opentelemetry-java-instrumentation

[^52^]: OpenTelemetry.io, "Collector Configuration," 2026-04-14. **Official documentation**. Configuration structure, receivers, processors, exporters, service section, TLS configuration, authentication, embedding configs. https://opentelemetry.io/docs/collector/configuration/

[^53^]: Dash0, "Configuring OpenTelemetry with Environment Variables," 2026-03-24. Core environment variables including OTEL_SDK_DISABLED kill switch. https://www.dash0.com/guides/opentelemetry-environment-variables

[^54^]: Sumo Logic, "Java OpenTelemetry Auto-Instrumentation," 2026-03-04. Agent setup, OTLP endpoint configuration with port specification. https://www.sumologic.com/help/docs/apm/traces/get-started-transaction-tracing/opentelemetry-instrumentation/java/

[^55^]: OneUptime, "How to Use OpenTelemetry Auto-Instrumentation," 2026-02-02. Java agent approach, environment variable configuration, Spring Boot setup, Dockerfile example. https://oneuptime.com/blog/post/2026-02-02-opentelemetry-auto-instrumentation/view

[^71^]: OneUptime, "How to Configure TLS Encryption for the OpenTelemetry Collector," 2026-02-06. TLS configuration for receivers (server-side) and exporters (client-side), mTLS, certificate generation, Kubernetes deployment with TLS. https://oneuptime.com/blog/post/2026-02-06-configure-tls-encryption-opentelemetry-collector/view

[^72^]: OneUptime, "How to Configure OpenTelemetry for AWS ECS with Sidecar Collector," 2026-02-06. ECS sidecar architecture, task definition guidance, Fargate vs EC2 differences, resource sizing table, health check extension. https://oneuptime.com/blog/post/2026-02-06-opentelemetry-aws-ecs-sidecar-collector/view

[^73^]: OpenTelemetry.io, "Important Components for Kubernetes," 2026-02-13. **Official documentation**. Deployment pattern compatibility matrix (DaemonSet, Deployment, Sidecar) for various receivers. https://opentelemetry.io/docs/platforms/kubernetes/collector/components/

[^74^]: OpenTelemetry.io, "Collector configuration best practices," 2025-12-13. **Official documentation**. Security best practices: localhost binding, minimizing components, resource safeguards, filtering. https://opentelemetry.io/docs/security/config-best-practices/

[^92^]: FlightControl, "Using Sidecar Containers," 2026-03-11. Sidecar container properties including essential flag, networking, CPU/memory allotment. https://www.flightcontrol.dev/docs/guides/advanced/sidecar-containers

[^93^]: OpenTelemetry.io, "Suppressing specific instrumentation," 2026-02-21. **Official documentation**. `OTEL_JAVAAGENT_ENABLED`, selective instrumentation enable/disable, allowlist/blocklist approaches. https://opentelemetry.io/docs/zero-code/java/agent/disable/

[^94^]: OneUptime, "How to Disable Unnecessary Auto-Instrumentation Libraries," 2026-02-06. System properties and configuration file approaches for Java agent suppression. https://oneuptime.com/blog/post/2026-02-06-disable-unnecessary-auto-instrumentation-reduce-noise/view

[^95^]: OneUptime, "How to Suppress Specific Instrumentations in the OpenTelemetry Java Agent," 2026-02-06. Instrumentation names, Tomcat/WildFly/Liberty configuration, Docker/Kubernetes setup, performance strategies. https://oneuptime.com/blog/post/2026-02-06-suppress-instrumentations-opentelemetry-java-agent/view

[^96^]: OneUptime, "How to Deploy the OpenTelemetry Collector as a Sidecar in Kubernetes," 2026-02-06. Sidecar ConfigMap, Deployment spec, resource management, memory limiter sizing, init container pattern. https://oneuptime.com/blog/post/2026-02-06-deploy-opentelemetry-collector-sidecar-kubernetes/view

[^97^]: Dash0, "OpenTelemetry Autoinstrumentation in Java," 2025-07-03. Framework compatibility notes: Spring Boot, Quarkus, Micronaut. https://www.dash0.com/guides/opentelemetry-autoinstrumentation-in-java

[^98^]: Stack Overflow, "Setting up Dockerrun.aws.json in Elastic Beanstalk for multi-container." Discussion of multi-container EB configuration. https://stackoverflow.com/questions/62867777/setting-up-dockerrun-aws-json-in-elastic-beanstalk-environment-for-multi-contain

[^99^]: Medium, "AWS Elastic Beanstalk Multi-Container Docker Example," 2024-12-27. Step-by-step EB multi-container setup with Node.js and Redis. https://medium.com/@aleksej.gudkov/aws-elastic-beanstalk-multi-container-docker-example-a-step-by-step-guide-4d0a29dd08b7

[^100^]: Last9, "OpenTelemetry Collector with Docker: A Detailed Guide," 2025-01-24. Docker Compose multi-container setup, environment variable substitution, security best practices. https://last9.io/blog/opentelemetry-collector-with-docker/

[^126^]: OneUptime, "How to Configure SigV4 Auth Extension for AWS in the OpenTelemetry Collector," 2026-02-06. SigV4 extension architecture, credential chains, AMP configuration, multi-service setup, EKS IRSA deployment. https://oneuptime.com/blog/post/2026-02-06-sigv4-auth-extension-aws-opentelemetry-collector/view

[^127^]: OneUptime, "How to Configure ECS Task Networking (awsvpc Mode)," 2026-02-12. ECS networking modes, awsvpc ENI behavior, container communication patterns. https://oneuptime.com/blog/post/2026-02-12-ecs-task-networking-awsvpc-mode/view

[^128^]: Medium, "Security and best practices on making container images," 2025-04-09. Distroless images, non-root users, least privilege, image scanning. https://medium.com/@rodolphototti/security-and-best-practices-on-making-container-images-8ee8fdee1cc2

[^129^]: OpenTelemetry.io, "Collector configuration best practices" (duplicate of [^74^]), 2025-12-13. Resource safeguards, filtering, batching, queue sizing. https://opentelemetry.io/docs/security/config-best-practices/

[^130^]: AWS Distro for OpenTelemetry, "Adding the Sigv4 Extension," official documentation. Migration from awsprometheusremotewrite to prometheusremotewrite + sigv4auth. https://aws-otel.github.io/docs/sigv4

[^131^]: OpenTelemetry.io, "Collector hosting best practices," 2024-11-02. **Official documentation**. Secure storage, least privilege, access control, resource monitoring, scaling. https://opentelemetry.io/docs/security/hosting-best-practices/

[^132^]: Medium, "Observability 2.0 with AWS OpenTelemetry Collector," 2025-03-03. AWS OTel Collector architecture, multi-pipeline configuration (logs to CloudWatch, traces to X-Ray, metrics to AMP). https://medium.com/h7w/observability-2-0-with-aws-opentelemetry-collector-7fef0e0e2c1c

[^133^]: Dev.to, "ECS Networking - (awsvpc, bridge, host, none)," 2022-05-09. Detailed comparison of ECS networking modes with behavior explanation. https://dev.to/aws-builders/ecs-networking-awsvpc-bridge-host-none-4bg9

[^134^]: SebLab, "Use OpenTelemetry Collector to send metrics to Amazon Managed service for Prometheus," 2021-04-26. AMP Terraform setup, IAM policies, otel-collector-contrib image rationale. https://blog.seblab.be/posts/use-opentelemetry-collector-to-send-metrics-to-amp/

---

*End of Research Report*
