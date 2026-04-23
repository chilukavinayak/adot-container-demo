# Complete Observability Guide for AWS Elastic Beanstalk: Prometheus, Grafana, AMP, AMG, and Mimir with OpenTelemetry

## 1. Introduction and Prerequisites (~1500 words, 1 architecture diagram as text)
### 1.1 What This Guide Covers
#### 1.1.1 Three complete observability architectures for a Java application on Elastic Beanstalk: in-house Prometheus+Grafana, managed AMP+AMG, and Mimir backend
#### 1.1.2 Security-first approach: zero internet exposure using VPC endpoints, private subnets, and IAM-based authentication
#### 1.1.3 OpenTelemetry sidecar pattern for metric collection without code changes to the Java application
### 1.2 Target Audience and Assumptions
#### 1.2.1 Readers have basic AWS knowledge (VPC, IAM, EC2) and Java development experience
#### 1.2.2 AWS account with appropriate service quotas (AMP: 10 workspaces per region, AMG: workspace limits)
### 1.3 What You Will Build
#### 1.3.1 A simple Spring Boot Java application instrumented with OpenTelemetry Java agent, emitting JVM and custom metrics
#### 1.3.2 An OpenTelemetry Collector running as a sidecar container, receiving OTLP and exporting to Prometheus remote write
#### 1.3.3 Three backend options: self-hosted Prometheus, Amazon Managed Prometheus, and Grafana Mimir
### 1.4 Prerequisites Checklist
#### 1.4.1 AWS CLI configured with administrator access, Docker installed locally, Java 17+ JDK
#### 1.4.2 Existing VPC with at least 2 private subnets across different AZs (or follow Chapter 2 to create one)
#### 1.4.3 IAM permissions needed: Elastic Beanstalk full access, AMP workspace management, AMG workspace management, VPC/EC2 configuration

## 2. Security-First Network Foundation (~2500 words, 3 tables, 1 diagram)
### 2.1 VPC Architecture for Private-Only Observability
#### 2.1.1 VPC design: 2+ private subnets across AZs, no public subnets required for application workloads
#### 2.1.2 DNS hostnames and resolution enabled on VPC for AWS service endpoint resolution
#### 2.1.3 Internal Application Load Balancer scheme for any web-facing access (not for metrics endpoints)
### 2.2 VPC Endpoints Required for Zero-Internet Deployment
#### 2.2.1 Interface endpoints: elasticbeanstalk, elasticbeanstalk-health, cloudformation, logs, sqs, ecr.api, ecr.dkr (table: endpoint type, service name, purpose)
#### 2.2.2 Gateway endpoint: s3 (required for AMP/Mimir storage, ECR layer storage, EB bundles)
#### 2.2.3 Optional but recommended: ssm, ec2messages, ssmmessages for Systems Manager Session Manager access without bastion hosts
#### 2.2.4 AMP and AMG VPC endpoints: com.amazonaws.{region}.aps-workspaces and com.amazonaws.{region}.grafana-workspace for fully private managed service access
### 2.3 Security Group Design
#### 2.3.1 EB instances security group: inbound only from ALB (port 80/443), outbound to VPC endpoints and within VPC
#### 2.3.2 VPC endpoint security groups: inbound from EB instance SG only on HTTPS (443), no 0.0.0.0/0 rules anywhere
#### 2.3.3 Self-hosted Grafana SG: if deployed separately, inbound 3000 from authorized CIDR blocks only (corporate network, VPN range)
### 2.4 IAM Roles and Policies
#### 2.4.1 EC2 instance profile for EB: aws-elasticbeanstalk-ec2-role with AWSElasticBeanstalkWebTier, AmazonEC2ContainerRegistryReadOnly, CloudWatchLogsFullAccess
#### 2.4.2 AMP write policy: aps:RemoteWrite scoped to specific workspace ARN, no wildcard permissions
#### 2.4.3 AMP query policy: aps:QueryMetrics, aps:GetSeries, aps:GetLabels scoped to workspace ARN
#### 2.4.4 AMG access policy: grafana:DescribeWorkspace, grafana:UpdatePermissions for workspace administrators
### 2.5 Network Validation
#### 2.5.1 Verify endpoint connectivity: aws ec2 describe-vpc-endpoint-connections, confirm endpoint states are available
#### 2.5.2 Confirm no NAT Gateway or internet gateway dependency: route table check for 0.0.0.0/0 should not exist in private subnets

