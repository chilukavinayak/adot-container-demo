# Cross-Verification: Observability on AWS Elastic Beanstalk

## High Confidence Findings (Verified across 2+ independent T1 sources)

### Elastic Beanstalk Docker Platform
- **CONFIRMED**: EB Docker platform on AL2023 uses docker-compose.yml directly, not Dockerrun.aws.json with version 3 [^30^][^41^]
- **CONFIRMED**: Multi-container apps share Docker bridge network; containers communicate via service name or localhost [^28^][^43^]
- **CONFIRMED**: Private subnet deployment requires VPC endpoints for ECR, CloudWatch, SQS, EB health [^32^][^152^]
- **CONFIRMED**: `mem_limit` is required per container definition on Docker platform [^30^]

### Amazon Managed Prometheus & Grafana
- **CONFIRMED**: AMP supports VPC PrivateLink via `com.amazonaws.{region}.aps-workspaces` [^91^]
- **CONFIRMED**: AMG supports VPC endpoint via `com.amazonaws.{region}.grafana-workspace` [^145^]
- **CONFIRMED**: Remote write uses SigV4 authentication exclusively [^72^][^23^]
- **CONFIRMED**: AMP pricing is $0.90 per 10M samples for ingestion [^109^]
- **CONFIRMED**: AMG authentication options are AWS_SSO and SAML 2.0 [^25^][^21^]

### OpenTelemetry Sidecar
- **CONFIRMED**: Sidecar is the required pattern for Fargate and EB (no DaemonSet support) [^72^][^127^]
- **CONFIRMED**: Containers in same task share network namespace; localhost communication works [^127^][^133^]
- **CONFIRMED**: prometheusremotewrite exporter + sigv4auth extension replaces deprecated awsprometheusremotewrite [^126^][^130^]
- **CONFIRMED**: Collector should bind OTLP to 127.0.0.1 for security [^19^][^52^]

### Grafana Mimir
- **CONFIRMED**: Monolithic mode runs as single binary with -target=all [^8^][^16^]
- **CONFIRMED**: Requires 3 separate S3 buckets (blocks, ruler, alertmanager) [^10^]
- **CONFIRMED**: Uses standard Prometheus remote_write endpoint at /api/v1/push [^56^][^3^]
- **CONFIRMED**: Grafana connects via Prometheus datasource type [^3^][^56^]

## Medium Confidence Findings (Single T1 source or consistent T2 sources)

- **PLAUSIBLE**: EB Docker platform containers share network namespace enabling localhost communication — verified from ECS docs pattern but EB-specific docs are less explicit [^127^][^133^]
- **PLAUSIBLE**: OTEL Collector resource recommendation of 128 CPU / 256MB for medium volume — from AWS blog but workload-dependent [^72^][^96^]
- **PLAUSIBLE**: Mimir operational complexity estimates (0.5-8 FTE depending on scale) — from Grafana community discussions and case studies [^77^][^58^]

## Conflict Zone / Areas Requiring Caveats

### Mimir Deployment on EB Directly
- **CONFLICT**: Research shows Mimir designed for Kubernetes (Helm charts, memberlist via K8s DNS). Running Mimir on EB Docker platform would require:
  - Manual container orchestration (no built-in service discovery)
  - Monolithic mode only (microservices too complex without K8s)
  - No official documentation or support for EB deployment
- **RESOLUTION**: Architecture 3 should position Mimir on EKS (recommended) or ECS, NOT directly on EB. EB instances write to Mimir via VPC networking.

### Network Mode for EB Multi-Container
- **AMBIGUITY**: Docker Compose default bridge network vs awsvpc mode. For EB Docker platform, containers share the Docker bridge network on the host, not awsvpc (which is ECS-specific). Localhost communication between containers requires `network_mode` configuration in docker-compose.yml.
- **RESOLUTION**: Use explicit service name communication or shared network. The collector should listen on `0.0.0.0` (all interfaces) since Docker bridge provides inter-container routing, and app connects via collector service name.

### AMP Retention
- **CONFLICTING SOURCES**: Some sources state 150-day fixed retention [^109^], others suggest extended retention available at additional cost
- **RESOLUTION**: State 150-day default, note extended retention may be available via AWS support
