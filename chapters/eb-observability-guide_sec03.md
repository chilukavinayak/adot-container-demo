## 3. Java Application with OpenTelemetry Instrumentation

This chapter builds the application component that the observability pipeline will serve. The goal is a minimal Spring Boot 3.x application that emits JVM metrics (memory, garbage collection, thread state) and custom business metrics (request counters, duration histograms, active-request gauges) over the OpenTelemetry Protocol (OTLP) — without requiring any code changes for instrumentation. The mechanism is the OpenTelemetry Java agent, a JVM `-javaagent` that auto-instruments more than 150 frameworks and libraries at class-load time [^51^][^180^].

The application is designed to be the consistent workload across all three backend architectures presented in Chapters 5–7. It sends metrics via OTLP/HTTP to `localhost:4318`, where the OpenTelemetry Collector sidecar (Chapter 4) receives them. The sidecar and the application share a network namespace on the Elastic Beanstalk instance, so `localhost` resolves correctly within the same Docker Compose stack [^72^][^133^].

### 3.1 Spring Boot Sample Application

#### 3.1.1 Project Skeleton and Dependencies

The sample application uses **Spring Boot 3.4.x**, **Spring Web** for the REST endpoint, **Spring Boot Actuator** for health checks, and **Micrometer** with the OTLP registry for custom business metrics. Micrometer remains the default metrics facade in Spring Boot 3; by adding the `micrometer-registry-otlp` dependency, Micrometer metrics are serialized to OTLP format and forwarded through the Java agent to the collector [^177^][^178^]. This avoids a direct dependency on the OpenTelemetry metrics API while still producing fully compliant OTLP output.