## 3. Java Application with OpenTelemetry Instrumentation (~2500 words, 3 code blocks)
### 3.1 Spring Boot Sample Application
#### 3.1.1 Create a minimal Spring Boot 3.x application with Spring Web, Spring Boot Actuator, and a simple REST endpoint (/api/metrics-demo)
#### 3.1.2 Application exposes business metrics: request counter, request duration histogram, active requests gauge using Micrometer with OTLP bridge
#### 3.1.3 Dockerfile for containerization: Eclipse Temurin JRE 17 base, multi-stage build, non-root user, optimized JVM flags
### 3.2 OpenTelemetry Java Agent Configuration
#### 3.2.1 Download the OTEL Java agent (opentelemetry-javaagent.jar) and add to application image at /app/ path
#### 3.2.2 Required environment variables: JAVA_TOOL_OPTIONS pointing to agent, OTEL_SERVICE_NAME for service identity, OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318 for HTTP transport
#### 3.2.3 Optional but recommended: OTEL_RESOURCE_ATTRIBUTES for deployment.environment, host.name, and custom labels for metric routing
#### 3.2.4 JVM tuning for containerized deployment: -XX:+UseContainerSupport, -XX:MaxRAMPercentage=75.0, G1GC for consistent pause times
### 3.3 Local Testing Without Sidecar
#### 3.3.1 Run application locally with OTEL agent and console exporter to verify metrics emission: OTEL_METRICS_EXPORTER=logging
#### 3.3.2 Verify JVM metrics (memory, GC, threads) and custom application metrics appear in logs
#### 3.3.3 Validate Dockerfile builds and container starts correctly before adding collector complexity

## 4. OpenTelemetry Collector Sidecar Configuration (~2500 words, 2 YAML configs, 1 table)
### 4.1 Sidecar Pattern on Elastic Beanstalk
#### 4.1.1 Why sidecar: EB Docker platform has no DaemonSet equivalent; each instance runs independent containers requiring co-located collector
#### 4.1.2 Docker Compose service definition for collector: depends_on app, shared network, restart policy, resource limits (256MB memory, 128 CPU units)
#### 4.1.3 Container communication: app sends OTLP to collector service name on port 4318 (HTTP) or 4317 (gRPC); collector exposes only on container network, not host ports
### 4.2 Collector Configuration for Prometheus Remote Write
#### 4.2.1 Receivers: otlp with protocols.grpc endpoint 0.0.0.0:4317 and protocols.http endpoint 0.0.0.0:4318, cors restricted to collector service name only
#### 4.2.2 Processors: memory_limiter at 75% of container limit (192MB), batch with 10s timeout and 1000 metric limit, resource processor adding environment labels
#### 4.2.3 Exporters: prometheusremotewrite with endpoint URL, auth.sigv4 region and service (aps), retry_on_failure enabled, sending_queue with queue_size 1000
#### 4.2.4 Extensions: health_check on port 13133, sigv4auth configured for automatic credential retrieval from EC2 instance metadata
#### 4.2.5 Service pipeline: metrics → otlp → memory_limiter → batch → resource → prometheusremotewrite
### 4.3 Security Hardening for Collector
#### 4.3.1 OTLP receiver binds to 0.0.0.0 (required for Docker bridge) but is protected by security group and Docker network isolation — no external container can reach it
#### 4.3.2 Remote write uses SigV4 authentication with IAM role; no static credentials or access keys in configuration
#### 4.3.3 Filter processor recommended: drop high-cardinality metrics (per-request HTTP paths with IDs, per-user gauges) before remote write to control ingestion costs
### 4.4 docker-compose.yml for Elastic Beanstalk
#### 4.4.1 Complete docker-compose.yml structure: version 3.8, app service with JAVA_TOOL_OPTIONS env vars, otel-collector service with config volume mount, shared network
#### 4.4.2 Memory limits: app container (1024MB), collector (256MB) — total per instance 1280MB minimum for t3.small or larger
#### 4.4.3 Volume mapping: collector-config directory mounted as read-only into /etc/otelcol-contrib path

