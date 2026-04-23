# 1. Introduction and Prerequisites

## 1.1 What This Guide Covers

This guide delivers three complete, production-ready observability architectures for a Java application on AWS Elastic Beanstalk (EB). Every architecture follows a security-first design: all traffic stays within your Virtual Private Cloud (VPC), no component requires a public IP, and authentication uses AWS Identity and Access Management (IAM) roles — no long-lived credentials in containers.

**Architecture 1: In-House Prometheus and Grafana.** Prometheus scrapes metrics from an OpenTelemetry Collector sidecar and Grafana renders dashboards, both running as containers on the same EB instances. This suits organizations with no-managed-service policies or existing Prometheus expertise.

**Architecture 2: Amazon Managed Prometheus (AMP) and Amazon Managed Grafana (AMG).** The collector exports metrics via Prometheus remote write to AMP; AMG queries AMP as a data source. AWS handles scaling, availability, and storage [^137^].

**Architecture 3: Grafana Mimir Backend.** Mimir runs in monolithic mode on Amazon Elastic Kubernetes Service (EKS) or Amazon Elastic Container Service (ECS), using Amazon Simple Storage Service (S3) for durable block storage. Grafana queries Mimir via its Prometheus-compatible API. This targets large metric volumes where AMP per-sample pricing becomes prohibitive [^85^].

All three architectures share one data collection pattern: a Java application with the OpenTelemetry Java agent emits metrics in OpenTelemetry Protocol (OTLP) to a local collector sidecar, which forwards metrics to the chosen backend. Switching backends requires configuration changes only — never code changes.

The security model has three pillars. **Network isolation**: EB environments deploy into private subnets with `AssociatePublicIpAddress: false`. **Private connectivity**: VPC interface endpoints provide direct access to AMP, AMG, ECR, and CloudWatch Logs without internet traversal [^172^]. **IAM-based authentication**: the collector obtains temporary credentials from the EC2 instance profile and uses SigV4 signing for AMP requests. No access keys, no secrets [^72^][^126^].

The sidecar pattern is essential because EB's Docker platform does not support Kubernetes DaemonSets. The collector runs as a second container in the same Docker Compose deployment, sharing the network namespace so the application sends metrics to `localhost:4318` and the collector receives them [^72^][^127^]. In `awsvpc` networking mode, all containers in a task share a single elastic network interface, making `localhost` communication seamless without DNS resolution or service discovery [^127^][^133^]. This is the standard and recommended pattern for ECS and Elastic Beanstalk container workloads.

```mermaid
flowchart TB
    subgraph "Elastic Beanstalk (Private Subnet)"
        subgraph "Docker Compose - Shared Network"
            A["Java App + OTel Agent<br/>OTLP → localhost:4318"]
            B["OTel Collector Sidecar<br/>OTLP → Prometheus Remote Write"]
        end
    end

    subgraph "Arch 1: Self-Hosted"
        C1["Prometheus"]
        D1["Grafana"]
    end

    subgraph "Arch 2: Managed (AMP + AMG)"
        C2["Amazon Managed Prometheus"]
        D2["Amazon Managed Grafana"]
    end

    subgraph "Arch 3: Mimir"
        C3["Grafana Mimir<br/>Monolithic on EKS/ECS"]
        D3["Grafana"]
        S3[("Amazon S3")]
    end

    A -->|"OTLP"| B
    B -->|"Remote Write"| C1
    B -->|"Remote Write (SigV4)"| C2
    B -->|"Remote Write"| C3
    C1 -->|"PromQL"| D1
    C2 -->|"PromQL (SigV4)"| D2
    C3 -->|"PromQL"| D3
    C3 -->|"TSDB Blocks"| S3
```

*Figure 1.1 — All three architectures share an identical data collection tier (Java application + OpenTelemetry sidecar) but diverge at storage and visualization. Architecture 1 is fully on-instance; Architecture 2 uses managed AWS services via VPC endpoints; Architecture 3 deploys Mimir with S3-backed storage.*

## 1.2 Target Audience and Assumptions

This guide targets DevOps engineers, platform developers, and site reliability engineers (SREs) deploying Java services on Elastic Beanstalk. The reader should understand VPCs, subnets, security groups, IAM policies, and basic Docker. Spring Boot familiarity is helpful but not required — instrumentation uses the OpenTelemetry Java agent with zero code changes.

You have an active AWS account with sufficient service quotas — AMP allows 10 workspaces per region by default, and AMG enforces a limit of 100 alerts per workspace that cannot be increased [^205^]. Request quota increases through the AWS Service Quotas console if your deployment exceeds these defaults. Your workstation has AWS CLI configured with credentials for an IAM principal with administrative or equivalent permissions, Docker installed and running, and JDK 17 or later. You have an existing VPC with two private subnets across different Availability Zones, or you will create one per Chapter 2. All cost estimates assume the `us-east-1` region; verify current pricing in the AWS Pricing Calculator before committing, as rates change over time.

## 1.3 What You Will Build

You will deploy a complete observability pipeline with three deliverables.

**A Spring Boot application with OpenTelemetry auto-instrumentation.** The OpenTelemetry Java agent attaches via `-javaagent` at JVM startup, requiring no code changes [^51^]. It emits JVM runtime metrics — memory pool usage, garbage collection duration, thread counts, CPU utilization — following OpenTelemetry semantic conventions [^178^][^218^]. The key environment variables are:

