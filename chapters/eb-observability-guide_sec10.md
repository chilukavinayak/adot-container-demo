## 10. Troubleshooting and Operations

The observability stack described in the preceding chapters comprises four moving parts — the Java application with its embedded OpenTelemetry (OTEL) agent, the collector sidecar, the metrics backend, and the visualization layer. When data stops flowing, the problem can sit in any one of these layers or in the networking and authentication glue between them. This chapter provides a diagnostic playbook organized by symptom, followed by performance-tuning guidance and recurring maintenance procedures.

### 10.1 Common Issues and Resolutions

#### 10.1.1 Collector Fails to Start

A collector container that exits immediately on Elastic Beanstalk (EB) deployment is almost always caused by one of three problems: invalid YAML, insufficient memory, or missing Identity and Access Management (IAM) credentials for Signature Version 4 (SigV4) signing.

**YAML validation.** The collector binary ships with a built-in `validate` subcommand that parses the configuration file and checks for structural correctness — unknown component types, missing pipeline references, and malformed keys [^52^]. Run it against any configuration change before deployment:

```bash
# Validate with the same image version used in production
docker run --rm -v $(pwd)/otel-collector-config.yaml:/etc/otel/config.yaml:ro \
  otel/opentelemetry-collector-contrib:0.96.0 \
  validate --config /etc/otel/config.yaml
```

If the file uses environment-variable substitution — for example, `endpoint: "${AMP_ENDPOINT}"` — pass the variables into the validation container or the checker will report the literal string as an invalid URL [^271^]. For continuous integration (CI) pipelines, add a linting step with `yamllint` to catch duplicate keys (which the YAML parser silently resolves by taking the last value) before the structural validator runs [^270^].

**Resource limits.** The collector's `memory_limiter` processor must stay below the container's memory ceiling. If `limit_mib` (set to 192 MiB in the Chapter 4 configuration) exceeds the Docker Compose memory reservation, the collector receives an Out-Of-Memory (OOM) kill from the Linux cgroup as soon as telemetry volume rises. Verify that the `deploy.resources.limits.memory` value in `docker-compose.yml` is at least 256 MiB when `limit_mib` is 192 MiB, leaving headroom for the process binary, garbage-collection spikes, and in-flight batches [^96^].

**IMDSv2 requirement for SigV4.** The `sigv4auth` extension obtains temporary credentials from the EC2 Instance Metadata Service (IMDS). On Amazon Linux 2023 and hardened Amazon Machine Images (AMIs), IMDSv2 is enforced, which requires a session token for every metadata request [^293^]. If the collector logs show `no EC2 IMDS role found`, verify that the EB instance profile is attached and that IMDSv2 is accessible from inside the container:

```bash
# From inside the collector container or the EB instance
TOKEN=$(curl -X PUT -H "X-aws-ec2-metadata-token-ttl-seconds: 21600" \
  http://169.254.169.254/latest/api/token)
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

This should return the role name attached to the instance profile. If the call times out, check the VPC subnet settings: IMDS requires a link-local route to `169.254.169.254`; some custom route tables inadvertently block this path [^293^].

#### 10.1.2 No Metrics in Backend

When the collector starts but the backend shows no data, the fault usually lies in the OTLP endpoint address, the export pipeline, or authentication.

**Verify `OTEL_EXPORTER_OTLP_ENDPOINT`.** In the EB Docker Compose setup, the application container shares the collector's network namespace via `network_mode: "service:otel-collector"`, so the endpoint must be `http://127.0.0.1:4318` (HTTP) or `http://localhost:4317` (gRPC) [^72^]. If the application uses the service name `otel-collector` instead of `localhost`, resolution fails because Docker Compose's internal DNS is not available when `network_mode` is set to `service:` [^28^]. Check the application logs for `Connection refused` or `Failed to connect to localhost/0.0.0.0:4318`; these errors confirm the Java agent cannot reach the collector.

**Check collector export metrics.** The collector exposes internal metrics on port `8888`. Query them to determine whether data is being received and whether exports are failing [^285^]:

```bash
# From the EB instance (collector exposes 8888 internally)
docker exec otel-collector curl -s http://localhost:8888/metrics | \
  grep -E "otelcol_exporter_sent_metric_points|otelcol_exporter_send_failed_metric_points"
```

If `sent_metric_points` is zero but `send_failed_metric_points` is climbing, the exporter cannot reach the backend. Increase log verbosity to `debug` in the collector configuration and look for `Permanent error` lines that reveal the underlying cause — typically `403 Forbidden` (IAM), `connection refused` (wrong endpoint), or `context deadline exceeded` (network or timeout) [^288^].