## 5. Architecture 1 - In-House Prometheus and Grafana (~3000 words, 2 configs, 1 table, 1 architecture diagram)
### 5.1 Architecture Overview
#### 5.1.1 All components run on Elastic Beanstalk Docker platform: Java app + OTEL collector + Prometheus + Grafana as co-located containers
#### 5.1.2 Data flow: Java app → OTLP → OTEL collector → Prometheus remote write → local TSDB → Grafana queries Prometheus via localhost
#### 5.1.3 Security model: no metrics leave the EB instance; Grafana UI access requires VPN/bastion or internal ALB with corporate IP restrictions
### 5.2 Prometheus Container Configuration
#### 5.2.1 Prometheus configuration: global scrape_interval 30s, no scrape targets (data comes via remote write from collector), storage.tsdb.retention.time 30d, storage.tsdb.path /prometheus
#### 5.2.2 Remote write receiver enabled: enable-feature=remote-write-receiver, web.enable-lifecycle for configuration reloads
#### 5.2.3 Container resource allocation: 512MB memory minimum for TSDB operations, persistent volume for data retention across container restarts (note: data lost on ASG replacement, use EFS if persistence required)
#### 5.2.4 Security: Prometheus UI and API disable remote access via web.listen-address=127.0.0.1:9090 (Grafana reaches it via localhost, external access blocked)
### 5.3 Grafana Container Configuration
#### 5.3.1 Grafana provisioning: datasource YAML auto-configures Prometheus at http://localhost:9090, dashboard provisioning from /etc/grafana/provisioning/dashboards
#### 5.3.2 Security hardening: admin password from environment variable (not default), disable user signup, disable anonymous access, configure AWS SSO or basic auth behind VPN
#### 5.3.3 Container exposed on port 3000 mapped to host port 3000, accessed via internal ALB with IP whitelist or AWS SSO proxy
### 5.4 Complete docker-compose.yml for Architecture 1
#### 5.4.1 Four services defined: app, otel-collector, prometheus, grafana with explicit dependency ordering and health checks
#### 5.4.2 Volume definitions: prometheus-data (local), grafana-data (local or EFS mount), collector-config (from bundle)
#### 5.4.3 Network configuration: all services on default Docker bridge network, service name DNS resolution enabled
### 5.5 Limitations and Mitigations
#### 5.5.1 Prometheus storage is ephemeral: ASG replacement loses historical data; mitigation using EFS mount or accepting limited retention
#### 5.5.2 Single-node Prometheus: no high availability, no horizontal scaling; acceptable for development and small production workloads
#### 5.5.3 Resource contention: four containers on single EC2 instance requires t3.medium minimum (2 vCPU, 4GB) for stable operation

