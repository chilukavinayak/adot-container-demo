# Observability on AWS Elastic Beanstalk - Cross-Dimension Insights

## Core Architecture Pattern

The definitive pattern for secure observability on Elastic Beanstalk is:
1. **Application** (Java with OTEL Java agent) → emits OTLP metrics to localhost
2. **Sidecar** (OTEL Collector) → receives OTLP on 127.0.0.1, exports via Prometheus remote write with SigV4 auth
3. **Backend** (AMP or Mimir) → receives, stores, indexes metrics
4. **Visualization** (AMG or self-hosted Grafana) → queries backend, renders dashboards

All components run in private subnets with VPC endpoints. No component requires internet exposure.

## Critical Technical Insight: Docker Compose on EB

Elastic Beanstalk's "Docker running on 64bit Amazon Linux 2023" platform uses native docker-compose.yml (Docker Compose v3 format). The term "v3" refers to Docker Compose file format, NOT a JSON schema version. All containers defined in docker-compose.yml share the same network namespace, enabling localhost communication between application and sidecar.

## Security-First Networking

### VPC Endpoints Required (Interface Type)
- `com.amazonaws.{region}.aps-workspaces` — for AMP private access
- `com.amazonaws.{region}.grafana-workspace` — for AMG private access
- `com.amazonaws.{region}.ecr.api` + `ecr.dkr` — for container pulls
- `com.amazonaws.{region}.logs` — for CloudWatch Logs
- `com.amazonaws.{region}.sqs` — for EB health/event streaming
- `com.amazonaws.{region}.elasticbeanstalk` + `elasticbeanstalk-health` — for EB management
- `com.amazonaws.{region}.s3` — Gateway endpoint for S3 (Mimir blocks storage, AMG/AMP backups)

### IAM Authentication Chain
- EC2 Instance Profile → EB environment role
- Role has `aps:RemoteWrite` scoped to specific AMP workspace ARN
- No access keys, no secrets in containers, no long-lived credentials
- SigV4 automatically handles request signing from EC2 instance metadata

## Three Distinct Architectures

### Architecture 1: In-House Prometheus + Grafana (Fully Self-Hosted)
- **Components**: Java app → OTEL Collector sidecar → Prometheus (container on same EB instance) → Grafana (container on same EB instance or separate EB environment)
- **Data flow**: All internal to EB instances, no AWS managed services
- **Best for**: Organizations with strict no-managed-service policies, teams with existing Prometheus/Grafana expertise, cost-sensitive at small scale
- **Trade-off**: Operational burden of managing Prometheus storage (local disk = ephemeral on ASG replacement), Grafana access requires VPN/bastion for security

### Architecture 2: AMP + AMG (Fully Managed)
- **Components**: Java app → OTEL Collector sidecar → AMP (VPC endpoint) → AMG (VPC endpoint)
- **Data flow**: EB private subnet → VPC endpoint → AWS managed services
- **Best for**: Teams wanting minimal operational overhead, rapid deployment, automatic scaling, AWS-native compliance
- **Trade-off**: Per-sample ingestion cost (scalable but potentially expensive at high volume), 150-day default retention

### Architecture 3: Mimir Backend (Hybrid)
- **Components**: Java app → OTEL Collector sidecar → Mimir (ECS/EKS monolithic deployment in private subnet) → Grafana (self-hosted or AMG)
- **Data flow**: EB → VPC → Mimir cluster → S3 for long-term storage
- **Best for**: Large metric volumes where AMP costs would be prohibitive, need for custom retention policies, multi-tenancy requirements
- **Trade-off**: Higher operational complexity (requires Kubernetes or ECS expertise), but better cost profile at scale

## Java Instrumentation Key Decisions

- **Auto-instrumentation via Java agent** is the recommended approach — no code changes needed
- **OTEL_EXPORTER_OTLP_ENDPOINT** must point to localhost:4318 (HTTP) or localhost:4317 (gRPC)
- **Resource attributes** (service.name, deployment.environment) should be set via environment variables for sidecar routing
- **Filter processor** in collector is essential to drop high-cardinality metrics before remote write (cost control)

## Cost Model Summary (Monthly Estimate for 10K samples/sec)

| Architecture | Monthly Cost | Ops Effort |
|---|---|---|
| In-house Prometheus+Grafana | ~$200-400 (EB instances) | Medium |
| AMP + AMG | ~$800-1200 (ingestion + workspace) | Low |
| Mimir on EKS + Grafana | ~$500-800 (EKS + S3 + EC2) | High |

## Security Checklist for Zero-Internet Deployment

1. EB environment in private subnets with `AssociatePublicIpAddress: false`
2. Internal Application Load Balancer (no public-facing ALB for metrics endpoints)
3. All AWS service access via VPC endpoints, not NAT Gateway
4. Security groups: OTEL sidecar only accepts from localhost; Prometheus only from Grafana SG
5. AMG workspace network access configured as VPC-restricted
6. AMP workspace data queried only from AMG or authorized VPC
7. Grafana admin access via AWS SSO/SAML (no local user database)
8. Container images pulled from private ECR (not Docker Hub directly)
9. TLS on all non-localhost communication endpoints
10. CloudTrail enabled for API auditing on AMP/AMG workspaces