**Test SigV4 authentication manually.** The collector's `prometheusremotewrite` exporter delegates signing to the `sigv4auth` extension, which uses the default AWS credential chain [^126^]. Test the credential chain independently with the AWS CLI:

```bash
aws sts get-caller-identity
# Then attempt a direct SigV4-signed request to the AMP endpoint
aws4curl --profile default \
  -X POST https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-xxxx/api/v1/remote_write
```

If `get-caller-identity` succeeds but the remote-write endpoint returns `403`, the instance profile lacks `aps:RemoteWrite` on the correct workspace Amazon Resource Name (ARN) [^71^].

#### 10.1.3 AMP Remote Write 403 Errors

A `403 Forbidden` response from the Amazon Managed Service for Prometheus (AMP) remote-write endpoint indicates an authorization failure. Two policies must align: the IAM identity policy attached to the EB instance profile, and the VPC endpoint policy.

**Instance profile policy.** The IAM role attached to the EB environment must include a statement that allows `aps:RemoteWrite` scoped to the exact workspace ARN. A policy with `"Resource": "*"` will work for initial testing but should be narrowed to the workspace ARN in production [^71^]. Verify the effective policy with:

```bash
# From the EB instance, check which role is attached
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
# Then review the policy in the IAM console or via CLI
aws iam get-role-policy --role-name eb-instance-role --policy-name AMPWritePolicy
```

**VPC endpoint policy.** When traffic flows through a VPC endpoint for `com.amazonaws.{region}.aps-workspaces`, the endpoint policy acts as an additional authorization boundary. If the endpoint policy does not explicitly allow `aps:RemoteWrite`, the request is denied before it reaches the AMP workspace [^91^]. Review the endpoint policy in the VPC console; it must include:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::<account-id>:role/eb-instance-role" },
  "Action": [ "aps:RemoteWrite", "aps:GetSeries", "aps:GetLabels" ],
  "Resource": "arn:aws:aps:<region>:<account-id>:workspace/ws-xxxx"
}
```

#### 10.1.4 Grafana Shows "No Data"

A "no data" message in Grafana indicates that the query reached the backend but returned no samples. The diagnostic path differs by architecture.

**Architecture 1 (self-hosted).** Verify that the Prometheus data-source URL in Grafana points to the Prometheus container's service name within the Docker Compose network — for example, `http://prometheus:9090` — and that the Grafana container can resolve that name. Test from inside the Grafana container with `wget -qO- http://prometheus:9090/api/v1/status/runtimeinfo` [^102^].

**Architecture 2 (AMP + AMG).** In Amazon Managed Grafana (AMG), open the data-source settings and confirm that the AMP query endpoint URL ends with the workspace ID followed by a trailing slash: `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-xxxx/` [^72^]. The `SigV4 Auth` toggle must be enabled, and the `Default Region` must match the workspace region. AMG uses its workspace IAM role to query AMP; that role must have `aps:QueryMetrics` on the workspace [^102^].

**Time-range alignment.** Grafana's default time range is "Last 6 hours." If the collector started within the last few minutes, no data exists in that window. Switch to "Last 5 minutes" and verify that the step interval is not larger than the scrape interval. For a 15-second scrape interval, set `Min step` to `15s` in the panel query options.

**Network path for Architecture 3 (Mimir).** Confirm that the Mimir query-frontend service is reachable from the Grafana host. In microservices mode, the data-source URL should target the nginx ingress or the query-frontend directly — for example, `http://mimir-nginx.mimir.svc/prometheus` [^56^]. If Grafana is self-hosted outside the Elastic Kubernetes Service (EKS) cluster, ensure the security group allows outbound HTTPS (port 443) to the Mimir endpoint.