## 6. Architecture 2 - Amazon Managed Prometheus and Managed Grafana (~3500 words, 3 configs, 1 table, 1 architecture diagram)
### 6.1 Architecture Overview
#### 6.1.1 Managed services architecture: Java app + OTEL collector on EB → AMP via VPC endpoint → AMG for visualization; zero infrastructure to manage for metrics backend
#### 6.1.2 Data flow: OTLP metrics → collector Prometheus remote write → SigV4 authenticated request → AMP workspace endpoint via PrivateLink → AMG queries AMP as native Prometheus datasource
#### 6.1.3 Security model: IAM authentication throughout (instance profile for write, SSO/SAML for Grafana access), no passwords or API keys stored in containers
### 6.2 AMP Workspace Setup
#### 6.2.1 Create workspace via AWS Console or CLI: aws amp create-workspace --alias eb-observability, note workspace ID from response
#### 6.2.2 Configure VPC endpoint for aps-workspaces service in the same VPC as EB environment, associate with EB security group
#### 6.2.3 Verify workspace endpoint resolves to internal IP: nslookup aps-workspaces.{region}.amazonaws.com from EC2 instance in private subnet
#### 6.2.4 Optional: configure workspace alert manager definition for alerting rules, workspace data source for cross-region queries
### 6.3 Collector Configuration for AMP
#### 6.3.1 prometheusremotewrite exporter endpoint: https://aps-workspaces.{region}.amazonaws.com/workspaces/{workspace-id}/api/v1/remote_write
#### 6.3.2 SigV4 auth configuration: region matches AMP workspace, service name "aps", credentials automatically from EC2 instance profile via IMDSv2
#### 6.3.3 Filter processor to control AMP costs: drop metrics matching high-cardinality patterns before remote write, set cardinality limits per metric family
#### 6.3.4 External_labels configuration: add cluster, environment, service labels for metric organization in AMP
### 6.4 AMG Workspace Setup
#### 6.4.1 Create workspace: aws grafana create-workspace --name eb-observability --account-access-type CURRENT_ACCOUNT --authentication-providers AWS_SSO --permission-type SERVICE_MANAGED
#### 6.4.2 Configure VPC endpoint for grafana-workspace service, set workspace network access to VPC endpoint only (no public access)
#### 6.4.3 Assign users/groups in IAM Identity Center for workspace access: workspace admin role for platform team, viewer role for developers
#### 6.4.4 Configure AMP as data source: in AMG console, add Prometheus datasource pointing to AMP workspace endpoint, SigV4 auth with workspace role
### 6.5 Grafana Dashboard Provisioning
#### 6.5.1 Import JVM Micrometer dashboard (ID 4701 from Grafana.com) for Java metrics visualization: memory pools, GC pauses, thread states, class loading
#### 6.5.2 Create custom dashboard for application business metrics: request rate, latency percentiles, error rate with alerting thresholds
#### 6.5.3 Dashboard as code: export dashboard JSON and store in version control for reproducible deployments across environments
### 6.6 Cost Optimization and Monitoring
#### 6.6.1 Monitor ingestion volume: CloudWatch metric SamplesIngested on AMP workspace, set alarm for unexpected spikes indicating cardinality explosion
#### 6.6.2 Cardinality control strategies: drop unnecessary labels (pod name, instance ID) at collector, use recording rules for frequently queried aggregations
#### 6.6.3 Reserved workspace pricing vs on-demand: no reserved pricing for AMP, but ingest volume discounts apply at higher tiers (contact AWS account team)