```bash
JAVA_TOOL_OPTIONS=-javaagent:/opt/opentelemetry-javaagent.jar
OTEL_SERVICE_NAME=eb-observability-demo
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_METRICS_EXPORTER=otlp
```

The `localhost:4318` endpoint works because both containers share the Docker bridge network namespace on EB [^28^][^43^].

**An OpenTelemetry Collector sidecar.** The contrib distribution (`otel/opentelemetry-collector-contrib`) includes the `prometheusremotewrite` exporter and `sigv4auth` extension for AMP [^134^]. The sidecar is marked `essential: false` so collector crashes do not terminate the application [^72^].

**Three backend options, built sequentially.** Start with Architecture 1 (self-hosted) to verify end-to-end flow quickly. Then provision AMP and AMG workspaces (Architecture 2) with VPC endpoints and IAM roles. Finally, deploy Mimir in monolithic mode on EKS (Architecture 3) with S3 for TSDB blocks [^8^][^16^]. For Architecture 2, `sigv4auth` obtains credentials from the EC2 Instance Metadata Service automatically — no credentials in config files [^23^][^72^].

## 1.4 Prerequisites Checklist

### Local Development Environment

| Prerequisite | Minimum Version | Purpose |
|---|---|---|
| AWS CLI | 2.13+ | Manage AWS resources |
| Docker Engine | 24.0+ | Build and test container images |
| Docker Compose | 2.20+ | Validate multi-container configs |
| Java JDK | 17 (LTS) | Compile the Spring Boot application |
| Maven | 3.9+ | Build the application JAR |
| `eb` CLI | 3.21+ | Deploy to Elastic Beanstalk |

Spring Boot 3.x requires Java 17. Target `linux/amd64` for Docker images; use Buildx on Apple Silicon.

### Required IAM Permissions

The deployment principal needs the following permissions scoped to the target region and resource tags where possible:

| Service Area | Required Actions | Purpose |
|---|---|---|
| Elastic Beanstalk | `elasticbeanstalk:*` | Application and environment lifecycle |
| AMP | `aps:CreateWorkspace`, `aps:DescribeWorkspace`, `aps:ListWorkspaces`, `aps:DeleteWorkspace`, `aps:RemoteWrite`, `aps:QueryMetrics` [^71^] | Workspace management and data plane access |
| AMG | `grafana:CreateWorkspace`, `grafana:DescribeWorkspace`, `grafana:ListWorkspaces`, `grafana:DeleteWorkspace` | Workspace management |
| VPC/EC2 | `ec2:*` (or scoped to VPC resources) | Network infrastructure, security groups, VPC endpoints |
| IAM | `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PassRole` | Instance profiles and service roles |
| S3 (Architecture 3) | `s3:CreateBucket`, `s3:PutBucketPolicy` | Mimir block, ruler, and alertmanager buckets |
| EKS/ECS (Architecture 3) | `eks:*` or `ecs:*` | Mimir cluster deployment |

If you lack administrator access, ask your AWS account administrator to create a deployment role with these permissions scoped to your intended resources.

### Network Infrastructure

A VPC with at least two private subnets in different Availability Zones. Each subnet needs a route table entry pointing to a NAT gateway for outbound internet access during initial setup. After VPC endpoints are provisioned for all required AWS services, the NAT gateway can be removed if desired — all AWS service traffic will route privately through the endpoints instead. DNS resolution must be enabled (`enableDnsHostnames: true`, `enableDnsSupport: true`) because VPC endpoints rely on DNS to route service traffic to the endpoint network interfaces. Allocate at least 32 available IPs per subnet; each EB instance and each VPC endpoint network interface consumes one IP address. Chapter 2 provides a complete CloudFormation template if you need to create this infrastructure from scratch.

### Service Quotas

| Service | Default Quota | Adjustable |
|---|---|---|
| AMP workspaces per region | 10 | Yes |
| AMG workspaces per account | 5 | Yes |
| VPC endpoints per region | 225 | Yes |
| EC2 On-Demand vCPUs | Varies | Yes |

Verify with: `aws service-quotas get-aws-default-service-quota --service-code aps --quota-code L-5B2BA92D --region us-east-1`

### Cost Summary

| Architecture | Monthly Cost | Primary Cost Drivers |
|---|---|---|
| In-house Prometheus + Grafana | ~$200–400 | EC2 instances, EBS storage |
| AMP + AMG | ~$800–1,200 | Ingestion ($0.90/10M samples) [^109^], AMG licenses ($9/editor) [^25^], VPC endpoints (~$7.30/endpoint/AZ) [^172^] |
| Mimir on EKS + Grafana | ~$500–800 | EKS control plane, EC2 nodes, S3 storage |

The self-hosted architecture avoids per-sample pricing but loses data on instance replacement without persistent volumes. AMP offers the simplest operations but costs scale with ingestion volume [^109^]. Mimir delivers the best cost profile at high volume but requires 0.5–2 FTE for cluster management [^77^][^58^]. S3 gateway endpoints are free; interface endpoints cost ~$0.01/hour per AZ plus $0.01/GB processed [^172^][^187^].

With prerequisites verified, proceed to Chapter 2 to build the network foundation.