| Symptom | Cause | Diagnostic Command | Resolution |
|---|---|---|---|
| Collector container exits immediately after EB deployment | Invalid YAML syntax or unknown component reference | `docker run --rm -v $(pwd)/config.yaml:/cfg:ro otel/opentelemetry-collector-contrib:0.96.0 validate --config /cfg` [^52^] | Run `otelcol validate` before every deployment; fix reported component or pipeline errors |
| Collector restarts cyclically with OOMKill status | `memory_limiter.limit_mib` exceeds container memory limit | `docker inspect otel-collector \| grep -i oom` and compare `limit_mib` against `deploy.resources.limits.memory` in `docker-compose.yml` [^96^] | Raise container memory limit to at least 1.33x `limit_mib` (e.g., 256 MiB container limit for 192 MiB `limit_mib`) |
| No metrics in AMP after successful collector start | `OTEL_EXPORTER_OTLP_ENDPOINT` points to wrong address | `docker logs <app-container> \| grep -i "Connection refused"` or `grep -i "4318"` [^285^] | Set endpoint to `http://127.0.0.1:4318` when using `network_mode: service:otel-collector` [^28^] |
| AMP remote write returns 403 Forbidden | Instance profile lacks `aps:RemoteWrite` on workspace ARN | `aws sts get-caller-identity` then `aws iam get-role-policy --role-name <role> --policy-name <policy>` [^71^] | Add `aps:RemoteWrite` action scoped to `arn:aws:aps:<region>:<account>:workspace/<ws-id>` |
| AMP remote write returns 403 through VPC endpoint | VPC endpoint policy blocks `aps-workspaces` access | `aws ec2 describe-vpc-endpoints --filters Name=service-name,Values=com.amazonaws.<region>.aps-workspaces` then inspect policy [^91^] | Update VPC endpoint policy to allow `aps:RemoteWrite` from the EB instance role ARN |
| Grafana panel shows "No Data" for recent time range | Time range wider than available data or step > scrape interval | Set Grafana time range to "Last 5 minutes" and `Min step` to `15s` in panel options [^102^] | Adjust time range to include collector start-up window; align step with scrape interval |
| Grafana cannot query self-hosted Prometheus (Architecture 1) | Grafana container cannot resolve Prometheus service name | `docker exec grafana wget -qO- http://prometheus:9090/api/v1/status/runtimeinfo` | Ensure both services share the same Docker Compose network; use service name as hostname |
| Collector logs show "no EC2 IMDS role found" | IMDSv2 token missing or blocked by VPC route table | `curl -X PUT -H "X-aws-ec2-metadata-token-ttl-seconds: 21600" http://169.254.169.254/latest/api/token` [^293^] | Enable IMDSv2 in launch template; add link-local route for `169.254.169.254/32` |

**Table analysis.** The eight entries in the table cover the failure modes most frequently encountered during production deployments across all three architectures. The diagnostic commands are designed to be copy-paste ready for an engineer logged into the EB instance or a container shell. Note that half of the failures are authorization-related: SigV4 signing and VPC endpoint policies together form a two-layer authorization boundary that is easy to misconfigure. When a 403 occurs, always check both the IAM identity policy and the VPC endpoint resource policy before escalating to AWS Support.

### 10.2 Performance Tuning

#### 10.2.1 Collector Batch Sizing

The `batch` processor in the collector pipeline groups telemetry items before forwarding them to the exporter. Larger batches reduce the number of API calls to the backend, which directly lowers cost for per-call services and improves throughput for high-volume applications. The default `send_batch_size` of 1000 and `timeout` of 10 seconds (from Chapter 4) are suitable for moderate load. For applications emitting more than 5,000 samples per second, increase `send_batch_size` to 2,000 and `timeout` to 30 seconds [^19^]:

```yaml
processors:
  batch:
    timeout: 30s
    send_batch_size: 2000
    send_batch_max_size: 3000
```

The `send_batch_max_size` hard cap prevents a single oversized batch from exhausting the exporter's memory buffer; set it to 1.5 times the `send_batch_size` [^272^]. The trade-off is latency: with a 30-second timeout, metrics may take up to 30 seconds to appear in the backend. For alerting paths where latency is critical, create a separate pipeline with a smaller batch timeout (2-5 seconds) and route only alerting-relevant metrics through it [^274^].

#### 10.2.2 EB Instance Sizing

The collector sidecar adds memory and CPU overhead to every EB instance. Size the underlying EC2 instance so that both the Java application and the collector remain healthy under peak load [^72^].

| Instance Type | Memory | Collector Reservation | App Reservation | Max Ingestion Rate | Use Case |
|---|---|---|---|---|---|
| `t3.small` | 2 GiB | 256 MiB | 1.2 GiB | ~1,000 spans/sec | Development, low-traffic services |
| `t3.medium` | 4 GiB | 512 MiB | 2.5 GiB | ~5,000 samples/sec | Production workloads, standard web APIs |
| `c5.large` | 4 GiB | 512 MiB | 2.5 GiB | ~10,000 samples/sec | CPU-intensive applications, high-cardinality metrics |

**Sizing rationale.** The `t3.small` provides just enough memory for a single Java application with a 1 GB heap and a 256 MiB collector limit. The `t3.medium` doubles available memory and provides burstable CPU suitable for most production web services. The `c5.large` moves to a compute-optimized family with a higher baseline CPU allocation, which matters when the collector's `prometheusremotewrite` exporter performs Snappy compression and SigV4 signing on large batches [^96^]. For ingestion rates above 10,000 samples per second, scale horizontally by adding EB instances rather than vertically upgrading the instance type.

#### 10.2.3 JVM Heap Sizing