## 7. Architecture 3 - Grafana Mimir as Centralized Backend (~3500 words, 3 configs, 1 table, 1 architecture diagram)
### 7.1 When to Choose Mimir Over AMP
#### 7.1.1 Cost analysis: Mimir becomes cost-effective at >2M active series or >50K samples/sec where AMP per-sample pricing escalates
#### 7.1.2 Custom retention requirements: Mimir on S3 supports years of retention via lifecycle policies vs AMP 150-day default
#### 7.1.3 Multi-tenancy: Mimir supports tenant isolation via X-Scope-OrgID header for platform teams serving multiple engineering groups
### 7.2 Mimir Deployment Options on AWS
#### 7.2.1 Recommended: Mimir on Amazon EKS using official Helm chart (grafana/mimir-distributed) with monolithic mode for simplicity or microservices for scale
#### 7.2.2 Alternative: Mimir on Amazon ECS using monolithic mode container with S3 backend, Service Connect for service discovery
#### 7.2.3 Not recommended: Mimir directly on EB Docker platform due to lack of service discovery and persistent volume constraints for microservices mode
### 7.3 EKS Deployment with Helm (Recommended Path)
#### 7.3.1 EKS cluster requirements: 3 nodes minimum (t3.large), private subnets, IRSA enabled for S3 access without kube2iam
#### 7.3.2 Helm values override: S3 bucket configuration for blocks, ruler, alertmanager; memberlist DNS discovery via headless service; resource requests/limits per component
#### 7.3.3 S3 backend setup: create three buckets (mimir-blocks, mimir-ruler, mimir-alertmanager) with lifecycle policies, IRSA role with s3:GetObject, s3:PutObject, s3:DeleteObject, s3:ListBucket
#### 7.3.4 Ingress configuration: internal ALB for Mimir query frontend, security group restricted to EB VPC CIDR only
### 7.4 Collector Configuration for Mimir
#### 7.4.1 prometheusremotewrite exporter endpoint: http://mimir-nginx.mimir.svc.cluster.local/api/v1/push (EKS internal DNS) or internal ALB DNS
#### 7.4.2 No SigV4 needed for self-hosted Mimir; if Mimir has auth enabled, configure basic auth or bearer token in exporter headers
#### 7.4.3 Multi-tenancy support: headers_setter extension adds X-Scope-OrgID header per-service for tenant isolation
### 7.5 Grafana Configuration for Mimir
#### 7.5.1 Add Mimir as Prometheus datasource in Grafana (self-hosted or AMG): URL points to Mimir query frontend, version set to Prometheus 2.40.x for best compatibility
#### 7.5.2 Enable query optimization: query_splitting, cache query results in query-frontend for repeated dashboard queries
#### 7.5.3 Alerting: configure ruler component for recording/alerting rules, route alerts to internal Alertmanager or Amazon SNS
### 7.6 Operational Considerations
#### 7.6.1 Monitoring Mimir itself: official mixin dashboards for component health, ring status, compaction lag, query performance
#### 7.6.2 Scaling indicators: ingester memory >80% triggers scale-up, query-frontend queue depth indicates read pressure
#### 7.6.3 Backup and disaster recovery: S3 cross-region replication for blocks, automated compactor repairs for data consistency

## 8. Step-by-Step Deployment Guide (~3000 words, 1 checklist table)
### 8.1 Deploying Architecture 1 (In-House)
#### 8.1.1 Step 1: Create EB application and environment with Docker platform on AL2023 in private subnets
#### 8.1.2 Step 2: Initialize source bundle with docker-compose.yml, application JAR, Dockerfile, and collector config
#### 8.1.3 Step 3: Deploy via eb deploy or aws elasticbeanstalk create-application-version + update-environment
#### 8.1.4 Step 4: Verify metrics: check Grafana at http://internal-alb:3000, confirm Prometheus targets show data from collector
### 8.2 Deploying Architecture 2 (AMP + AMG)
#### 8.2.1 Step 1: Create VPC endpoints for aps-workspaces and grafana-workspaces in target VPC
#### 8.2.2 Step 2: Create AMP workspace and note workspace ID
#### 8.2.3 Step 3: Create AMG workspace with VPC-only access, configure SSO users
#### 8.2.4 Step 4: Deploy EB application with collector configured for AMP remote write endpoint
#### 8.2.5 Step 5: Add AMP workspace as data source in AMG, import JVM dashboard
#### 8.2.6 Step 6: Verify: query metrics in AMG Explore view, confirm no internet traffic in VPC Flow Logs
### 8.3 Deploying Architecture 3 (Mimir on EKS)
#### 8.3.1 Step 1: Create EKS cluster (eksctl or Terraform) with managed node groups in private subnets, enable IRSA
#### 8.3.2 Step 2: Create S3 buckets with appropriate bucket policies and lifecycle rules
#### 8.3.3 Step 3: Deploy Mimir via Helm with custom values for S3 backend and resource sizing
#### 8.3.4 Step 4: Verify Mimir endpoint health: /ready and /status endpoints on query-frontend
#### 8.3.5 Step 5: Deploy EB application with collector configured for Mimir push endpoint
#### 8.3.6 Step 6: Configure Grafana (self-hosted or AMG) to query Mimir, import dashboards
### 8.4 CI/CD Integration
#### 8.4.1 GitHub Actions or CodePipeline workflow: build Java app, build Docker image, push to ECR, deploy EB with new docker-compose.yml
#### 8.4.2 Separate pipeline stages for infrastructure (AMP workspace, VPC endpoints) vs application deployment
#### 8.4.3 Environment promotion: dev/staging/prod workspaces with identical configurations, variable substitution for workspace IDs and endpoints