Create a new Spring Boot project (via [start.spring.io](https://start.spring.io) or your build tool) and use the following `pom.xml`. The key dependencies are `spring-boot-starter-web`, `spring-boot-starter-actuator`, `micrometer-registry-otlp`, and the `opentelemetry-javaagent` which is downloaded at container build time rather than declared as a Maven dependency.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.1</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>metrics-demo</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>17</java.version>
        <!-- Pin Micrometer to the version managed by Spring Boot parent -->
        <micrometer.version>1.14.2</micrometer.version>
    </properties>

    <dependencies>
        <!-- HTTP endpoint support -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Health checks and info endpoints for EB health reporting -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- Micrometer OTLP registry: converts Micrometer metrics to OTLP format -->
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-otlp</artifactId>
        </dependency>

        <!-- Bridge Micrometer observations to OpenTelemetry traces (optional but recommended) -->
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-tracing-bridge-otel</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <layers>
                        <enabled>true</enabled>
                    </layers>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

The `micrometer-registry-otlp` artifact (version 1.14.2, managed by Spring Boot 3.4.x) registers an `OtlpMeterRegistry` bean automatically when it is present on the classpath. This registry pushes metrics in OTLP format to the endpoint configured via the agent's environment variables [^178^][^179^]. The `micrometer-tracing-bridge-otel` dependency aligns Micrometer trace IDs with OpenTelemetry span context, so that logs, traces, and metrics share the same correlation fields. The Spring Boot Maven plugin is configured with `<layers><enabled>true</enabled></layers>` to support Docker layer caching; the plugin separates application classes, snapshot dependencies, and external dependencies into distinct layers, which reduces image rebuild times during iterative development.

#### 3.1.2 REST Controller with Business Metrics

The application exposes a single endpoint `/api/metrics-demo` that generates three categories of custom metrics using Micrometer's `MeterRegistry`: a counter (`demo.requests.total`) that increments on every request, a timer (`demo.request.duration`) that records elapsed time in milliseconds, and a gauge (`demo.requests.active`) that tracks the number of concurrent in-flight requests. Micrometer instruments these as an `OTelCounter`, `OTelTimer`, and `OTelGauge` respectively because the OTLP registry is active on the classpath [^177^].

Create `src/main/java/com/example/metricsdemo/MetricsDemoController.java`:

```java
package com.example.metricsdemo;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.Gauge;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Duration;
import java.util.concurrent.atomic.AtomicInteger;

@RestController
@RequestMapping("/api/metrics-demo")
public class MetricsDemoController {

    private final Counter requestCounter;
    private final Timer requestTimer;
    private final AtomicInteger activeRequests = new AtomicInteger(0);

    public MetricsDemoController(MeterRegistry meterRegistry) {
        this.requestCounter = Counter.builder("demo.requests.total")
                .description("Total number of requests to the demo endpoint")
                .register(meterRegistry);

        this.requestTimer = Timer.builder("demo.request.duration")
                .description("Request processing time in milliseconds")
                .publishPercentiles(0.50, 0.90, 0.99)
                .register(meterRegistry);

        Gauge.builder("demo.requests.active", activeRequests, AtomicInteger::get)
                .description("Number of currently active (in-flight) requests")
                .register(meterRegistry);
    }

    @GetMapping
    public ResponseEntity<String> getDemo() {
        activeRequests.incrementAndGet();
        long start = System.nanoTime();
        try {
            // Simulate variable processing time (1–50 ms)
            long delayMs = 1 + (long) (Math.random() * 49);
            Thread.sleep(delayMs);

            requestCounter.increment();
            return ResponseEntity.ok("metric-demo-ok");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return ResponseEntity.status(500).body("interrupted");
        } finally {
            long elapsedNanos = System.nanoTime() - start;
            requestTimer.record(Duration.ofNanos(elapsedNanos));
            activeRequests.decrementAndGet();
        }
    }
}
```

The `Counter` metric (`demo.requests.total`) is monotonic — it only increases and is ideal for calculating request rates in PromQL with `rate(demo_requests_total[5m])`. The `Timer` (`demo.request.duration`) produces multiple OTLP metric streams: a count of observations, a sum of durations, and a histogram bucketed at Micrometer's `sla` boundaries plus the user-supplied percentiles (50th, 90th, 99th). The `Gauge` (`demo.requests.active`) uses an `AtomicInteger` as its state holder so that Micrometer can query the current value on each OTLP export cycle. These three metric types — counter, histogram/timer, and gauge — cover the majority of production observability needs for HTTP services.

In addition to these custom metrics, the OpenTelemetry Java agent automatically captures JVM memory pools (`jvm.memory.used`, `jvm.memory.committed`, `jvm.memory.limit`), garbage collection pauses (`jvm.gc.duration`), thread states (`jvm.thread.count`), class loading, and CPU utilization. The agent also instruments the Tomcat servlet container that Spring Boot embeds, producing `http.server.active_requests`, `http.server.request.duration`, and `http.server.requests` metrics with labels for HTTP method, route, and status code [^180^][^182^]. No annotations or explicit instrumentation code is required for any of these JVM and HTTP metrics.

#### 3.1.3 Dockerfile for Containerized Deployment

The Dockerfile follows a **multi-stage build** pattern: the first stage compiles the application with Maven and Eclipse Temurin JDK 17, and the second stage assembles the runtime image using only the JRE (not the full JDK), which reduces the final image size by approximately 200 MB. The base image is `eclipse-temurin:17-jre-jammy`, a long-term support (LTS) build of OpenJDK 17 from the Eclipse Adoptium project. Jammy refers to Ubuntu 22.04 LTS, which receives security updates until 2027. The JVM flags are tuned for containerized environments where cgroup memory limits are enforced by Elastic Beanstalk [^55^][^185^].

```dockerfile
# Stage 1: Build
FROM eclipse-temurin:17-jdk-jammy AS builder
WORKDIR /app

# Copy Maven wrapper and POM first for layer caching
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline -B

# Copy source and build
COPY src ./src
RUN ./mvnw package -DskipTests -B

# Download the OpenTelemetry Java agent (pinned version for reproducibility)
ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.11.0/opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-jammy
WORKDIR /app

# Create a non-root user (UID 1000) for security isolation
RUN groupadd --system appgroup && useradd --system --gid appgroup --uid 1000 appuser

# Copy the built JAR and the OTEL agent from the builder stage
COPY --from=builder /app/target/metrics-demo-*.jar /app/app.jar
COPY --from=builder /app/opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar

# JVM tuning for containers — see Section 3.2.4 for detailed explanations
ENV JAVA_TOOL_OPTIONS="-javaagent:/app/opentelemetry-javaagent.jar \
  -XX:+UseContainerSupport \
  -XX:MaxRAMPercentage=75.0 \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=200 \
  -Djava.security.egd=file:/dev/./urandom"

# OpenTelemetry environment variables — see Section 3.2
ENV OTEL_SERVICE_NAME="metrics-demo"
ENV OTEL_EXPORTER_OTLP_ENDPOINT="http://otel-collector:4318"
ENV OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
ENV OTEL_METRICS_EXPORTER="otlp"
ENV OTEL_TRACES_EXPORTER="otlp"
ENV OTEL_LOGS_EXPORTER="otlp"
ENV OTEL_RESOURCE_ATTRIBUTES="deployment.environment=production,host.type=elasticbeanstalk"

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

The `JAVA_TOOL_OPTIONS` environment variable is the mechanism that loads the OpenTelemetry Java agent without modifying the `java -jar` command. The JVM processes this variable before parsing command-line flags, so the agent attaches early enough to instrument class-loaders for the Spring Boot embedded Tomcat server [^51^][^55^]. The agent JAR is copied into `/app/` in the builder stage and transferred to the runtime stage; pinning the version to `v2.11.0` (replace with the latest stable release from the [GitHub releases page](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases)) ensures reproducible builds rather than using the mutable `latest` tag [^180^].

Running as `USER appuser` (UID 1000, GID 1000) follows the principle of least privilege: if the application process is compromised, the attacker gains only the permissions of the `appuser` account, which has no shell, no home directory, and no sudo access [^128^]. The `chown -R appuser:appgroup /app` step ensures that the non-root user can read the JAR files and write to any directories the application requires at runtime.

### 3.2 OpenTelemetry Java Agent Configuration

#### 3.2.1 Agent Download and Placement

The OpenTelemetry Java agent (`opentelemetry-javaagent.jar`) is a single self-contained JAR that contains the OpenTelemetry SDK plus bytecode instrumentation for more than 150 libraries including Spring Web, Tomcat, JDBC, Kafka, Redis, and gRPC [^51^][^180^]. When loaded via `-javaagent`, it uses the JVM's `Instrumentation` API to register class-file transformers that wrap method entry and exit points with telemetry collection code. This is a pure runtime mechanism — the application's source code and compiled bytecode remain unchanged.

The Dockerfile downloads the agent at build time with an `ADD` instruction pointing to the GitHub release artifact. For environments where external downloads at build time are prohibited (for example, air-gapped networks or hardened CI pipelines), download the agent separately, verify its SHA-256 checksum against the published value in the release notes, and copy it into the build context:

```bash
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.11.0/opentelemetry-javaagent.jar
# Verify checksum — replace with the actual value from the release page
echo "a1b2c3d4...  opentelemetry-javaagent.jar" | sha256sum -c -
```

Then replace the `ADD` instruction in the Dockerfile with `COPY opentelemetry-javaagent.jar /app/opentelemetry-javaagent.jar`.

#### 3.2.2 Required Environment Variables

The Java agent reads its configuration from a hierarchy: JVM system properties (`-Dotel.*`) override environment variables, which override the default values. For containerized deployments, environment variables are preferred because they can be changed at runtime without rebuilding the image [^53^][^55^].

| Variable | Value | Purpose |
|---|---|---|
| `JAVA_TOOL_OPTIONS` | `-javaagent:/app/opentelemetry-javaagent.jar …` | Loads the agent and sets JVM flags [^51^] |
| `OTEL_SERVICE_NAME` | `metrics-demo` | Sets `service.name` resource attribute; appears as the job label in Prometheus [^55^] |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://otel-collector:4318` | Target URL for OTLP/HTTP; `otel-collector` resolves via Docker Compose service name [^55^] |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | Uses HTTP with Protocol Buffers instead of gRPC; HTTP is more proxy-friendly [^51^] |
| `OTEL_METRICS_EXPORTER` | `otlp` | Enables metric export (set to `logging` for local testing) [^54^] |
| `OTEL_TRACES_EXPORTER` | `otlp` | Enables trace export (set to `none` if only metrics are needed) [^54^] |
| `OTEL_LOGS_EXPORTER` | `otlp` | Enables log export via OTLP (set to `none` to reduce overhead) [^54^] |

The `OTEL_EXPORTER_OTLP_ENDPOINT` value uses the service name `otel-collector` rather than `127.0.0.1` because Elastic Beanstalk's Docker Compose platform creates a bridge network where containers resolve each other by service name [^28^][^99^]. When the collector sidecar container is named `otel-collector` in `docker-compose.yml`, the Java application container can reach it at `http://otel-collector:4318`. If `network_mode: "service:otel-collector"` is used (sharing the collector's network namespace), this can be changed to `http://127.0.0.1:4318` — Chapter 4 provides the complete `docker-compose.yml` with both patterns explained.

#### 3.2.3 Optional Resource Attributes

The `OTEL_RESOURCE_ATTRIBUTES` variable supplies key-value pairs that become labels on every metric the agent emits. These attributes are essential for routing queries in Grafana and for distinguishing metrics from different deployments:

| Attribute | Example Value | Purpose |
|---|---|---|
| `deployment.environment` | `production` | Filters dashboards by environment (prod, staging, dev) |
| `service.namespace` | `payments` | Groups related services in the service graph |
| `service.version` | `1.0.0` | Correlates metric behavior with code version during deployments |
| `host.type` | `elasticbeanstalk` | Identifies the compute platform for cost attribution |

These attributes are sent as OTLP resource metadata and, when the collector's `prometheusremotewrite` exporter has `resource_to_telemetry_conversion: enabled`, they are converted to Prometheus external labels and attached to every time series [^19^]. This means a query like `demo_requests_total{deployment_environment="production"}` will correctly filter to only production instances.

#### 3.2.4 JVM Tuning for Containerized Deployment

The JVM flags embedded in `JAVA_TOOL_OPTIONS` are chosen specifically for container environments where memory is constrained by cgroup limits:

**`-XX:+UseContainerSupport`** (default since JDK 10, explicit for documentation) enables the JVM to read the memory and CPU limits from the container's cgroup rather than from the host machine. Without this flag, the JVM would detect the entire EC2 instance memory (for example, 8 GB on a `t3.large`) and set its heap accordingly, leading to out-of-memory kills when the container's limit is much lower (for example, 2 GB) [^185^].

**`-XX:MaxRAMPercentage=75.0`** sets the maximum heap size to 75% of the container's cgroup memory limit. The remaining 25% is reserved for off-heap memory: metaspace, direct buffers, thread stacks, and native code used by the OpenTelemetry agent's instrumentation. If this value is raised above 85%, the risk of the Linux OOM killer terminating the container increases during traffic spikes because off-heap allocations are not bounded by the heap limit.

**`-XX:+UseG1GC -XX:MaxGCPauseMillis=200`** selects the G1 garbage collector, which is the default for JDK 17. The explicit `MaxGCPauseMillis` target of 200 milliseconds ensures predictable pause times that keep tail latency (p99) under control. G1GC divides the heap into regions and collects them incrementally, which is preferable to the legacy ParallelGC or CMS collectors for latency-sensitive web services.

**`-Djava.security.egd=file:/dev/./urandom`** replaces the default blocking entropy source (`/dev/random`) with the non-blocking `/dev/urandom`. On headless container instances with low interactive activity, `/dev/random` can block for minutes waiting for entropy, causing Spring Boot startup to hang during TLS context initialization or session ID generation.

### 3.3 Local Testing Without Sidecar

Before deploying to Elastic Beanstalk, verify that the application emits metrics correctly by running it locally with the logging exporter. This removes the collector from the signal path and writes OTLP payloads directly to stdout, allowing inspection of metric names, attributes, and values.

#### 3.3.1 Run with the Logging Exporter

Build the JAR and start the application with the OTEL agent configured to export metrics to the console:

```bash
# 1. Build
./mvnw package -DskipTests -B

# 2. Download the agent (if not already present)
curl -L -o opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.11.0/opentelemetry-javaagent.jar

# 3. Run with logging exporter
export JAVA_TOOL_OPTIONS="-javaagent:./opentelemetry-javaagent.jar"
export OTEL_SERVICE_NAME="metrics-demo-local"
export OTEL_METRICS_EXPORTER="logging"
export OTEL_TRACES_EXPORTER="logging"
export OTEL_LOGS_EXPORTER="logging"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:4318"
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment=local,host.name=localhost"

java -jar target/metrics-demo-1.0.0.jar
```

With `OTEL_METRICS_EXPORTER=logging`, the agent prints metric data to stdout at the interval defined by `OTEL_METRIC_EXPORT_INTERVAL` (default 60 seconds) [^182^]. The console output will contain blocks like the following:

```
[otel.javaagent 2025-01-15 10:23:45] Metric: jvm.memory.used
  Value: 42,348,192
  Attributes: {jvm.memory.type="heap", jvm.memory.pool="G1 Old Gen"}

[otel.javaagent 2025-01-15 10:23:45] Metric: demo.requests.total
  Value: 5
  Attributes: {service.name="metrics-demo-local"}

[otel.javaagent 2025-01-15 10:23:45] Metric: demo.request.duration
  Count: 5  Sum: 127.4  Min: 12.3  Max: 45.7
  Attributes: {}
```

This output confirms three things: the agent is attached and functioning, the Micrometer OTLP registry is correctly registering custom metrics (`demo.requests.total` and `demo.request.duration`), and the JVM runtime metrics are being captured automatically.

#### 3.3.2 Generate Traffic and Validate Metric Content

While the application is running, send a burst of requests to exercise all three custom metric types:

```bash
# Send 20 concurrent requests
for i in $(seq 1 20); do
  curl -s http://localhost:8080/api/metrics-demo
done
```

Then inspect the log output for the following verification checklist:

1. **Counter verification**: `demo.requests.total` should report a count of 20 (or more, if other requests were made). The count should only increase — counters are monotonic.
2. **Timer verification**: `demo.request.duration` should show a non-zero sum, count matching the counter, and percentile buckets that reflect the 1–50 ms sleep range in the controller.
3. **Gauge verification**: `demo.requests.active` should report 0 when no requests are in flight. Because the gauge is read at export time and the 1–50 ms sleep is much shorter than the 60-second export interval, it will almost always read 0 in this test — this is expected behavior for a gauge measuring instantaneous concurrency.
4. **JVM metrics**: Look for `jvm.memory.used`, `jvm.gc.duration`, and `jvm.thread.count` with their associated attributes. These are generated automatically by the agent and require no application code.
5. **HTTP server metrics**: `http.server.request.duration` should appear with attributes `http.method="GET"`, `http.route="/api/metrics-demo"`, and `http.status_code=200`.

If any of the custom metrics (`demo.requests.total`, `demo.request.duration`, `demo.requests.active`) are missing from the log output, check that the `micrometer-registry-otlp` dependency is present in the classpath and that the `MeterRegistry` bean is being injected correctly into the controller.

#### 3.3.3 Validate the Docker Build

After local JVM verification, confirm that the container image builds and runs correctly. This step catches Dockerfile errors (wrong JAR path, permission issues, missing agent) before the collector complexity is introduced.

```bash
# Build the image
docker build -t metrics-demo:local .

# Run the container with logging exporter
docker run -p 8080:8080 \
  -e OTEL_METRICS_EXPORTER=logging \
  -e OTEL_TRACES_EXPORTER=logging \
  -e OTEL_LOGS_EXPORTER=logging \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318 \
  metrics-demo:local
```

In a second terminal, test the endpoint:

```bash
curl http://localhost:8080/api/metrics-demo
curl http://localhost:8080/actuator/health
```

The health endpoint should return `{"status":"UP"}`, confirming that Spring Boot Actuator is functional. The `/api/metrics-demo` endpoint should return `metric-demo-ok`, and the container logs should show the OTEL agent initialization message (`OpenTelemetry Javaagent <version> started`) followed by metric data. If the container exits immediately, check the logs for port conflicts, permission errors on `/app/opentelemetry-javaagent.jar`, or missing JAR files.

With the application verified both as a standalone JVM process and as a container, the next chapter adds the OpenTelemetry Collector sidecar, which receives the OTLP metrics from this application and forwards them to the chosen backend.