The Java application running alongside the collector shares the same EC2 instance memory. Set the maximum heap size (`-Xmx`) to 60% of the container's memory limit, leaving the remaining 40% for off-heap telemetry buffers, the collector sidecar, operating-system page cache, and kernel overhead [^272^]. On a `t3.medium` instance (4 GiB total) with the Java application limited to 2.5 GiB in Docker Compose:

```dockerfile
ENV JAVA_TOOL_OPTIONS="-javaagent:/app/opentelemetry-javaagent.jar -Xmx1536m -XX:+UseG1GC"
```

This sets `-Xmx` to 1,536 MiB (60% of 2,560 MiB), leaving approximately 1 GiB for off-heap Direct Buffers used by Netty (common in Spring Boot applications), native memory for the Java agent's internal buffers, and the operating system. Monitor container memory usage with `docker stats` and adjust if the Out-Of-Memory Killer (OOM Killer) is invoked.

### 10.3 Maintenance Procedures

#### 10.3.1 Updating Collector Version

New collector releases include security patches, performance improvements, and new receiver or exporter types. The update procedure follows a staged rollout to prevent configuration incompatibilities.

1. **Stage in a non-production environment.** Deploy the new `otelcol-contrib` image tag to the development EB environment. Collector configuration is generally backward-compatible across minor versions, but some experimental components change behavior [^271^]. Run the validation command with the new image version before deploying.

2. **Verify backward compatibility.** Check the OpenTelemetry Collector release notes for breaking changes in the `prometheusremotewrite` exporter or the `sigv4auth` extension. In particular, the migration from the deprecated `awsprometheusremotewrite` exporter to the `prometheusremotewrite` + `sigv4auth` combination caused configuration changes in recent versions [^130^].

3. **Rolling update via EB deployment.** Use `eb deploy` to trigger a rolling replacement of instances. Because the collector is marked `essential: false` in the task definition, an unhealthy collector does not cause the entire EB environment to fail health checks — the application continues serving traffic while the collector restarts [^72^].

```bash
# Update image tag in docker-compose.yml
sed -i 's/otel\/opentelemetry-collector-contrib:0.96.0/otel\/opentelemetry-collector-contrib:0.98.0/' docker-compose.yml
eb deploy production --staged
# Monitor for 15 minutes before declaring success
docker logs -f otel-collector | grep -i "error\|failed"
```

#### 10.3.2 Rotating Grafana Credentials

Credential rotation strategy depends on which architecture and Grafana deployment model are in use.

**Architecture 1 (self-hosted Grafana).** Store the Grafana admin password in AWS Secrets Manager and inject it into the container via an environment variable. Configure automatic rotation in Secrets Manager with a Lambda function that generates a new password and triggers an EB environment update [^25^]. The `docker-compose.yml` references the secret via the Secrets Manager ARN:

```yaml
services:
  grafana:
    image: grafana/grafana:10.4.0
    environment:
      GF_SECURITY_ADMIN_PASSWORD: "{{resolve:secretsmanager:arn:aws:secretsmanager:...:secret:grafana-admin:SecretString:password}}"
```

**Architecture 2 (AMG).** Amazon Managed Grafana authenticates users through AWS IAM Identity Center (successor to AWS SSO) or Security Assertion Markup Language (SAML) 2.0 [^146^]. No local passwords exist. User sessions are tied to IAM Identity Center tokens with configurable session durations. Rotate Identity Center credentials through the standard AWS console; no action is required on the Grafana workspace itself.

#### 10.3.3 AMP Workspace Cleanup

AMP retains metrics for 150 days by default; this retention period is not configurable per workspace [^72^]. Without active cleanup planning, storage costs grow monotonically as new time series are introduced by application deployments.

**Set ingestion alerts.** Create CloudWatch alarms on the `AWS/Prometheus` namespace metrics to detect runaway cardinality before it becomes a cost issue [^287^]:

```bash
aws cloudwatch put-metric-alarm --alarm-name amp-high-active-series \
  --metric-name ActiveSeries --namespace AWS/Prometheus \
  --statistic Average --period 3600 --evaluation-periods 1 \
  --threshold 10000000 --comparison-operator GreaterThanThreshold
```

**Filter high-cardinality metrics.** The `apiserver_request_duration_seconds_bucket` metric from Kubernetes API servers is a canonical example of high-cardinality data: it generates one time series per bucket label, per verb, per resource, and per subresource. In a busy cluster this can exceed 100,000 active series from a single metric source [^137^]. Add a `filter` processor in the collector pipeline to drop such metrics before they reach the remote-write stage:

```yaml
processors:
  filter/drop_high_cardinality:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*apiserver_request_duration.*"
          - ".*etcd_request_duration.*"
```

Monitor the effect of the filter by querying the `otelcol_processor_filter_metrics_filtered` internal metric. A rising value confirms that the filter is catching samples and preventing unnecessary ingestion charges [^129^].