## 9. Security Hardening and Validation (~2500 words, 2 checklists)
### 9.1 Security Checklist for All Architectures
#### 9.1.1 Network: all components in private subnets, no public IP assignment, internal ALB only, VPC endpoints for all AWS services
#### 9.1.2 IAM: instance profiles with least privilege, scoped policies to workspace/bucket ARNs, no hardcoded credentials
#### 9.1.3 Encryption: TLS 1.2+ on all non-localhost communication, AMP/AMG workspace encryption with KMS CMK optional
#### 9.1.4 Access control: Grafana via AWS SSO/SAML (no local admin), AMG workspace permissions service-managed, EB access via IAM roles
### 9.2 Automated Security Validation
#### 9.2.1 VPC Flow Logs analysis: confirm zero traffic to 0.0.0.0/0 from EB instances, all AMP/AMG traffic flows to VPC endpoint IPs
#### 9.2.2 IAM Access Analyzer: validate no external access in resource policies, no overly permissive policies on AMP workspace
#### 9.2.3 Security tool compliance: AWS Config rules for vpc-endpoint-enabled, restricted-ssh, no-unrestricted-route-to-igw
### 9.3 Penetration Testing Considerations
#### 9.3.1 Attack surface: only internal ALB port 80/443 from corporate network; Grafana port 3000 from authorized CIDR only; no exposed Prometheus or Mimir ports
#### 9.3.2 Container security: non-root user in all containers, read-only root filesystem where possible, no sensitive data in environment variables beyond temporary tokens
#### 9.3.3 Response to security scan flags: if any tool flags collector port 4318, document that it binds to Docker bridge network only, accessible from co-located containers only, not exposed to host network interface

## 10. Troubleshooting and Operations (~2000 words, 1 table)
### 10.1 Common Issues and Resolutions
#### 10.1.1 Collector fails to start: verify YAML syntax with otelcol config validate, check resource limits not exceeding EC2 capacity, review IMDSv2 requirement for SigV4
#### 10.1.2 No metrics in backend: verify OTEL_EXPORTER_OTLP_ENDPOINT is correct service name, check collector logs for export failures, test SigV4 authentication with aws sigv4-sign
#### 10.1.3 AMP remote write 403 errors: verify instance profile has aps:RemoteWrite on correct workspace ARN, check VPC endpoint policy allows aps-workspaces access
#### 10.1.4 Grafana shows "no data": verify datasource URL and authentication, check time range alignment, confirm network path from Grafana to Prometheus/Mimir/AMP endpoint
### 10.2 Performance Tuning
#### 10.2.1 Collector batch sizing: increase send_batch_size to 2000 and timeout to 30s for high-volume applications to reduce API call count
#### 10.2.2 EB instance sizing: t3.small for dev (2GB RAM), t3.medium for production workloads up to 5000 samples/sec, c5.large for CPU-intensive applications
#### 10.2.3 JVM heap sizing: set -Xmx to 60% of container memory limit, leaving headroom for off-heap telemetry buffers and collector overhead
### 10.3 Maintenance Procedures
#### 10.3.1 Updating collector version: test new otelcol-contrib image in staging, verify backward compatibility of config, rolling update via EB deployment
#### 10.3.2 Rotating Grafana credentials: for Architecture 1, use AWS Secrets Manager with automatic rotation; for AMG, managed automatically via IAM Identity Center
#### 10.3.3 AMP workspace cleanup: set metric retention alerts, use apiserver_request_duration_seconds_bucket as example of high-cardinality metric to filter

## 11. Cost Comparison and Recommendations (~1500 words, 1 comparison table)
### 11.1 Cost Breakdown by Architecture
#### 11.1.1 Architecture 1 (In-House): EC2 t3.medium $30.37/mo × 2 (HA), EBS 100GB $10/mo, data transfer within VPC free; total ~$70-80/month for small deployments
#### 11.1.2 Architecture 2 (AMP + AMG): AMP ingestion $0.90 per 10M samples, AMG workspace ~$9/mo per user, VPC endpoints ~$7.20/mo each × 8 endpoints; ~$200-2000/month depending on metric volume
#### 11.1.3 Architecture 3 (Mimir on EKS): EKS control plane $73/mo, 3× t3.large nodes $120/mo, S3 storage $0.023/GB/month, data transfer; ~$300-600/month fixed + S3 variable
### 11.2 Decision Framework
#### 11.2.1 Choose Architecture 1 when: strictest data sovereignty (no metrics leave VPC), small scale (<10K samples/sec), existing Prometheus/Grafana expertise, cost-sensitive
#### 11.2.2 Choose Architecture 2 when: minimal operational overhead priority, rapid time-to-value, variable/unknown scale, AWS managed compliance requirements (SOC2, PCI-DSS)
#### 11.2.3 Choose Architecture 3 when: high metric volume (>50K samples/sec), custom long retention (years), multi-tenant platform serving multiple teams, dedicated SRE/DevOps capacity
### 11.3 Migration Path Between Architectures
#### 11.3.1 From Architecture 1 to 2: parallel write to both Prometheus and AMP during transition period, switch Grafana datasource, decommission local Prometheus
#### 11.3.2 From Architecture 2 to 3: configure remote write from collector to both AMP and Mimir simultaneously, validate data parity, switch Grafana datasource to Mimir

# References
## eb_obs_dim01.md
- **Type**: Research dimension report
- **Description**: AWS Elastic Beanstalk Docker platform, multi-container patterns, private networking
- **Path**: /mnt/agents/output/research/eb_obs_dim01.md

## eb_obs_dim02.md
- **Type**: Research dimension report
- **Description**: Amazon Managed Prometheus and Managed Grafana configuration, VPC endpoints, IAM
- **Path**: /mnt/agents/output/research/eb_obs_dim02.md

## eb_obs_dim03.md
- **Type**: Research dimension report
- **Description**: OpenTelemetry Collector sidecar deployment, Java instrumentation, SigV4 auth
- **Path**: /mnt/agents/output/research/eb_obs_dim03.md

## eb_obs_dim04.md
- **Type**: Research dimension report
- **Description**: Grafana Mimir deployment on AWS, architecture, S3 backend, Helm charts
- **Path**: /mnt/agents/output/research/eb_obs_dim04.md

## eb_obs_insight.md
- **Type**: Cross-dimension synthesis
- **Description**: Architecture patterns, security model, cost estimates, decision framework
- **Path**: /mnt/agents/output/research/eb_obs_insight.md

## eb_obs_cross_verification.md
- **Type**: Confidence assessment
- **Description**: Verified findings, medium confidence items, conflict resolution notes
- **Path**: /mnt/agents/output/research/eb_obs_cross_verification.md

## eb-observability-guide.agent.outline.md
- **Type**: Report outline
- **Description**: This outline file
- **Path**: /mnt/agents/output/eb-observability-guide.agent.outline.md
