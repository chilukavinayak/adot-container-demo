# Complete Observability Guide for AWS Elastic Beanstalk

## Java Application Metrics with OpenTelemetry, Prometheus, Grafana, Amazon Managed Service for Prometheus, Amazon Managed Grafana, and Grafana Mimir

**Version**: 1.0  
**Date**: April 2026  
**Classification**: Technical Implementation Guide  
**Target Audience**: DevOps Engineers, Platform Engineers, SRE Teams  

---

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

---

# 2. Security-First Network Foundation

Every observability pipeline begins with a network that can carry telemetry data without ever exposing a packet to the public internet. This chapter constructs that foundation: a VPC (Virtual Private Cloud) architecture in which Elastic Beanstalk (EB) instances, the OpenTelemetry collector sidecars, and every downstream AWS managed service communicate exclusively through AWS PrivateLink VPC endpoints. No NAT (Network Address Translation) Gateway, no internet gateway, no public IP addresses on instances. The result is a network that automated security assessment tools classify as fully private, with zero resources flagged as publicly accessible.

The three architectures presented later in this guide—the in-house Prometheus stack, the AMP (Amazon Managed Prometheus) plus AMG (Amazon Managed Grafana) managed pipeline, and the Mimir hybrid backend—all mount on top of the network built here. Establishing this common substrate first eliminates the need to repeat VPC, endpoint, and IAM (Identity and Access Management) configuration in each architecture chapter and guarantees that security is inherited rather than re-implemented.

## 2.1 VPC Architecture for Private-Only Observability

### 2.1.1 VPC Design: Private Subnets Only

The VPC uses a CIDR block of at least `/22` (1,024 host addresses) to accommodate EB instances, VPC endpoint elastic network interfaces (ENIs), and future expansion. Two or more private subnets are provisioned, each in a distinct Availability Zone (AZ):

| Subnet | AZ | CIDR | Purpose |
|--------|----|------|---------|
| `private-1a` | `us-east-1a` | `10.0.0.0/24` | EB instances, VPC endpoint ENIs |
| `private-1b` | `us-east-1b` | `10.0.1.0/24` | EB instances, VPC endpoint ENIs |

The EB environment uses `AssociatePublicIpAddress: false`, and the Application Load Balancer uses `ELBScheme: internal` [^32^][^152^]. Both the EC2 instances and the load balancer receive only private IP addresses. Without a route to an internet gateway or NAT gateway in the private subnet route tables, traffic destined for addresses outside the VPC is forced through VPC endpoints or dropped.

DNS resolution must work entirely inside the VPC. Each AWS service endpoint name—for example `aps-workspaces.us-east-1.amazonaws.com`—must resolve to the private IP of its VPC endpoint ENI. This requires enabling DNS hostnames and DNS resolution on the VPC and enabling private DNS names on every interface endpoint [^32^].

### 2.1.2 DNS Hostnames and Resolution

Both `enableDnsHostnames` and `enableDnsSupport` must be `true` on the VPC. Without them, the AWS-managed private hosted zones that map service DNS names to VPC endpoint ENI IPs are not activated [^32^]. Verify and update:

```bash
aws ec2 describe-vpc-attribute --vpc-id vpc-xxxxxxxx --attribute enableDnsHostnames
aws ec2 describe-vpc-attribute --vpc-id vpc-xxxxxxxx --attribute enableDnsSupport

# If either returns Value: false
aws ec2 modify-vpc-attribute --vpc-id vpc-xxxxxxxx --enable-dns-hostnames
aws ec2 modify-vpc-attribute --vpc-id vpc-xxxxxxxx --enable-dns-support
```

### 2.1.3 Internal Application Load Balancer

The internal ALB serves application traffic from within the VPC. Metrics endpoints on `localhost:9090`, `localhost:4317`, or port `3000` must never be exposed through this load balancer. The `.ebextensions/private-vpc.config` that pins the environment to this architecture is:

```yaml
option_settings:
  aws:ec2:vpc:
    VPCId: vpc-xxxxxxxx
    Subnets: subnet-private1a,subnet-private1b
    ELBSubnets: subnet-private1a,subnet-private1b
    ELBScheme: internal
    AssociatePublicIpAddress: false
  aws:elasticbeanstalk:environment:
    LoadBalancerType: application
    EnvironmentType: LoadBalanced
  aws:autoscaling:launchconfiguration:
    SecurityGroups: sg-eb-instances
    IamInstanceProfile: aws-elasticbeanstalk-ec2-role
    DisableIMDSv1: true
```

`DisableIMDSv1: true` forces Instance Metadata Service Version 2 (IMDSv2), which requires session-oriented token retrieval and mitigates Server-Side Request Forgery (SSRF) attacks that could extract IAM role credentials from the instance metadata endpoint [^32^].

## 2.2 VPC Endpoints Required for Zero-Internet Deployment

VPC endpoints come in two types: interface endpoints and gateway endpoints. Interface endpoints are powered by AWS PrivateLink and appear as ENIs with private IP addresses inside your subnets [^172^]. Gateway endpoints are targets in your route table that route traffic to S3 or DynamoDB without ever leaving the AWS network; they have no ENIs, no security groups, and no hourly charge [^172^].

For this deployment, all AWS service access traverses one of these endpoint types. The complete list is shown in Table 1.

**Table 1: VPC Endpoints for Private Elastic Beanstalk Observability**

| Service | Endpoint Type | Service Name | Purpose |
|---------|--------------|--------------|---------|
| Elastic Beanstalk | Interface | `com.amazonaws.{region}.elasticbeanstalk` | Control plane communication between EB service and instances [^32^] |
| EB Health | Interface | `com.amazonaws.{region}.elasticbeanstalk-health` | Health status reporting from instances to EB [^32^] |
| CloudFormation | Interface | `com.amazonaws.{region}.cloudformation` | Stack management during environment updates [^32^] |
| CloudWatch Logs | Interface | `com.amazonaws.{region}.logs` | Log streaming from Fluent Bit/CloudWatch agent [^152^] |
| SQS | Interface | `com.amazonaws.{region}.sqs` | Worker tier queue access and EB event streaming [^32^] |
| ECR API | Interface | `com.amazonaws.{region}.ecr.api` | Docker registry authentication and metadata [^32^] |
| ECR Docker | Interface | `com.amazonaws.{region}.ecr.dkr` | Docker image layer pulls [^32^] |
| S3 | Gateway | `com.amazonaws.{region}.s3` | EB source bundles, Mimir block storage, AMG/AMP backups [^152^] |
| Systems Manager | Interface | `com.amazonaws.{region}.ssm` | SSM Agent communication for Session Manager [^195^] |
| EC2 Messages | Interface | `com.amazonaws.{region}.ec2messages` | SSM Run Command and message routing [^195^] |
| SSM Messages | Interface | `com.amazonaws.{region}.ssmmessages` | Session Manager session tunnels [^195^] |
| AMP Workspaces | Interface | `com.amazonaws.{region}.aps-workspaces` | Prometheus remote_write ingestion and PromQL queries [^91^] |
| AMG Workspace | Interface | `com.amazonaws.{region}.grafana-workspace` | AMG workspace console and API access [^145^] |

The endpoints in Table 1 fall into four functional groups. Rows 1–7 are mandatory for any EB Docker-platform environment to deploy, pull images from Amazon ECR (Elastic Container Registry), report health, and stream logs without internet connectivity [^32^][^152^]. Omitting any of these seven endpoints causes deployment failures: the EB service cannot reach instances, or instances cannot reach ECR, through the private network.

Row 8 is the S3 gateway endpoint, which carries no hourly charge and handles source bundle storage and long-term metric block storage for Mimir and AMP architectures [^172^]. Gateway endpoints use prefix lists in route tables rather than ENIs, so they do not consume subnet IP addresses.

Rows 9–11 enable AWS Systems Manager Session Manager for shell access without a bastion host. The three endpoints (`ssm`, `ec2messages`, `ssmmessages`) establish encrypted HTTPS tunnels from the instance outbound to the endpoint ENIs [^195^]. No inbound security group rules are needed for Session Manager.

Rows 12–13 are the observability-specific endpoints. The `aps-workspaces` endpoint is the PrivateLink entry point for AMP remote write; all metric samples traverse it when using the AMP architecture [^91^]. The `grafana-workspace` endpoint provides private AMG console and API access [^145^]. Creating both in the shared foundation VPC means any architecture variant can use them without additional network changes.

Each interface endpoint costs approximately $0.01 per AZ per hour (about $7.30/month per AZ) plus $0.01 per GB processed [^172^]. For 11 interface endpoints across 2 AZs, the baseline is approximately $160.60/month before data charges. The S3 gateway endpoint is free [^172^]. At high metric volumes, this architecture remains cheaper than NAT Gateway, which costs roughly $32.40 per AZ per month plus $0.045 per GB and requires an internet gateway.

### 2.2.1 Gateway Endpoint Route Table Configuration

The S3 gateway endpoint must be associated with the route tables for each private subnet. After creation, the route table contains:

```
Destination                    Target
-----------                    ------
10.0.0.0/16    (VPC CIDR)     local
pl-xxxxxxxx    (S3 prefix)    vpce-xxxxxxxx
```

The prefix list ID (`pl-xxxxxxxx`) represents the AWS-managed IP ranges for S3 in the region. Any traffic destined for those ranges is routed to the gateway endpoint instead of the internet. Because the private subnets have no `0.0.0.0/0` route, any attempt to reach an address outside the VPC that is not covered by a prefix list is dropped at the route table level.

### 2.2.2 Private DNS on Interface Endpoints

Every interface endpoint in Table 1 must be created with `PrivateDnsEnabled: true`. This setting creates a Route 53 private hosted zone in the VPC that overrides the public DNS resolution for the service. For example, `aps-workspaces.us-east-1.amazonaws.com` resolves to the private IP of the endpoint ENI within the VPC, while external queries continue to resolve to the public service IPs [^91^]. This dual-resolution mechanism means no application configuration changes are needed—the same endpoint URL works in both public and private environments.

### 2.2.3 Optional Systems Manager Endpoints

For Session Manager access without bastion hosts, create the three SSM endpoints with the same security group and subnet configuration as the other interface endpoints. The SSM Agent on each EB instance (pre-installed on Amazon Linux 2023) establishes an outbound HTTPS connection to `ssm.{region}.amazonaws.com` and maintains it as a persistent WebSocket tunnel [^195^]. When an administrator initiates a session, AWS routes the traffic through this existing tunnel, which is why no inbound port needs to be open on the instance security group.

## 2.3 Security Group Design

Security groups in this architecture enforce a least-privilege network model: every inbound rule specifies an exact source security group or CIDR block, and no rule uses `0.0.0.0/0` as a source. Outbound rules are similarly restricted. Table 2 defines the three security groups and their rules.

**Table 2: Security Group Rules for Observability Infrastructure**

| Security Group | Direction | Protocol | Port | Source | Purpose |
|----------------|-----------|----------|------|--------|---------|
| `sg-eb-instances` | Inbound | TCP | 80 | `sg-alb-internal` | HTTP application traffic from ALB [^32^] |
| `sg-eb-instances` | Inbound | TCP | 8080 | `sg-eb-instances` (self) | Inter-container traffic on shared host [^30^] |
| `sg-eb-instances` | Outbound | TCP | 443 | `10.0.0.0/16` (VPC CIDR) | HTTPS to VPC endpoints for AWS service access [^152^] |
| `sg-vpc-endpoints` | Inbound | TCP | 443 | `sg-eb-instances` | HTTPS from EB instances to endpoint ENIs [^32^] |
| `sg-vpc-endpoints` | Inbound | TCP | 443 | `sg-eb-instances` | HTTPS from EB instances to SSM endpoints [^195^] |
| `sg-grafana` | Inbound | TCP | 3000 | `10.100.0.0/22` (corporate/VPN CIDR) | Grafana web UI from authorized network only [^25^] |
| `sg-grafana` | Outbound | TCP | 443 | `sg-vpc-endpoints` | Queries to AMP via `aps-workspaces` endpoint [^91^] |

The security group model in Table 2 uses a referral-based access pattern. The `sg-eb-instances` inbound rule on port 80 accepts traffic only from `sg-alb-internal`: even if an attacker discovers the private IP of an EB instance, they cannot reach the application port without compromising the load balancer first. The self-referencing rule on port 8080 lets the application and OpenTelemetry collector sidecar communicate via `localhost` without exposing that port to the VPC [^30^].

The `sg-vpc-endpoints` group is the most security-critical. Its inbound rule accepts HTTPS only from `sg-eb-instances`. If another VPC resource—a development EC2 instance in a different subnet, for example—tries to reach the AMP endpoint, the connection is rejected at the ENI level. The security group on an interface endpoint controls traffic to the endpoint ENIs from within the VPC; the AWS service itself never initiates connections back into the VPC through the endpoint [^171^].

The `sg-grafana` group is only required for Architecture 1 (in-house Grafana). Port 3000 is restricted to the corporate VPN CIDR. No `0.0.0.0/0` ingress means automated security scanners will not flag the resource as publicly accessible. If AMG is used, this security group is unnecessary because AMG access is controlled through its own network access control settings and VPC endpoint restrictions [^146^].

A common error is setting the VPC endpoint security group source to the VPC CIDR (`10.0.0.0/16`) rather than `sg-eb-instances`. While functionally correct, this widens the attack surface to any compromised resource in any subnet. The security-group-referencing approach confines access to only those resources explicitly carrying `sg-eb-instances`, which is least privilege at the network layer.

## 2.4 IAM Roles and Policies

EB EC2 instances assume an IAM role through an instance profile. All AWS API calls—including ECR authentication, CloudWatch log publication, and AMP remote write—are signed with temporary credentials from this role. No access keys or long-lived credentials are stored in containers [^137^].

### 2.4.1 EC2 Instance Profile for Elastic Beanstalk

AWS no longer auto-creates the `aws-elasticbeanstalk-ec2-role` instance profile for new accounts [^190^]. Create it manually:

```bash
# Trust policy
cat > trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role --role-name aws-elasticbeanstalk-ec2-role \
  --assume-role-policy-document file://trust-policy.json

aws iam attach-role-policy --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier
aws iam attach-role-policy --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
aws iam attach-role-policy --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

aws iam create-instance-profile --instance-profile-name aws-elasticbeanstalk-ec2-role
aws iam add-role-to-instance-profile --instance-profile-name aws-elasticbeanstalk-ec2-role \
  --role-name aws-elasticbeanstalk-ec2-role
```

The `AWSElasticBeanstalkWebTier` policy grants EB environment management, health reporting, and SQS permissions [^164^]. The `AmazonEC2ContainerRegistryReadOnly` policy provides `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, and `ecr:BatchGetImage` for pulling container images [^164^]. `CloudWatchLogsFullAccess` enables log stream creation and event publication.

### 2.4.2 AMP Write Policy

For Architecture 2 (AMP+AMG) and Architecture 3 (Mimir querying AMP), the instance role needs `aps:RemoteWrite` scoped to the workspace ARN; no wildcard (`*`) is permitted on the resource.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMPRemoteWrite",
      "Effect": "Allow",
      "Action": "aps:RemoteWrite",
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

The OpenTelemetry collector's SigV4 extension automatically retrieves temporary credentials from the instance metadata service and signs each request; no access key configuration is required [^137^].

### 2.4.3 AMP Query Policy

If the EB instance runs a Prometheus server or Grafana that queries AMP directly, add a separate read-only statement:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMPQuery",
      "Effect": "Allow",
      "Action": [
        "aps:QueryMetrics",
        "aps:GetSeries",
        "aps:GetLabels",
        "aps:GetMetricMetadata"
      ],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

Separating write and query permissions ensures ingestion pipelines do not have query access unless explicitly required. The collector needs only `aps:RemoteWrite`; Grafana needs only the query actions [^71^].

### 2.4.4 AMG Access Policy

For workspace administrators who manage AMG through the AWS CLI, API, or console, a least-privilege policy restricts actions to workspace management only. Table 3 lists the IAM actions for AMG and their access levels.

**Table 3: IAM Actions for Amazon Managed Grafana Workspace Administration**

| Action | Access Level | Purpose |
|--------|-------------|---------|
| `grafana:DescribeWorkspace` | Read | View workspace details and status [^147^] |
| `grafana:DescribeWorkspaceAuthentication` | Read | View SAML/SSO configuration [^147^] |
| `grafana:ListWorkspaces` | List | Enumerate workspaces in account [^147^] |
| `grafana:UpdateWorkspace` | Write | Modify workspace settings [^147^] |
| `grafana:UpdateWorkspaceAuthentication` | Write | Configure SAML or AWS SSO identity sources [^147^] |
| `grafana:UpdatePermissions` | Permissions | Assign Admin/Editor/Viewer roles to users [^147^] |
| `grafana:ListPermissions` | Permissions | List current workspace permissions [^147^] |
| `grafana:CreateWorkspaceApiKey` | Write | Create API keys for programmatic Grafana access [^147^] |
| `grafana:TagResource` | Tagging | Apply cost-allocation and ownership tags [^148^] |

Table 3 draws from the full set of 25+ IAM actions available for Amazon Managed Grafana [^147^]. The `grafana:UpdatePermissions` action is particularly sensitive because it controls access to dashboards and data sources; restrict it to senior platform engineers. `grafana:CreateWorkspaceApiKey` enables service-to-service authentication and should not be granted to human users unless they need to rotate keys.

A least-privilege policy for AMG administrators, scoped to a specific workspace:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMGWorkspaceAdmin",
      "Effect": "Allow",
      "Action": [
        "grafana:DescribeWorkspace",
        "grafana:DescribeWorkspaceAuthentication",
        "grafana:ListWorkspaces",
        "grafana:UpdateWorkspace",
        "grafana:UpdateWorkspaceAuthentication",
        "grafana:UpdatePermissions",
        "grafana:ListPermissions",
        "grafana:CreateWorkspaceApiKey",
        "grafana:TagResource",
        "grafana:UntagResource",
        "grafana:ListTagsForResource"
      ],
      "Resource": "arn:aws:grafana:us-east-1:123456789012:/workspaces/g-abc123def456"
    }
  ]
}
```

The AMG workspace also needs a resource policy on the AMP workspace allowing the Grafana service principal to query. This is a resource-level policy, not an IAM identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "grafana.amazonaws.com" },
      "Action": ["aps:QueryMetrics","aps:GetSeries","aps:GetLabels","aps:GetMetricMetadata"],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

With `SERVICE_MANAGED` permission type in AMG, the console automates creation of this resource policy [^25^]. For `CUSTOMER_MANAGED`, create it explicitly.

## 2.5 Network Validation

Four validation checks confirm the zero-internet architecture is correctly implemented.

### 2.5.1 Verify Endpoint Connectivity

Confirm every interface endpoint is `available`:

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx \
  --query 'VpcEndpoints[*].[ServiceName,State,VpcEndpointId]' --output table
```

All rows must show `available`. If any is `pending` or `rejected`, check that DNS hostnames and DNS support are enabled on the VPC and that the security group exists in the same VPC [^32^].

### 2.5.2 Confirm No Internet Route in Private Subnets

Verify no `0.0.0.0/0` route exists in private subnet route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-private1a \
  --query 'RouteTables[*].Routes[*].[DestinationCidrBlock,GatewayId,NatGatewayId]'
```

The only non-local routes should be S3 prefix lists targeting the gateway endpoint. The absence of `igw-xxxxxxxx` or `nat-xxxxxxxx` confirms traffic cannot reach the public internet [^152^].

### 2.5.3 Validate Security Group Rules

Confirm no `0.0.0.0/0` ingress exists:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-eb-instances sg-vpc-endpoints sg-grafana \
  --query 'SecurityGroups[*].[GroupName,IpPermissions[*].[FromPort,IpRanges[*].CidrIp]]'
```

Any `0.0.0.0/0` in `IpPermissions` indicates a publicly accessible port and must be removed.

### 2.5.4 Test AMP Private Connectivity

From an EB instance (via Session Manager), verify the AMP endpoint resolves to a private IP:

```bash
nslookup aps-workspaces.us-east-1.amazonaws.com
# Expected: 10.x.x.x address

aws amp list-workspaces --region us-east-1
# Expected: workspace list, no timeout
```

If `nslookup` returns a public IP, the VPC endpoint private DNS is misconfigured. Verify `PrivateDnsEnabled` is `true` on the `aps-workspaces` endpoint [^91^].

This architecture—two private subnets, thirteen VPC endpoints, three security groups, and scoped IAM policies—provides the private substrate that the remaining chapters build upon. When the Java application with its OpenTelemetry sidecar deploys in Chapter 3, it inherits this network: all telemetry flows through VPC endpoint ENIs, all AWS API calls are IAM-authenticated, and no packet traverses the public internet.

```mermaid
flowchart TB
    subgraph VPC["VPC 10.0.0.0/16"]
        direction TB
        subgraph AZ1["AZ: us-east-1a"]
            PS1["Private Subnet 10.0.0.0/24"]
            EB1["EB Instance<br/>docker-compose<br/>(app + OTel collector)"]
            ENI1["VPC Endpoint ENIs"]
        end
        subgraph AZ2["AZ: us-east-1b"]
            PS2["Private Subnet 10.0.1.0/24"]
            EB2["EB Instance<br/>docker-compose<br/>(app + OTel collector)"]
            ENI2["VPC Endpoint ENIs"]
        end
        subgraph Endpoints["VPC Endpoints (PrivateLink)"]
            EB_EP["elasticbeanstalk"]
            ECR_EP["ecr.api + ecr.dkr"]
            LOGS_EP["logs"]
            APS_EP["aps-workspaces"]
            AMG_EP["grafana-workspace"]
            SSM_EP["ssm + ssmmessages"]
        end
        ALB["Internal ALB<br/>(ELBScheme: internal)"]
        S3_GW["S3 Gateway Endpoint"]
    end
    AWS["AWS Managed Services"]

    ALB --> EB1
    ALB --> EB2
    EB1 --> ENI1
    EB2 --> ENI2
    EB1 -.->|"Source bundles"| S3_GW
    EB2 -.->|"Source bundles"| S3_GW
    ENI1 --> Endpoints
    ENI2 --> Endpoints
    Endpoints --> AWS
    S3_GW -->|"Block storage"| AWS

    style VPC fill:#f5f5f5,stroke:#4A5568
    style AZ1 fill:#e8e8e8,stroke:#6B7B8D
    style AZ2 fill:#e8e8e8,stroke:#6B7B8D
    style Endpoints fill:#d0d0d0,stroke:#5C6E7F
    style AWS fill:#ffffff,stroke:#3D4F5F,stroke-dasharray: 5 5
```

---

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

---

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

---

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

---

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

---

## 7. Architecture 3 — Grafana Mimir as Centralized Backend

The third architecture pattern installs Grafana Mimir on Amazon EKS (or alternatively ECS) as a self-hosted, horizontally scalable metrics backend, while the Java application and OpenTelemetry Collector remain on Elastic Beanstalk. This arrangement gives teams full control over ingestion costs at high volume, supports retention periods measured in years via Amazon S3 lifecycle policies, and offers native multi-tenancy for platform teams that serve multiple engineering groups from a single cluster. The trade-off is operational complexity: a Mimir cluster requires Kubernetes or container expertise, regular capacity planning, and proactive monitoring of its own component health [^85^].

This chapter assumes the reader has already instrumented the Java application with the OpenTelemetry Java agent and configured the collector sidecar as described in Chapters 4 and 5. The only changes required for Architecture 3 are the collector's exporter endpoint (pointing to Mimir instead of Amazon Managed Service for Prometheus) and the Grafana datasource configuration. The path to a production Mimir deployment is presented in three stages: deciding whether Mimir is the right choice, deploying it on EKS with Helm, and connecting the EB-based application to it.

---

### 7.1 When to Choose Mimir Over AMP

Amazon Managed Service for Prometheus (AMP) is the correct default for most teams: it eliminates backend operations entirely and scales automatically. However, three conditions make self-hosted Mimir the more rational choice despite the additional operational burden.

#### 7.1.1 Cost Crossover at High Ingestion Volume

AMP pricing is tiered per sample ingested. As of the latest published rates, the first 2 billion samples per month cost $0.90 per 10 million samples, the next 250 billion cost $0.35 per 10 million, and ingestion beyond 252 billion samples costs $0.16 per 10 million [^109^]. Additional charges apply for stored metric data at $0.03 per GB-month and for query samples processed at $0.10 per billion samples [^109^].

At 50,000 samples per second sustained (approximately 130 billion samples per month), AMP ingestion alone costs roughly $3,900 per month [^58^]. At that same volume, a self-hosted Mimir deployment on a 3-node EKS cluster with S3 for long-term storage typically costs between $500 and $800 per month in infrastructure, plus the time of the engineers who operate it [^58^]. The crossover point where Mimir becomes cheaper depends on instance pricing and S3 usage, but experience across multiple production deployments places it between 500,000 and 2 million active series, or roughly 50,000 samples per second of sustained ingestion. Below that volume, AMP's operational simplicity justifies the per-sample premium. Above it, the linear scaling of AMP pricing eventually outweighs the fixed infrastructure cost of an EKS-based Mimir cluster.

#### 7.1.2 Retention Beyond the AMP Default

AMP stores metric data for 150 days by default. Extended retention is available at additional cost, but the pricing model treats storage as a metered resource tied to the managed service [^128^]. Mimir, by contrast, stores TSDB blocks in an S3 bucket that the team controls directly. S3 lifecycle policies can transition blocks to Infrequent Access after 30 days, to Glacier after 90 days, and expire them after any arbitrary period — measured in years if necessary [^10^]. The compactor component enforces retention through the `compactor_blocks_retention_period` setting, which is specified as a duration string such as `8760h` for one year [^1^]. This makes Mimir the better fit for organizations with compliance requirements that mandate multi-year metrics retention.

#### 7.1.3 Multi-Tenancy for Platform Teams

Mimir supports native multi-tenancy: every write request carries an `X-Scope-OrgID` header that identifies the tenant, and each tenant's data is isolated at the storage layer [^12^]. A platform team running a centralized observability service can ingest metrics from ten distinct engineering groups into a single Mimir cluster, with each group seeing only its own data. Queries across tenants are also supported via tenant federation when global dashboards are required. AMP offers workspace-level isolation, but each workspace is a separate managed resource with its own endpoint and cost stream. For organizations that need to isolate dozens of teams, Mimir's header-based tenancy is operationally simpler and more cost-effective than managing a corresponding number of AMP workspaces.

---

### 7.2 Mimir Deployment Options on AWS

Grafana Mimir is distributed as a single binary. The `-target` parameter determines which component or components run in a given process [^8^]. On AWS, three deployment patterns are possible; this section explains which one the guide recommends and why.

#### 7.2.1 Recommended: EKS with the Official Helm Chart

The `mimir-distributed` Helm chart from Grafana deploys Mimir in microservices mode on Kubernetes [^18^]. Each component — distributor, ingester, querier, query-frontend, store-gateway, compactor, ruler, and optional alertmanager — runs as a separate StatefulSet or Deployment, enabling independent scaling and failure domains. For teams that do not yet need microservices complexity, the same chart supports monolithic mode (`-target=all`) with a smaller resource footprint [^8^]. The Helm chart handles service discovery via Kubernetes DNS, persistent volume claims for stateful components, and the memberlist gossip ring configuration that replaces an external Consul or etcd dependency [^57^]. This is the path documented in Section 7.3.

#### 7.2.2 Alternative: ECS with Monolithic Mode

For teams without Kubernetes expertise, Mimir can run as a single ECS service in monolithic mode with an S3 backend. Amazon ECS Service Connect provides service discovery, and an Application Load Balancer handles ingress from the EB VPC. The limitation is that monolithic mode cannot scale individual components independently: if the ingester needs more memory, the entire task definition must be resized, which also scales the querier, compactor, and all other co-located components [^8^]. This pattern is practical for workloads below one million active series and teams that prefer ECS operational semantics. The configuration is a subset of the EKS path: the same S3 buckets, the same IRSA model (via ECS task roles), and the same Mimir configuration file, but with a single ECS task definition instead of a Helm release.

#### 7.2.3 Not Recommended: Mimir Directly on the EB Docker Platform

Running Mimir on Elastic Beanstalk's multi-container Docker platform is not recommended. The EB Docker platform provides Docker Compose orchestration on a single EC2 instance or Auto Scaling Group, but it lacks the service discovery, persistent volume management, and rolling update semantics that Mimir requires in microservices mode. Monolithic mode would function in principle, but the loss of an entire EB instance (for example, during a platform update or Auto Scaling replacement) would also discard the local TSDB head block and any data not yet uploaded to S3, creating gaps in the metrics stream. Mimir belongs on a container platform designed for stateful distributed workloads: EKS or ECS.

---

### 7.3 EKS Deployment with Helm (Recommended Path)

This section walks through the complete deployment of Mimir on a new or existing EKS cluster, using the official Helm chart in monolithic mode for simplicity. Teams that outgrow monolithic mode can transition to microservices by changing Helm values rather than redesigning the architecture.

#### 7.3.1 Cluster Requirements

The minimum viable EKS cluster for a monolithic Mimir deployment serving metrics from Elastic Beanstalk consists of three nodes running `t3.large` instances (2 vCPU, 8 GiB memory each) spread across three availability zones. This provides sufficient headroom for the Mimir process, the nginx gateway, and cluster-level services such CoreDNS and the AWS VPC CNI. The nodes must be deployed in private subnets with outbound internet access via NAT Gateway or VPC endpoints for ECR image pulls and S3 API calls. IAM Roles for Service Accounts (IRSA) must be enabled on the cluster so that Mimir pods can assume an IAM role for S3 access without static credentials [^11^].

To verify IRSA is enabled:

```bash
aws eks describe-cluster --name $CLUSTER_NAME --query 'cluster.identity.oidc.issuer'
```

If this returns an OIDC issuer URL, IRSA is available.

#### 7.3.2 S3 Backend Setup

Create three separate S3 buckets before deploying Mimir. The blocks, ruler, and alertmanager stores must not share a bucket or prefix; Mimir will fail to start if they overlap [^10^].

```bash
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Blocks storage — the largest bucket, holds TSDB blocks
aws s3 mb s3://mimir-blocks-${ACCOUNT_ID}-${REGION}

# Ruler storage — recording and alerting rule definitions
aws s3 mb s3://mimir-ruler-${ACCOUNT_ID}-${REGION}

# Alertmanager storage — alertmanager state and silences
aws s3 mb s3://mimir-alertmanager-${ACCOUNT_ID}-${REGION}
```

Apply lifecycle policies to the blocks bucket to manage long-term cost. The following example transitions blocks to S3 Standard-Infrequent Access after 30 days and to S3 Glacier Flexible Retrieval after 180 days:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket mimir-blocks-${ACCOUNT_ID}-${REGION} \
  --lifecycle-configuration file://lifecycle.json
```

Where `lifecycle.json` contains:

```json
{
  "Rules": [
    {
      "ID": "mimir-blocks-transition",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 180, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 2555 }
    }
  ]
}
```

The 2,555-day expiration (seven years) can be adjusted to match organizational retention requirements. Ruler and alertmanager buckets typically remain small and do not require aggressive lifecycle policies.

#### 7.3.3 IRSA Role and IAM Policy

Create an IAM policy that grants Mimir the S3 actions it requires:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::mimir-blocks-*",
        "arn:aws:s3:::mimir-blocks-*/*",
        "arn:aws:s3:::mimir-ruler-*",
        "arn:aws:s3:::mimir-ruler-*/*",
        "arn:aws:s3:::mimir-alertmanager-*",
        "arn:aws:s3:::mimir-alertmanager-*/*"
      ],
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ]
    }
  ]
}
```

Create the IAM role with a trust policy that allows the Mimir service account in the EKS cluster to assume it via IRSA. Annotate the Kubernetes service account with the role ARN. The Helm values in Section 7.3.4 include this annotation.

#### 7.3.4 Helm Values Override

The following `values-mimir.yaml` configures monolithic mode with S3 backends, IRSA authentication, memberlist-based ring discovery, and resource limits appropriate for a `t3.large`-based cluster. This file is the complete override; no other configuration is required to produce a working deployment.

```yaml
# values-mimir.yaml — Monolithic Mimir on EKS with S3 (IRSA)
# Helm chart: grafana/mimir-distributed

mimir:
  structuredConfig:
    # Target 'all' runs distributor, ingester, querier, query-frontend,
    # store-gateway, compactor, ruler, and alertmanager in one process.
    target: all

    # Disable multi-tenancy for a single-team setup.
    # Set to true and add X-Scope-OrgID headers when serving multiple tenants.
    multitenancy_enabled: false

    # Common S3 storage configuration — credentials provided by IRSA.
    common:
      storage:
        backend: s3
        s3:
          endpoint: s3.us-east-1.amazonaws.com
          region: us-east-1
          # IRSA injects temporary credentials; no static keys required.

    blocks_storage:
      backend: s3
      s3:
        bucket_name: mimir-blocks-<ACCOUNT_ID>-us-east-1
      tsdb:
        dir: /data/tsdb
        block_ranges_period: [2h]
        retention_period: 6h
      bucket_store:
        sync_dir: /data/tsdb-sync

    ruler_storage:
      backend: s3
      s3:
        bucket_name: mimir-ruler-<ACCOUNT_ID>-us-east-1

    alertmanager_storage:
      backend: s3
      s3:
        bucket_name: mimir-alertmanager-<ACCOUNT_ID>-us-east-1

    # Compactor workspace and retention enforcement.
    compactor:
      data_dir: /data
      # Retain blocks for 1 year (8760 hours). Adjust as needed.
      sharding_ring:
        kvstore:
          store: memberlist

    limits:
      compactor_blocks_retention_period: 8760h
      ingestion_rate: 100000
      max_global_series_per_user: 0
      max_global_series_per_metric: 0
      max_label_names_per_series: 40

    # Memberlist gossip ring — uses Kubernetes headless service DNS.
    memberlist:
      abort_if_cluster_join_fails: false
      compression_enabled: true
      bind_port: 7946
      join_members:
        - dns+mimir-gossip-ring.mimir.svc.cluster.local:7946

    # Query-frontend tuning for Grafana dashboard workloads.
    frontend:
      align_queries_with_step: true
      log_queries_longer_than: 10s
      cache_results: true

    # Server limits to handle bursty writes from multiple EB instances.
    server:
      log_level: info
      http_listen_port: 8080
      grpc_server_max_concurrent_streams: 1000
      grpc_server_max_recv_msg_size: 104857600
      grpc_server_max_send_msg_size: 104857600

    # Ingester ring settings for single-zone monolithic mode.
    ingester:
      ring:
        final_sleep: 0s
        num_tokens: 512
        replication_factor: 1
      instance_limits:
        max_ingestion_rate: 0

    # Distributor forwarding to local ingester.
    distributor:
      ring:
        instance_addr: 127.0.0.1
        kvstore:
          store: memberlist

    # Store-gateway and ruler ring participation.
    store_gateway:
      sharding_ring:
        kvstore:
          store: memberlist
        replication_factor: 1

    ruler:
      ring:
        kvstore:
          store: memberlist
        replication_factor: 1
      alertmanager_url: http://localhost:8080/alertmanager

# Disable the bundled MinIO chart — using S3 instead.
minio:
  enabled: false

# Service account annotated for IRSA.
serviceAccount:
  create: true
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/mimir-s3-access-role

# Deploy a single monolithic replica. Increase to 2-3 for HA behind
# the nginx gateway once the initial deployment is stable.
ingester:
  replicas: 1
  persistentVolume:
    enabled: true
    size: 50Gi

# The nginx gateway provides a single endpoint for reads and writes.
nginx:
  enabled: true
  replicas: 1

# Gateway component (alternative to nginx; only one is needed).
gateway:
  enabled: false

# Resource requests and limits sized for t3.large nodes.
ingester:
  resources:
    requests:
      cpu: 1000m
      memory: 2Gi
    limits:
      cpu: 1500m
      memory: 3Gi

# Disable components that are bundled into the monolithic target.
distributor:
  enabled: false
querier:
  enabled: false
query_frontend:
  enabled: false
store_gateway:
  enabled: false
compactor:
  enabled: false
ruler:
  enabled: false
alertmanager:
  enabled: false
```

Deploy with Helm:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm upgrade --install mimir grafana/mimir-distributed \
  --namespace mimir --create-namespace \
  --values values-mimir.yaml \
  --wait
```

Wait for the ingester pod to become ready. The first startup may take one to two minutes as Mimir initializes the local TSDB and verifies S3 connectivity.

#### 7.3.5 Internal ALB for Cross-VPC Access

Elastic Beanstalk instances in a separate VPC (or the same VPC in a different subnet range) reach Mimir through an internal Application Load Balancer. The ALB must be configured as internal-only, with a security group that allows ingress only from the EB VPC CIDR block on port 80 or 443. Do not expose the Mimir endpoint to the public internet.

```bash
aws elbv2 create-load-balancer \
  --name mimir-internal-alb \
  --type application \
  --scheme internal \
  --subnets subnet-private-1a subnet-private-1b \
  --security-groups sg-mimir-internal-only
```

The ALB target group points to the nginx service NodePort or, if using the AWS Load Balancer Controller, to the nginx pods directly via TargetGroupBinding. The exact target group configuration depends on whether the cluster uses the AWS Load Balancer Controller or the in-tree Kubernetes service controller; either pattern is valid.

---

### 7.4 Collector Configuration for Mimir

The OpenTelemetry Collector configuration for Mimir differs from the AMP configuration in two respects only: the exporter endpoint URL changes from the AMP workspace remote-write URL to the Mimir push gateway, and the `sigv4auth` extension is removed because Mimir does not use AWS Signature Version 4 authentication. If Mimir has no authentication enabled (the default in monolithic mode with `multitenancy_enabled: false`), the collector sends standard HTTP POST requests to the remote write endpoint.

#### 7.4.1 Endpoint Configuration

Within the EKS cluster, the Mimir nginx gateway is reachable at `http://mimir-nginx.mimir.svc.cluster.local/api/v1/push`. From Elastic Beanstalk instances outside the cluster, use the internal ALB DNS name: `http://mimir-internal-alb.<REGION>.elb.amazonaws.com/api/v1/push` [^56^].

The following collector configuration replaces the AMP-specific exporter section while retaining all processors and receivers unchanged. The `sigv4auth` extension has been removed entirely.

```yaml
# otel-collector-config-mimir.yaml
# OpenTelemetry Collector sidecar for EB — writing to Mimir (no SigV4)

extensions:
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

  batch:
    timeout: 10s
    send_batch_size: 1000
    send_batch_max_size: 1500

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

  filter/drop_noisy:
    metrics:
      exclude:
        match_type: regexp
        metric_names:
          - ".*\\.user_id"
          - ".*\\.request_id"
          - ".*\\.trace_id"

exporters:
  prometheusremotewrite/mimir:
    # Use the internal ALB DNS when writing from EB instances.
    # Use http://mimir-nginx.mimir.svc.cluster.local/api/v1/push
    # when the collector runs inside the same EKS cluster.
    endpoint: "http://${MIMIR_HOST}/api/v1/push"

    # No auth block — Mimir in monolithic mode accepts unsigned writes.
    # If Mimir has basic auth enabled, add:
    #   headers:
    #     Authorization: "Basic ${MIMIR_AUTH_TOKEN}"

    external_labels:
      cluster: "${CLUSTER_NAME}"
      environment: "${DEPLOYMENT_ENV:production}"
      task_arn: "${ECS_TASK_ARN:unknown}"

    resource_to_telemetry_conversion:
      enabled: true

    timeout: 30s
    max_concurrent_requests: 5
    compression: snappy

    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

    sending_queue:
      enabled: true
      num_consumers: 5
      queue_size: 1000

  debug:
    verbosity: basic

service:
  extensions: [health_check]

  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop_noisy, resource, batch]
      exporters: [prometheusremotewrite/mimir]
```

Set the environment variable `MIMIR_HOST` to the internal ALB DNS name in the EB environment configuration. No other changes are required to the collector Docker image, the Java agent configuration, or the `docker-compose.yml` that defines the EB multi-container deployment.

#### 7.4.2 Authentication When Mimir Has Auth Enabled

If `multitenancy_enabled` is set to `true`, every write request must include the `X-Scope-OrgID` header [^12^]. The collector supports this through the `headers` field in the exporter configuration or through the `headers_setter` extension when tenant IDs vary per service. For a single-tenant deployment, add the header directly to the exporter:

```yaml
exporters:
  prometheusremotewrite/mimir:
    endpoint: "http://${MIMIR_HOST}/api/v1/push"
    headers:
      X-Scope-OrgID: "platform-team"
    # ... remainder unchanged
```

For multi-tenant routing where different services must write to different tenants, use the `headers_setter` extension with a `resource` attribute that carries the tenant ID, or deploy separate collector pipelines per tenant with hardcoded headers.

#### 7.4.3 Multi-Tenancy via headers_setter

The `headers_setter` extension (available in the contrib distribution) reads a resource attribute and injects it as a header:

```yaml
extensions:
  headers_setter:
    headers:
      - key: X-Scope-OrgID
        from_attribute: mimir.tenant

processors:
  resource/tenant:
    attributes:
      - key: mimir.tenant
        from_attribute: service.namespace
        action: upsert

exporters:
  prometheusremotewrite/mimir:
    endpoint: "http://${MIMIR_HOST}/api/v1/push"
    auth:
      authenticator: headers_setter
```

This approach maps each service's `service.namespace` resource attribute to a Mimir tenant automatically, eliminating the need for per-service exporter duplication.

---

### 7.5 Grafana Configuration for Mimir

Grafana connects to Mimir using the Prometheus datasource type. Mimir exposes a fully compatible Prometheus query API at the `/prometheus` path on the query-frontend (or nginx gateway in monolithic mode) [^3^]. No native "Mimir" datasource type is required or exists.

#### 7.5.1 Datasource Provisioning

The following provisioning file adds Mimir as the default datasource in Grafana. For self-hosted Grafana running on EKS, mount this file at `/etc/grafana/provisioning/datasources/mimir.yaml`. For Amazon Managed Grafana (AMG), add the datasource through the AWS Console or API.

```yaml
# grafana-datasources.yaml — provision Mimir as Prometheus datasource

apiVersion: 1

datasources:
  - name: Mimir
    type: prometheus
    access: proxy
    # For Grafana running in the same EKS cluster:
    url: http://mimir-nginx.mimir.svc.cluster.local:80/prometheus
    # For Grafana outside the cluster (e.g., AMG via VPC peering):
    # url: http://mimir-internal-alb.us-east-1.elb.amazonaws.com/prometheus

    jsonData:
      # Prometheus API version compatibility. 2.40.x covers Mimir's
      # supported PromQL feature set including subqueries and exemplars.
      prometheusVersion: "2.40.0"

      # Interval at which the datasource was scraped. Should match the
      # collector batch timeout or scrape interval, whichever is larger.
      timeInterval: "30s"

      # HTTP method for queries. POST is required for large label matchers.
      httpMethod: POST

      # Alerting rule and recording rule management via Grafana UI.
      manageAlerts: true

      # Enable if Mimir has multi-tenancy; sends X-Scope-OrgID header.
      httpHeaderName1: "X-Scope-OrgID"

    secureJsonData:
      # Tenant ID when multi-tenancy is enabled. Omit for single-tenant.
      httpHeaderValue1: "platform-team"

    isDefault: true
    editable: false
```

Save the file and restart Grafana, or allow the provisioning sidecar to pick it up automatically if using the Grafana Helm chart. Verify connectivity with the "Save & Test" button in the datasource configuration page; a green checkmark confirms that Grafana can reach the Mimir query API.

#### 7.5.2 Query Optimization

Mimir's query-frontend provides several optimizations that reduce query latency and load for dashboard workloads. The Helm values in Section 7.3.4 already enabled `align_queries_with_step: true`, which rounds query time ranges to the step boundary. This improves cache hit ratios when multiple users view the same dashboard with slightly different time picker offsets [^136^].

For repeated dashboard queries, the query-frontend caches results in a results cache. By default the Helm chart deploys Memcached for this purpose in microservices mode. In monolithic mode, caching is disabled in the values above; for high-read workloads, enable the bundled Memcached or connect to an external ElastiCache cluster by adding these fields to the `frontend` block:

```yaml
frontend:
  align_queries_with_step: true
  cache_results: true
  results_cache:
    backend: memcached
    memcached:
      addresses: dns+memcached.mimir.svc.cluster.local:11211
      max_item_size: 1048576
      expiration: 1h
```

Query splitting is always enabled in the query-frontend: long-range queries are automatically split into 24-hour sub-queries that execute in parallel. This behavior requires no Grafana-side configuration [^136^].

#### 7.5.3 Alerting and Recording Rules

Mimir's ruler component evaluates PromQL recording rules and alerting rules at configurable intervals. Rules are stored as YAML files in the ruler S3 bucket and loaded automatically. Upload rules using the `mimirtool` CLI:

```bash
mimirtool rules load \
  --address=http://mimir-internal-alb.us-east-1.elb.amazonaws.com \
  --id=platform-team \
  recording-rules.yaml
```

Firing alerts are sent to the internal Alertmanager (also running in the monolithic target) or to an external alert receiver such as Amazon SNS. To route alerts to SNS, configure the Alertmanager with an SNS receiver:

```yaml
alertmanager:
  external_url: http://mimir-internal-alb.us-east-1.elb.amazonaws.com/alertmanager
  receivers:
    - name: sns-platform-alerts
      sns_configs:
        - topic_arn: arn:aws:sns:us-east-1:<ACCOUNT_ID>:platform-alerts
          sigv4:
            region: us-east-1
  route:
    receiver: sns-platform-alerts
    group_by: ['alertname', 'severity']
    group_wait: 30s
    group_interval: 5m
    repeat_interval: 4h
```

Store this file in the alertmanager S3 bucket as `alertmanager/platform-team` for multi-tenant mode, or at the root of the bucket for single-tenant deployments [^130^].

---

### 7.6 Operational Considerations

Running Mimir shifts operational responsibility from AWS to the team. This section covers the three areas that require ongoing attention: monitoring the cluster itself, knowing when to scale, and ensuring data durability.

#### 7.6.1 Monitoring Mimir with Official Mixins

Grafana publishes a set of Jsonnet-based monitoring mixins that provide dashboards and alert rules for every Mimir component [^18^]. When deployed via the Helm chart with `metaMonitoring.serviceMonitor.enabled: true`, Prometheus-compatible scrape targets are created for all Mimir pods. The mixin dashboards cover:

- **Reads**: Query latency (p50, p99), query queue depth, cache hit ratio, and store-gateway index header load time.
- **Writes**: Ingestion rate per tenant, distributor forwarding latency, and ingester memory utilization.
- **Object Storage**: S3 operation rate, error rate, and compaction progress.
- **Ring Health**: Memberlist cluster size, ingester ring token distribution, and unhealthy instance count [^57^].

Import the mixin dashboards into Grafana by building the Jsonnet output or by importing the pre-built JSON files from the `mimir-mixin` GitHub repository. The dashboards are the primary operational interface for cluster health.

#### 7.6.2 Component Sizing and Scaling Indicators

The following table summarizes resource allocation and scaling signals for each Mimir component in a monolithic deployment serving 500,000 to 2 million active series from Elastic Beanstalk:

| Component | CPU Request | Memory Request | Disk | Scale-Up Signal | Scale Method |
|---|---|---|---|---|---|
| Monolithic (all-in-one) | 1000m | 2 GiB | 50 GiB EBS | Ingestion latency p99 > 2s | Vertical: larger instance; Horizontal: second replica behind nginx |
| Nginx gateway | 100m | 128 MiB | None | Request rate > 10K/sec | Horizontal: increase replicas |
| Compactor (embedded) | 500m | 1 GiB | 100 GiB EBS | Compaction lag > 6 hours | Vertical: more CPU; increase `compaction_concurrency` |
| Store-gateway (embedded) | 500m | 1 GiB | 20 GiB EBS | Query latency p99 > 5s on historical data | Vertical: more memory for index headers |
| Ingester (embedded) | 1000m | 2 GiB | 50 GiB EBS | Memory utilization > 80% | Vertical: more memory; Horizontal: transition to microservices |

The monolithic mode bundles all components into a single process, so the resource requests in the table represent shares of the total container limits defined in the Helm values. Ingesters are the first component to hit resource constraints because they hold the active time series in memory. When ingester memory exceeds 80% sustained for more than five minutes, increase the memory limit or add a second monolithic replica behind the nginx gateway. Query-frontend queue depth is the primary signal for read pressure: if the queue depth histogram shows sustained values above 10, increase the number of querier replicas by transitioning to microservices mode.

#### 7.6.3 Backup and Disaster Recovery

Mimir's TSDB blocks are immutable once uploaded to S3. This property makes backup straightforward: enable S3 cross-region replication on the blocks bucket to maintain a secondary copy in a different AWS region. Because blocks are never modified after upload, cross-region replication handles disaster recovery without the complexity of point-in-time snapshots [^10^].

The compactor includes an automated repair mechanism: if it detects inconsistent or overlapping blocks during compaction, it marks them for re-processing and re-uploads corrected versions. The `--compactor.compaction-retries` flag controls how many times the compactor attempts to process a failed block before raising an alert. The default of three is sufficient for most deployments [^80^].

For the ruler and alertmanager buckets, which contain configuration rather than bulk data, standard S3 versioning is sufficient. Enable versioning on both buckets and configure a lifecycle rule to expire non-current versions after 30 days. This protects against accidental rule deletion without the cost of cross-region replication for small configuration objects.

---

### 7.7 Architecture Diagram

The following diagram illustrates the complete data flow for Architecture 3. Elastic Beanstalk instances run the Java application and OTEL Collector sidecar as before, but metrics are written to Mimir running on EKS rather than to AMP. Mimir persists long-term blocks in S3. Grafana (self-hosted on EKS or Amazon Managed Grafana) queries Mimir through the internal ALB.

```mermaid
flowchart TB
    subgraph EB_VPC["Elastic Beanstalk VPC (Private Subnets)"]
        direction TB
        subgraph EB_Instance_1["EB Instance 1"]
            App1["Java App + OTEL Agent"]
            Coll1["OTEL Collector Sidecar"]
            App1 -->|"OTLP (localhost)"| Coll1
        end
        subgraph EB_Instance_2["EB Instance 2"]
            App2["Java App + OTEL Agent"]
            Coll2["OTEL Collector Sidecar"]
            App2 -->|"OTLP (localhost)"| Coll2
        end
        subgraph EB_Instance_N["EB Instance N"]
            AppN["Java App + OTEL Agent"]
            CollN["OTEL Collector Sidecar"]
            AppN -->|"OTLP (localhost)"| CollN
        end
    end

    subgraph EKS_VPC["EKS VPC (Private Subnets)"]
        direction TB
        ALB["Internal ALB<br/>(Security Group: EB VPC CIDR only)"]
        subgraph Mimir_NS["Namespace: mimir"]
            direction TB
            Nginx["nginx Gateway<br/>(read/write endpoint)"]
            subgraph Mimir_Pod["Mimir Monolithic Pod"]
                Dist["Distributor"]
                Ing["Ingester"]
                Querier["Querier"]
                QF["Query-Frontend"]
                SG["Store-Gateway"]
                Comp["Compactor"]
                Ruler["Ruler"]
                AM["Alertmanager"]
            end
        end
    end

    subgraph AWS_Services["AWS Services"]
        S3_Blocks[("S3: mimir-blocks<br/>(TSDB blocks + lifecycle)")]
        S3_Ruler[("S3: mimir-ruler<br/>(recording/alerting rules)")]
        S3_AM[("S3: mimir-alertmanager<br/>(silences, config)")]
        SNS["Amazon SNS<br/>(alert notifications)"]
    end

    subgraph Grafana_Layer["Grafana Layer"]
        Graf["Grafana<br/>(self-hosted or AMG)"]
    end

    Coll1 -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB
    Coll2 -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB
    CollN -->|"Prometheus Remote Write<br/>HTTP POST /api/v1/push"| ALB

    ALB -->|"HTTP"| Nginx
    Nginx -->|"write"| Dist
    Nginx -->|"read"| QF
    Dist --> Ing
    Ing -->|"upload completed blocks"| S3_Blocks
    QF --> Querier
    Querier -->|"recent data"| Ing
    Querier -->|"historical data"| SG
    SG -->|"download index headers"| S3_Blocks
    Comp -->|"compact / deduplicate"| S3_Blocks
    Ruler -->|"evaluate rules"| Querier
    Ruler -->|" firing alerts"| AM
    AM -->|"route"| SNS

    Graf -->|"PromQL query<br/>/prometheus"| ALB

    S3_Ruler -.->|"load rules"| Ruler
    S3_AM -.->|"load config"| AM

    style Mimir_Pod fill:#f5f5f5,stroke:#666
    style S3_Blocks fill:#e8f4f8,stroke:#4A5568
    style S3_Ruler fill:#e8f4f8,stroke:#4A5568
    style S3_AM fill:#e8f4f8,stroke:#4A5568
```

The diagram shows the write path (EB → ALB → nginx → distributor → ingester → S3 blocks) and the read path (Grafana → ALB → nginx → query-frontend → querier → ingester for recent data, store-gateway + S3 for historical data). The compactor runs continuously in the background, merging and deduplicating blocks in S3. The ruler evaluates recording and alerting rules stored in S3, sending firing alerts to the internal alertmanager which routes them to Amazon SNS. All traffic between EB and Mimir stays within the AWS private network; the ALB is internal-only and its security group restricts ingress to the EB VPC CIDR.

---

### 7.8 Summary of Differences from Architecture 2

The table below captures the practical differences a team will encounter when migrating from Architecture 2 (AMP + AMG) to Architecture 3 (Mimir on EKS + Grafana).

| Aspect | Architecture 2 (AMP + AMG) | Architecture 3 (Mimir + Grafana) |
|---|---|---|
| Backend deployment | AWS-managed, no infrastructure | Self-hosted on EKS, full control |
| Ingestion cost model | Per-sample, tiered pricing [^109^] | Fixed infrastructure + S3 storage |
| Cost at 50K samples/sec | ~$3,900/month [^58^] | ~$500–800/month infrastructure [^58^] |
| Metric retention | 150 days default [^128^] | Configurable via S3 lifecycle, years |
| Multi-tenancy | Workspace-level isolation | Header-based (`X-Scope-OrgID`) |
| Authentication | SigV4 (IAM) required | None by default; basic auth or bearer token optional |
| Collector config change | `sigv4auth` extension required | `sigv4auth` removed; endpoint URL changed |
| Grafana datasource | AMP workspace endpoint | Mimir nginx/query-frontend endpoint |
| Query optimization | Managed by AWS | Query-frontend splitting + caching, configurable |
| Alerting | Managed alerting [^128^] | Built-in ruler + alertmanager, SNS routing |
| Operational effort | Low | Medium to high; requires K8s/ECS expertise |

The decision between the two architectures is fundamentally a trade-off between operational simplicity and long-term cost control. Teams that expect sustained ingestion above the 50,000 samples-per-second threshold, that require multi-year retention for compliance, or that need to isolate many internal tenants from a single backend will find that Mimir's self-hosted model pays back the additional operational investment within the first few billing cycles.

---

## 8. Step-by-Step Deployment Guide

This chapter provides the sequential commands and configuration steps required to deploy each of the three observability architectures described in Chapters 5, 6, and 7. Every command is written for direct copy-paste execution. Before beginning any deployment, ensure that the AWS CLI (version 2), `kubectl`, `eksctl`, Helm 3, and the EB CLI are installed and configured with credentials that have the necessary IAM permissions for the target account.

### 8.1 Deploying Architecture 1 (In-House)

Architecture 1 deploys the Java application, OpenTelemetry collector, Prometheus, and Grafana as co-located containers on a single Elastic Beanstalk instance. All metrics remain within the EB environment; no data leaves the VPC. This architecture is documented in full in Chapter 5. The minimum recommended instance type is `t3.medium` (2 vCPU, 4 GiB memory) to accommodate all four containers [^30^].

#### 8.1.1 Step 1: Create the EB Application and Environment

Create the EB application first, then the environment using the Docker platform on Amazon Linux 2023 with private subnets and an internal load balancer.

```bash
# Set environment variables
export AWS_REGION="us-east-1"
export APP_NAME="observability-inhouse"
export ENV_NAME="obs-inhouse-prod"
export VPC_ID="vpc-xxxxxxxxxxxxxxxxx"
export PRIVATE_SUBNET_1A="subnet-0aaaaaaaaaaaaaaa"
export PRIVATE_SUBNET_1B="subnet-0bbbbbbbbbbbbbbb"
export INSTANCE_SG="sg-xxxxxxxxxxxxxxxxx"
export INSTANCE_PROFILE="aws-elasticbeanstalk-ec2-role"

# Create the EB application
aws elasticbeanstalk create-application \
  --application-name "${APP_NAME}" \
  --description "In-house observability stack with Prometheus and Grafana" \
  --region "${AWS_REGION}"

# Create the environment with Docker platform on AL2023, private subnets only
aws elasticbeanstalk create-environment \
  --application-name "${APP_NAME}" \
  --environment-name "${ENV_NAME}" \
  --solution-stack-name "64bit Amazon Linux 2023 v4.0.0 running Docker" \
  --option-settings \
    "Namespace=aws:ec2:vpc,OptionName=VPCId,Value=${VPC_ID}" \
    "Namespace=aws:ec2:vpc,OptionName=Subnets,Value=${PRIVATE_SUBNET_1A},${PRIVATE_SUBNET_1B}" \
    "Namespace=aws:ec2:vpc,OptionName=ELBSubnets,Value=${PRIVATE_SUBNET_1A},${PRIVATE_SUBNET_1B}" \
    "Namespace=aws:ec2:vpc,OptionName=ELBScheme,Value=internal" \
    "Namespace=aws:ec2:vpc,OptionName=AssociatePublicIpAddress,Value=false" \
    "Namespace=aws:elasticbeanstalk:environment,OptionName=LoadBalancerType,Value=application" \
    "Namespace=aws:elasticbeanstalk:environment,OptionName=EnvironmentType,Value=LoadBalanced" \
    "Namespace=aws:autoscaling:launchconfiguration,OptionName=InstanceType,Value=t3.medium" \
    "Namespace=aws:autoscaling:launchconfiguration,OptionName=SecurityGroups,Value=${INSTANCE_SG}" \
    "Namespace=aws:autoscaling:launchconfiguration,OptionName=IamInstanceProfile,Value=${INSTANCE_PROFILE}" \
    "Namespace=aws:autoscaling:asg,OptionName=MinSize,Value=2" \
    "Namespace=aws:autoscaling:asg,OptionName=MaxSize,Value=4" \
    "Namespace=aws:elasticbeanstalk:cloudwatch:logs,OptionName=StreamLogs,Value=true" \
    "Namespace=aws:elasticbeanstalk:cloudwatch:logs,OptionName=DeleteOnTerminate,Value=false" \
    "Namespace=aws:elasticbeanstalk:cloudwatch:logs,OptionName=RetentionInDays,Value=30" \
  --tier "Name=WebServer,Type=Standard,Version=1" \
  --region "${AWS_REGION}"
```

Wait for the environment to reach the `Ready` state before proceeding. Check status with:

```bash
aws elasticbeanstalk describe-environments \
  --environment-names "${ENV_NAME}" \
  --query 'Environments[0].Status' \
  --region "${AWS_REGION}"
```

The `AssociatePublicIpAddress: false` setting ensures instances receive no public IP addresses. All AWS service communication (ECR for image pulls, CloudWatch for logs, EB control plane) must traverse VPC endpoints; without them, instances cannot reach AWS services and the deployment will fail [^32^].

#### 8.1.2 Step 2: Prepare the Source Bundle

The source bundle contains the `docker-compose.yml` file, the application JAR, the `Dockerfile`, the collector configuration, and the `.ebextensions` directory for platform hooks. The `docker-compose.yml` used here corresponds to the configuration defined in Section 5.2 of Chapter 5.

```bash
mkdir -p obs-inhouse-source/{.ebextensions,.platform/nginx/conf.d}
cd obs-inhouse-source

# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
      - OTEL_RESOURCE_ATTRIBUTES=service.name=java-app,deployment.environment=production
      - OTEL_METRICS_EXPORTER=otlp
      - OTEL_LOGS_EXPORTER=none
      - OTEL_TRACES_EXPORTER=none
    mem_limit: 1G
    restart: always
    depends_on:
      - collector

  collector:
    image: public.ecr.aws/aws-observability/aws-otel-collector:v0.40.0
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otel-collector-config.yaml:ro
    mem_limit: 512m
    restart: always

  prometheus:
    image: prom/prometheus:v2.51.0
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    mem_limit: 1G
    restart: always
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'

  grafana:
    image: grafana/grafana:10.4.0
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana-provisioning:/etc/grafana/provisioning:ro
    mem_limit: 512m
    restart: always
    environment:
      - GF_SECURITY_ADMIN_PASSWORD__FILE=/run/secrets/admin_password
      - GF_SERVER_ROOT_URL=http://localhost:3000
      - GF_AUTH_ANONYMOUS_ENABLED=false

volumes:
  prometheus-data:
  grafana-data:
EOF
```

Create the OpenTelemetry collector configuration that exports to the local Prometheus container:

```bash
cat > otel-collector-config.yaml << 'EOF'
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  filter/drop-high-cardinality:
    metrics:
      metric:
        - 'type == METRIC_DATA_TYPE_SUMMARY'
        - 'name matches "^http_server_request_duration_seconds.*"'

exporters:
  prometheusremotewrite:
    endpoint: http://prometheus:9090/api/v1/write
    target_info:
      enabled: true

  logging:
    verbosity: basic

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [filter/drop-high-cardinality, batch]
      exporters: [prometheusremotewrite]
EOF
```

Create the Prometheus scrape configuration:

```bash
cat > prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'otel-collector'
    static_configs:
      - targets: ['collector:8889']
EOF
```

Create the `.ebextensions` directory with VPC and logging configuration:

```bash
cat > .ebextensions/vpc-private.config << 'EOF'
option_settings:
  aws:ec2:vpc:
    AssociatePublicIpAddress: false
  aws:autoscaling:launchconfiguration:
    DisableIMDSv1: true
EOF
```

Package the source bundle as a ZIP file:

```bash
zip -r ../obs-inhouse-source.zip \
  docker-compose.yml \
  Dockerfile \
  otel-collector-config.yaml \
  prometheus.yml \
  grafana-provisioning/ \
  .ebextensions/ \
  .platform/ \
  target/*.jar
```

#### 8.1.3 Step 3: Deploy the Application

Upload the source bundle to S3 and create an application version, then update the environment.

```bash
export S3_BUCKET="elasticbeanstalk-${AWS_REGION}-$(aws sts get-caller-identity --query Account --output text)"
export VERSION_LABEL="v-$(date +%Y%m%d-%H%M%S)"

# Upload source bundle to S3
aws s3 cp ../obs-inhouse-source.zip \
  "s3://${S3_BUCKET}/${APP_NAME}/${VERSION_LABEL}.zip" \
  --region "${AWS_REGION}"

# Create application version
aws elasticbeanstalk create-application-version \
  --application-name "${APP_NAME}" \
  --version-label "${VERSION_LABEL}" \
  --source-bundle S3Bucket="${S3_BUCKET}",S3Key="${APP_NAME}/${VERSION_LABEL}.zip" \
  --region "${AWS_REGION}"

# Update environment with new version
aws elasticbeanstalk update-environment \
  --environment-name "${ENV_NAME}" \
  --version-label "${VERSION_LABEL}" \
  --region "${AWS_REGION}"
```

Alternatively, if the EB CLI is installed and initialized (`eb init`), deploy with:

```bash
eb deploy "${ENV_NAME}" --label "${VERSION_LABEL}" --staged
```

#### 8.1.4 Step 4: Verify Metrics Endpoints

After deployment completes (status = `Ready`), verify that Prometheus is receiving metrics from the collector and that Grafana displays them correctly.

Retrieve the internal Application Load Balancer DNS name:

```bash
aws elasticbeanstalk describe-environment-resources \
  --environment-name "${ENV_NAME}" \
  --query 'EnvironmentResources.LoadBalancers[0].Name' \
  --region "${AWS_REGION}"
```

Verify Prometheus targets from within the VPC (via bastion host or Session Manager):

```bash
# Check Prometheus targets
curl -s http://prometheus:9090/api/v1/targets | jq '.data.activeTargets[] | {job, health}'

# Verify OTel collector metrics endpoint
curl -s http://collector:8889/metrics | head -20

# Query for JVM metrics in Prometheus
curl -s 'http://prometheus:9090/api/v1/query?query=jvm_memory_used_bytes' | jq '.data.result[].metric.__name__'
```

Log in to Grafana at `http://internal-alb:3000` (or via Session Manager port forwarding) and confirm that the pre-provisioned JVM dashboard displays data. If the JVM metrics panel shows `No data`, check that the `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable on the application container points to `http://localhost:4318` and that the collector service is listed in `depends_on`.

### 8.2 Deploying Architecture 2 (AMP + AMG)

Architecture 2 replaces the self-hosted Prometheus and Grafana containers with Amazon Managed Service for Prometheus (AMP) and Amazon Managed Grafana (AMG). The collector on the EB instance pushes metrics via VPC endpoint to AMP; engineers visualize them through an AMG workspace. This architecture is documented in Chapter 6. All traffic remains within the AWS private network.

#### 8.2.1 Step 1: Create VPC Endpoints for AMP and AMG

Create interface VPC endpoints for `aps-workspaces` and `grafana-workspace` in the same VPC and private subnets where the EB environment will run [^91^].

```bash
export VPC_ID="vpc-xxxxxxxxxxxxxxxxx"
export PRIVATE_SUBNETS="subnet-0aaaaaaaaaaaaaaa subnet-0bbbbbbbbbbbbbbb"
export ENDPOINT_SG="sg-zzzzzzzzzzzzzzzzz"  # Allows inbound HTTPS (443) from VPC CIDR

# VPC endpoint for AMP (aps-workspaces)
aws ec2 create-vpc-endpoint \
  --vpc-id "${VPC_ID}" \
  --vpc-endpoint-type Interface \
  --service-name "com.amazonaws.${AWS_REGION}.aps-workspaces" \
  --subnet-id ${PRIVATE_SUBNETS} \
  --security-group-id "${ENDPOINT_SG}" \
  --private-dns-enabled \
  --region "${AWS_REGION}"

# VPC endpoint for AMG (grafana-workspace)
aws ec2 create-vpc-endpoint \
  --vpc-id "${VPC_ID}" \
  --vpc-endpoint-type Interface \
  --service-name "com.amazonaws.${AWS_REGION}.grafana-workspace" \
  --subnet-id ${PRIVATE_SUBNETS} \
  --security-group-id "${ENDPOINT_SG}" \
  --private-dns-enabled \
  --region "${AWS_REGION}"

# VPC endpoints for ECR (required for private image pulls)
aws ec2 create-vpc-endpoint \
  --vpc-id "${VPC_ID}" \
  --vpc-endpoint-type Interface \
  --service-name "com.amazonaws.${AWS_REGION}.ecr.api" \
  --subnet-id ${PRIVATE_SUBNETS} \
  --security-group-id "${ENDPOINT_SG}" \
  --private-dns-enabled \
  --region "${AWS_REGION}"

aws ec2 create-vpc-endpoint \
  --vpc-id "${VPC_ID}" \
  --vpc-endpoint-type Interface \
  --service-name "com.amazonaws.${AWS_REGION}.ecr.dkr" \
  --subnet-id ${PRIVATE_SUBNETS} \
  --security-group-id "${ENDPOINT_SG}" \
  --private-dns-enabled \
  --region "${AWS_REGION}"

# S3 gateway endpoint (for source bundle storage)
export PRIVATE_RTBS="rtb-0xxxxxxxxxxxxxxx rtb-0yyyyyyyyyyyyyyy"
aws ec2 create-vpc-endpoint \
  --vpc-id "${VPC_ID}" \
  --vpc-endpoint-type Gateway \
  --service-name "com.amazonaws.${AWS_REGION}.s3" \
  --route-table-id ${PRIVATE_RTBS} \
  --region "${AWS_REGION}"
```

The security group attached to the interface endpoints must allow inbound TCP port 443 from the VPC CIDR block (or more restrictively, from the EB instance security group). Without `private-dns-enabled`, the AMP and AMG DNS names resolve to public IPs and traffic traverses the NAT Gateway instead of staying on the VPC backbone [^32^].

#### 8.2.2 Step 2: Create AMP Workspace

Create an AMP workspace and record the workspace ID for use in the collector configuration [^137^].

```bash
# Create workspace
aws amp create-workspace \
  --alias "production-metrics" \
  --region "${AWS_REGION}"

# List workspaces and extract workspace ID
aws amp list-workspaces \
  --region "${AWS_REGION}" \
  --query 'workspaces[?alias==`production-metrics`].workspaceId' \
  --output text

# Store workspace ID for later use
export AMP_WS_ID="ws-abc123-def456"

# Verify workspace details
aws amp describe-workspace \
  --workspace-id "${AMP_WS_ID}" \
  --region "${AWS_REGION}"
```

The workspace endpoint URL for remote write follows this format: `https://aps-workspaces.${AWS_REGION}.amazonaws.com/workspaces/${AMP_WS_ID}/api/v1/remote_write` [^72^].

#### 8.2.3 Step 3: Create AMG Workspace

Create an AMG workspace with VPC-only access and AWS IAM Identity Center (SSO) for authentication [^25^].

```bash
# Create IAM role for AMG workspace
cat > amg-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "grafana.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role \
  --role-name grafana-workspace-role \
  --assume-role-policy-document file://amg-trust-policy.json

aws iam attach-role-policy \
  --role-name grafana-workspace-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonPrometheusQueryAccess

# Create AMG workspace
aws grafana create-workspace \
  --name "production-grafana" \
  --account-access-type CURRENT_ACCOUNT \
  --authentication-providers AWS_SSO \
  --permission-type SERVICE_MANAGED \
  --role-arn "arn:aws:iam::$(aws sts get-caller-identity --query Account --output text):role/grafana-workspace-role" \
  --data-sources PROMETHEUS CLOUDWATCH \
  --grafana-version "10.4" \
  --region "${AWS_REGION}"

# Get workspace ID (starts with g-)
export AMG_WS_ID=$(aws grafana list-workspaces \
  --region "${AWS_REGION}" \
  --query 'workspaces[?name==`production-grafana`].id' \
  --output text)
```

After workspace creation, assign users or groups from IAM Identity Center to the workspace with appropriate Grafana roles (`Admin`, `Editor`, or `Viewer`) [^146^]. Configure the workspace network access control to use VPC endpoints instead of open public access.

#### 8.2.4 Step 4: Deploy EB Application with AMP-Configured Collector

Create the EB environment using the same private subnet configuration as in Section 8.1.1, then prepare a source bundle with the collector configured for AMP remote write.

The collector configuration differs from Architecture 1: the `prometheusremotewrite` exporter now points to the AMP endpoint, and the `sigv4auth` extension handles AWS Signature Version 4 authentication using the EC2 instance profile credentials [^19^].

```bash
cat > otel-collector-config.yaml << 'EOF'
extensions:
  sigv4auth:
    region: "${AWS_REGION}"
    service: "aps"

receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  filter/drop-high-cardinality:
    metrics:
      metric:
        - 'type == METRIC_DATA_TYPE_SUMMARY'
        - 'name matches "^http_server_request_duration_seconds.*"'

exporters:
  prometheusremotewrite:
    endpoint: "https://aps-workspaces.${AWS_REGION}.amazonaws.com/workspaces/${AMP_WS_ID}/api/v1/remote_write"
    auth:
      authenticator: sigv4auth
    target_info:
      enabled: true

service:
  extensions: [sigv4auth]
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [filter/drop-high-cardinality, batch]
      exporters: [prometheusremotewrite]
EOF
```

The `docker-compose.yml` for Architecture 2 contains only the `app` and `collector` services; Prometheus and Grafana are removed from the local stack. The IAM instance profile attached to the EB instances must include the `aps:RemoteWrite` permission scoped to the specific AMP workspace ARN. The minimal IAM policy statement is:

```json
{
  "Sid": "AMPRemoteWrite",
  "Effect": "Allow",
  "Action": ["aps:RemoteWrite"],
  "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
}
```

Deploy using the same `create-application-version` and `update-environment` commands shown in Section 8.1.3.

#### 8.2.5 Step 5: Add AMP as Data Source in AMG

In the AMG workspace console, add the AMP workspace as a Prometheus data source. The URL is the AMP query endpoint without the `/api/v1/query` suffix; Grafana appends the query path automatically [^91^].

```bash
# Query endpoint format for AMG data source
export AMP_QUERY_URL="https://aps-workspaces.${AWS_REGION}.amazonaws.com/workspaces/${AMP_WS_ID}/"
echo "AMG Data Source URL: ${AMP_QUERY_URL}"
```

Configure the data source in AMG:
- **URL**: `https://aps-workspaces.${AWS_REGION}.amazonaws.com/workspaces/${AMP_WS_ID}/`
- **Authentication**: SigV4 auth enabled
- **Authentication Provider**: `Workspace IAM role`
- **Default Region**: The AWS region where the AMP workspace was created

The AMP workspace must have a resource policy allowing the Grafana service principal to query metrics [^71^]. Apply the policy with:

```bash
cat > amp-resource-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "grafana.amazonaws.com" },
      "Action": [
        "aps:QueryMetrics",
        "aps:GetSeries",
        "aps:GetLabels",
        "aps:GetMetricMetadata"
      ],
      "Resource": "arn:aws:aps:${AWS_REGION}:$(aws sts get-caller-identity --query Account --output text):workspace/${AMP_WS_ID}"
    }
  ]
}
EOF

aws amp create-alert-manager-definition \
  --workspace-id "${AMP_WS_ID}" \
  --data file://amp-resource-policy.json \
  --region "${AWS_REGION}"
```

After the data source is saved, import the pre-built JVM Micrometer dashboard (ID 4701 from the Grafana dashboards repository) or the custom dashboard defined in Section 6.4 of Chapter 6.

#### 8.2.6 Step 6: Verify Private-Only Traffic

Confirm that no metric traffic traverses the public internet by querying in AMG and inspecting VPC Flow Logs.

```bash
# Verify metrics in AMG via AWS CLI (describe workspace to check status)
aws amp describe-workspace \
  --workspace-id "${AMP_WS_ID}" \
  --region "${AWS_REGION}" \
  --query 'workspace.status.statusCode'

# Expected output: ACTIVE

# Query VPC Flow Logs for traffic to AMP endpoint (should show ACCEPT via VPC endpoint ENI)
aws ec2 describe-flow-logs \
  --filter "Name=resource-id,Values=${VPC_ID}" \
  --region "${AWS_REGION}"
```

In AMG, open the Explore view and execute the query `up{job="java-app"}`. A result value of `1` confirms that the collector is successfully pushing metrics to AMP. If the query returns no data, verify the collector logs on the EB instance for remote-write errors.

### 8.3 Deploying Architecture 3 (Mimir on EKS)

Architecture 3 deploys a Grafana Mimir cluster on Amazon EKS as the metrics backend, with the EB application collector pushing to Mimir's distributor endpoint. This architecture is documented in Chapter 7. Mimir runs in microservices mode using the `mimir-distributed` Helm chart with S3 object storage [^18^].

#### 8.3.1 Step 1: Create the EKS Cluster

Create the EKS cluster with managed node groups in private subnets and IAM Roles for Service Accounts (IRSA) enabled. IRSA allows Mimir pods to assume IAM roles for S3 access without storing credentials [^11^].

```bash
export CLUSTER_NAME="observability-mimir"
export K8S_VERSION="1.29"

# Create cluster with eksctl (complete cluster with managed node groups)
eksctl create cluster \
  --name "${CLUSTER_NAME}" \
  --version "${K8S_VERSION}" \
  --region "${AWS_REGION}" \
  --vpc-private-subnets "${PRIVATE_SUBNET_1A},${PRIVATE_SUBNET_1B}" \
  --node-type m6i.xlarge \
  --nodes-min 3 \
  --nodes-max 6 \
  --nodes 3 \
  --node-private-networking \
  --managed \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --enable-oidc

# Verify cluster and IRSA
kubectl get nodes
kubectl get pods -n kube-system

# Verify OIDC provider is enabled (required for IRSA)
aws eks describe-cluster \
  --name "${CLUSTER_NAME}" \
  --region "${AWS_REGION}" \
  --query 'cluster.identity.oidc.issuer'
```

The `--enable-oidc` flag is critical for IRSA; without it, Kubernetes service accounts cannot assume IAM roles [^90^]. All node instances run in private subnets with no public IP addresses. Cluster endpoint access should be restricted to authorized CIDR blocks or set to private only (requires additional VPC endpoint configuration for EKS API access).

#### 8.3.2 Step 2: Create S3 Buckets

Create three separate S3 buckets for blocks, ruler, and alertmanager storage. Mimir does not create buckets automatically and will fail to start if they do not exist [^10^].

```bash
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export BLOCKS_BUCKET="mimir-blocks-${ACCOUNT_ID}-${AWS_REGION}"
export RULER_BUCKET="mimir-ruler-${ACCOUNT_ID}-${AWS_REGION}"
export ALERT_BUCKET="mimir-alertmanager-${ACCOUNT_ID}-${AWS_REGION}"

# Create buckets (S3 namespaces are global; bucket names must be unique)
aws s3api create-bucket \
  --bucket "${BLOCKS_BUCKET}" \
  --region "${AWS_REGION}" \
  --create-bucket-configuration LocationConstraint="${AWS_REGION}"

aws s3api create-bucket \
  --bucket "${RULER_BUCKET}" \
  --region "${AWS_REGION}" \
  --create-bucket-configuration LocationConstraint="${AWS_REGION}"

aws s3api create-bucket \
  --bucket "${ALERT_BUCKET}" \
  --region "${AWS_REGION}" \
  --create-bucket-configuration LocationConstraint="${AWS_REGION}"

# Enable versioning and lifecycle rules
for BUCKET in "${BLOCKS_BUCKET}" "${RULER_BUCKET}" "${ALERT_BUCKET}"; do
  aws s3api put-bucket-versioning \
    --bucket "${BUCKET}" \
    --versioning-configuration Status=Enabled

  aws s3api put-bucket-lifecycle-configuration \
    --bucket "${BUCKET}" \
    --lifecycle-configuration '{
      "Rules": [{
        "ID": "expire-old-versions",
        "Status": "Enabled",
        "NoncurrentVersionExpiration": { "NoncurrentDays": 30 }
      }]
    }'
done
```

Create the IAM role for Mimir S3 access and associate it with a Kubernetes service account via IRSA:

```bash
cat > mimir-s3-trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/$(aws eks describe-cluster --name ${CLUSTER_NAME} --region ${AWS_REGION} --query 'cluster.identity.oidc.issuer' --output text | sed 's|https://||')"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "$(aws eks describe-cluster --name ${CLUSTER_NAME} --region ${AWS_REGION} --query 'cluster.identity.oidc.issuer' --output text | sed 's|https://||'):sub": "system:serviceaccount:monitoring:mimir"
        }
      }
    }
  ]
}
EOF

aws iam create-role \
  --role-name mimir-s3-access \
  --assume-role-policy-document file://mimir-s3-trust-policy.json

# Attach S3 policy
cat > mimir-s3-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Resource": [
        "arn:aws:s3:::${BLOCKS_BUCKET}",
        "arn:aws:s3:::${BLOCKS_BUCKET}/*",
        "arn:aws:s3:::${RULER_BUCKET}",
        "arn:aws:s3:::${RULER_BUCKET}/*",
        "arn:aws:s3:::${ALERT_BUCKET}",
        "arn:aws:s3:::${ALERT_BUCKET}/*"
      ],
      "Action": [
        "s3:ListBucket",
        "s3:ListBucketVersions",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:GetObjectVersion",
        "s3:DeleteObjectVersion"
      ]
    }
  ]
}
EOF

aws iam put-role-policy \
  --role-name mimir-s3-access \
  --policy-name mimir-s3-policy \
  --policy-document file://mimir-s3-policy.json
```

#### 8.3.3 Step 3: Deploy Mimir via Helm

Add the Grafana Helm repository and deploy Mimir with the custom values file. The Helm chart deploys all microservices components (distributor, ingester, query-frontend, querier, store-gateway, compactor, ruler) with the S3 backend configured [^18^].

```bash
# Add Helm repository
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Create namespace
kubectl create namespace monitoring

cat > mimir-values.yaml << EOF
mimir:
  structuredConfig:
    common:
      storage:
        backend: s3
        s3:
          endpoint: s3.${AWS_REGION}.amazonaws.com
          region: ${AWS_REGION}

    blocks_storage:
      backend: s3
      s3:
        bucket_name: ${BLOCKS_BUCKET}
      tsdb:
        dir: /data/tsdb
      bucket_store:
        sync_dir: /data/tsdb-sync

    ruler_storage:
      backend: s3
      s3:
        bucket_name: ${RULER_BUCKET}

    alertmanager_storage:
      backend: s3
      s3:
        bucket_name: ${ALERT_BUCKET}

    compactor:
      data_dir: /data

    multitenancy_enabled: false

    frontend:
      align_queries_with_step: true
      log_queries_longer_than: 10s

    ingester:
      ring:
        final_sleep: 0s
        num_tokens: 512

    memberlist:
      abort_if_cluster_join_fails: false
      compression_enabled: true

    server:
      log_level: info
      grpc_server_max_concurrent_streams: 1000
      grpc_server_max_recv_msg_size: 104857600
      grpc_server_max_send_msg_size: 104857600

    limits:
      ingestion_rate: 80000
      max_global_series_per_user: 0
      max_label_names_per_series: 40

minio:
  enabled: false

serviceAccount:
  create: true
  name: mimir
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::${ACCOUNT_ID}:role/mimir-s3-access

ingester:
  replicas: 3
  persistentVolume:
    enabled: true
    size: 50Gi
  zoneAwareReplication:
    enabled: true

distributor:
  replicas: 2

querier:
  replicas: 2

query_frontend:
  replicas: 2

store_gateway:
  replicas: 3
  persistentVolume:
    enabled: true
    size: 20Gi
  zoneAwareReplication:
    enabled: true

compactor:
  replicas: 1
  persistentVolume:
    enabled: true
    size: 100Gi

ruler:
  enabled: true
  replicas: 1

alertmanager:
  enabled: true
  replicas: 1
EOF

# Deploy Mimir
helm upgrade --install mimir grafana/mimir-distributed \
  --namespace monitoring \
  --values mimir-values.yaml \
  --wait \
  --timeout 600s
```

#### 8.3.4 Step 4: Verify Mimir Health

Verify that all pods are running and that the query-frontend health endpoints respond correctly [^12^].

```bash
# Check all pods are running
kubectl get pods -n monitoring -l app.kubernetes.io/name=mimir-distributed

# Wait for all pods to be Ready
kubectl wait --for=condition=ready pod \
  -l app.kubernetes.io/name=mimir-distributed \
  -n monitoring \
  --timeout=300s

# Port-forward to query-frontend for health check
kubectl port-forward -n monitoring svc/mimir-query-frontend 8080:8080 &

# Check readiness endpoint
curl -s http://localhost:8080/ready

# Check cluster status
curl -s http://localhost:8080/status | jq .

# Verify ring health
curl -s http://localhost:8080/ingester/ring | jq '.shards, .ingesters'
```

The `/ready` endpoint returns HTTP 200 with the body `ready` when the query-frontend can accept queries. The `/status` endpoint returns JSON with build information and cluster members.

#### 8.3.5 Step 5: Deploy EB Application with Mimir-Configured Collector

Deploy the EB application with the collector configured to push metrics to the Mimir distributor endpoint. The Mimir remote write endpoint is `http://mimir-distributor.monitoring.svc.cluster.local:8080/api/v1/push` when the collector runs inside the same VPC; for EB instances outside the Kubernetes cluster, use the internal load balancer DNS or direct service endpoint resolution via CoreDNS forwarding [^56^].

```bash
# Get Mimir distributor endpoint (from within the VPC)
export MIMIR_ENDPOINT="http://$(kubectl get svc mimir-distributor -n monitoring -o jsonpath='{.status.loadBalancer.ingress[0].hostname}' 2>/dev/null || echo 'mimir-distributor.monitoring.svc.cluster.local:8080')"
```

The collector configuration for Mimir uses standard Prometheus remote write without SigV4, since Mimir does not require AWS authentication by default:

```yaml
exporters:
  prometheusremotewrite:
    endpoint: "http://mimir-distributor.monitoring.svc.cluster.local:8080/api/v1/push"
    target_info:
      enabled: true
```

Deploy the EB application using the same environment creation commands from Section 8.1.1, with the updated collector configuration. The `docker-compose.yml` for Architecture 3, like Architecture 2, contains only the `app` and `collector` services.

#### 8.3.6 Step 6: Configure Grafana to Query Mimir

Add Mimir as a Prometheus data source in Grafana (self-hosted or AMG). Mimir exposes a Prometheus-compatible query API at the query-frontend service [^3^].

For a self-hosted Grafana instance within the cluster:

```bash
cat > mimir-datasource.yaml << 'EOF'
apiVersion: 1
datasources:
  - name: Mimir
    type: prometheus
    access: proxy
    url: http://mimir-query-frontend.monitoring.svc.cluster.local:8080/prometheus
    jsonData:
      timeInterval: 30s
    isDefault: true
EOF

kubectl create configmap grafana-datasources \
  --from-file=mimir-datasource.yaml \
  -n monitoring \
  --dry-run=client -o yaml | kubectl apply -f -
```

If using AMG, configure a VPC connection from the AMG workspace to the VPC where Mimir runs, then add the query-frontend endpoint as a Prometheus data source [^141^]. Import the JVM Micrometer dashboard (ID 4701) or the custom dashboard from Chapter 7.

### 8.4 CI/CD Integration

Production deployments require separating infrastructure provisioning (AMP workspaces, VPC endpoints, EKS clusters) from application deployment. Infrastructure changes are infrequent and high-impact; application deployments are frequent and should be fully automated. This section provides a GitHub Actions workflow that implements this separation.

#### 8.4.1 Application Deployment Pipeline

The application pipeline triggers on pushes to the `main` branch. It builds the Java application, packages the Docker image, pushes to Amazon ECR, and deploys a new application version to Elastic Beanstalk.

```yaml
# .github/workflows/deploy-app.yml
name: Deploy Observability Application

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'docker-compose.yml'
      - 'otel-collector-config.yaml'
      - '.github/workflows/deploy-app.yml'
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'dev'
        type: choice
        options:
          - dev
          - staging
          - prod

env:
  AWS_REGION: ${{ secrets.AWS_REGION }}
  ECR_REPOSITORY: java-observability-app
  APP_NAME: observability-app

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    environment:
      name: ${{ github.event.inputs.environment || 'dev' }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build application JAR
        run: ./mvnw clean package -DskipTests

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push Docker image
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          echo "IMAGE_URI=$REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_ENV

      - name: Substitute variables in docker-compose.yml
        run: |
          envsubst < docker-compose.template.yml > docker-compose.yml
        env:
          IMAGE_URI: ${{ env.IMAGE_URI }}
          AWS_REGION: ${{ env.AWS_REGION }}
          AMP_WORKSPACE_ID: ${{ vars.AMP_WORKSPACE_ID }}
          MIMIR_ENDPOINT: ${{ vars.MIMIR_ENDPOINT }}

      - name: Package source bundle
        run: |
          zip -r deploy.zip \
            docker-compose.yml \
            otel-collector-config.yaml \
            .ebextensions/ \
            .platform/

      - name: Upload to S3 and deploy to EB
        run: |
          VERSION_LABEL="${{ github.sha }}-$(date +%s)"
          aws s3 cp deploy.zip \
            "s3://${{ vars.EB_S3_BUCKET }}/${{ env.APP_NAME }}/${VERSION_LABEL}.zip"
          aws elasticbeanstalk create-application-version \
            --application-name "${{ env.APP_NAME }}" \
            --version-label "$VERSION_LABEL" \
            --source-bundle S3Bucket="${{ vars.EB_S3_BUCKET }}",S3Key="${{ env.APP_NAME }}/${VERSION_LABEL}.zip"
          aws elasticbeanstalk update-environment \
            --environment-name "${{ vars.EB_ENV_NAME }}" \
            --version-label "$VERSION_LABEL"

      - name: Wait for deployment
        run: |
          aws elasticbeanstalk wait environment-updated \
            --environment-name "${{ vars.EB_ENV_NAME }}"
```

The workflow uses `vars` context (environment-level variables) for workspace IDs and endpoint URLs, and `secrets` context for sensitive ARNs. This enables environment promotion: the same workflow runs against `dev`, `staging`, and `prod` environments with different variable values. The `docker-compose.template.yml` uses shell-style variable substitution (`$VAR`) which `envsubst` resolves at build time.

#### 8.4.2 Infrastructure Deployment Pipeline

Infrastructure changes (VPC endpoints, AMP workspaces, AMG workspaces, EKS clusters) are managed separately through Terraform or AWS CloudFormation, executed via a dedicated pipeline that requires manual approval.

```yaml
# .github/workflows/deploy-infra.yml
name: Deploy Infrastructure

on:
  push:
    branches: [main]
    paths:
      - 'terraform/**'
      - '.github/workflows/deploy-infra.yml'
  workflow_dispatch:

jobs:
  plan:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_INFRA_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}
      - run: terraform -chdir=terraform init
      - run: terraform -chdir=terraform plan -out=tfplan
      - uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: terraform/tfplan

  apply:
    needs: plan
    runs-on: ubuntu-latest
    environment: production-infra  # Requires manual approval
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_INFRA_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}
      - uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: terraform/
      - run: terraform -chdir=terraform apply tfplan
```

The separation of infrastructure and application pipelines follows the principle that infrastructure changes require broader review (they affect security boundaries and network topology), while application deployments should be rapid and automated. The infrastructure pipeline targets a `production-infra` GitHub environment configured with required reviewers; the application pipeline auto-deploys to `dev` but requires approval for `prod`.

#### 8.4.3 Environment Promotion with Variable Substitution

Environment promotion uses identical configurations with per-environment variable values. The following table maps the variables required for each architecture across environments.

| Variable | Dev | Staging | Prod | Source |
|---|---|---|---|---|
| `AMP_WORKSPACE_ID` | `ws-dev-123` | `ws-staging-456` | `ws-prod-789` | Terraform output |
| `AMG_WORKSPACE_ID` | `g-dev-abc` | `g-staging-def` | `g-prod-ghi` | Terraform output |
| `MIMIR_ENDPOINT` | `mimir-dev.local` | `mimir-staging.local` | `mimir-prod.local` | Kubernetes service |
| `EB_ENV_NAME` | `obs-app-dev` | `obs-app-staging` | `obs-app-prod` | Manual |
| `EB_S3_BUCKET` | `eb-us-east-1-dev` | `eb-us-east-1-staging` | `eb-us-east-1-prod` | Terraform output |
| `INSTANCE_TYPE` | `t3.medium` | `t3.large` | `t3.large` | Environment var |

Store these as environment-level variables in GitHub (`Settings > Environments > dev/staging/prod`). The `vars` context in the workflow automatically resolves the correct values based on the target environment. For secrets (IAM role ARNs, Grafana admin passwords), use the `secrets` context with the same per-environment scoping.

The `docker-compose.template.yml` uses `envsubst` to substitute placeholders at build time. All three architectures share the same template structure; only the collector configuration and the set of services differ. For Architecture 1, the template includes all four services. For Architectures 2 and 3, the Prometheus and Grafana services are omitted, and the collector exporter endpoint points to the appropriate backend.

### Deployment Verification Checklist

The following checklist provides the specific commands and expected outputs to confirm successful deployment for each architecture. Execute these verifications after every deployment, automated in CI/CD via a post-deploy verification job.

| # | Architecture | Verification Step | Command / Action | Expected Result |
|---|---|---|---|---|
| 1 | All | EB environment status | `aws elasticbeanstalk describe-environments --environment-names <env>` | `Status: Ready`, `Health: Green` |
| 2 | All | Container logs | `eb logs --cloudwatch-logs` or `aws logs tail /aws/elasticbeanstalk/<env>` | No `ERROR` or `FATAL` lines from collector |
| 3 | All | OTel collector health | `curl http://localhost:13133` from within instance | HTTP 200, `{"status":"Server available"}` |
| 4 | Architecture 1 | Prometheus targets | `curl http://prometheus:9090/api/v1/targets` | `otel-collector` target shows `health: up` |
| 5 | Architecture 1 | JVM metrics in Prometheus | `curl 'http://prometheus:9090/api/v1/query?query=jvm_memory_used_bytes'` | JSON result array non-empty |
| 6 | Architecture 1 | Grafana data source | Log in to Grafana > Data Sources > Prometheus | Status: `Data source is working` |
| 7 | Architecture 1 | Dashboard panels | Open JVM dashboard | Panels display time series, no `No data` |
| 8 | Architecture 2 | AMP workspace active | `aws amp describe-workspace --workspace-id <id>` | `status.statusCode: ACTIVE` |
| 9 | Architecture 2 | AMP ingestion metric | CloudWatch metric `IngestionRate` on workspace | Non-zero value within 5 minutes of deploy |
| 10 | Architecture 2 | AMG data source test | AMG console > Data Sources > AMP > Save & Test | `Data source is working` |
| 11 | Architecture 2 | AMG Explore query | Query `up{job="java-app"}` in Explore | Single result with value `1` |
| 12 | Architecture 2 | VPC Flow Logs | Query VPC Flow Logs for NAT Gateway ENI | No entries for port 443 to `aps-workspaces` (confirms VPC endpoint use) |
| 13 | Architecture 3 | EKS node status | `kubectl get nodes` | All nodes `Ready` |
| 14 | Architecture 3 | Mimir pods running | `kubectl get pods -n monitoring` | All pods `Running`, no `CrashLoopBackOff` |
| 15 | Architecture 3 | Mimir query-frontend ready | `curl http://<query-frontend>:8080/ready` | Body contains `ready` |
| 16 | Architecture 3 | Mimir distributor push | Send test remote-write via curl or check collector logs | HTTP 2xx response |
| 17 | Architecture 3 | Grafana data source | Data source points to query-frontend `/prometheus` | `Data source is working` |
| 18 | Architecture 3 | Mimir store-gateway ring | `curl http://<query-frontend>:8080/store-gateway/ring` | All store-gateways `ACTIVE` |

The VPC Flow Log verification (row 12) is the definitive test that Architecture 2 traffic stays off the public internet. Query Flow Logs for the NAT Gateway ENI ID; if no entries appear with destination port 443 and the AMP endpoint DNS name, all metric traffic is traversing the VPC endpoint as intended [^91^]. For Architecture 3, the Mimir ring health endpoints (rows 15 and 18) indicate whether all microservices have successfully joined the memberlist cluster. A ring showing all members as `ACTIVE` with no `LEAVING` or `UNHEALTHY` entries confirms that the distributed hash ring has converged correctly [^57^].

Automate this checklist in CI/CD by adding a verification job after the deployment step. The job uses the AWS CLI and `kubectl` to execute the commands above and fail the pipeline if any expected result does not match. For Architecture 2, the AMP `IngestionRate` CloudWatch metric is the most reliable signal of end-to-end health: it proves that the application emitted OTLP metrics, the collector received and processed them, the SigV4 authentication succeeded, and the AMP workspace accepted the remote-write batch.

---

## 9. Security Hardening and Validation

The three observability architectures described in preceding chapters share a common security objective: no component should require internet-facing network access. This chapter provides a comprehensive validation framework that can be executed after deployment to confirm the infrastructure meets this zero-internet requirement. Each control includes a specific verification command or procedure so the results are reproducible and auditable.

### 9.1 Security Checklist for All Architectures

The checklist in Table 9-1 consolidates the network, IAM (Identity and Access Management), encryption, and access-control controls that apply across Architecture 1 (self-hosted Prometheus + Grafana), Architecture 2 (AMP + AMG), and Architecture 3 (Mimir backend). Items marked with an architecture identifier are specific to that deployment model; all other items apply universally.

**Table 9-1. Post-deployment security validation checklist**

| Control ID | Control | Validation Command / Procedure | Architecture |
|---|---|---|---|
| NET-01 | EB instances have no public IP addresses | `aws ec2 describe-instances --filters Name=tag:elasticbeanstalk:environment-name,Values=$ENV_NAME --query 'Reservations[*].Instances[*].PublicIpAddress'` — expect `null` | All |
| NET-02 | Load balancer scheme is `internal` | `aws elasticbeanstalk describe-environment-resources --environment-name $ENV_NAME --query 'EnvironmentResources.LoadBalancers[*].Scheme'` — expect `internal` | All |
| NET-03 | VPC endpoint for `aps-workspaces` exists and is available | `aws ec2 describe-vpc-endpoints --filters Name=service-name,Values=com.amazonaws.$REGION.aps-workspaces --query 'VpcEndpoints[*].State'` — expect `available` | 2, 3 |
| NET-04 | VPC endpoint for `grafana-workspace` exists and is available | `aws ec2 describe-vpc-endpoints --filters Name=service-name,Values=com.amazonaws.$REGION.grafana-workspace --query 'VpcEndpoints[*].State'` — expect `available` | 2 |
| NET-05 | Private DNS enabled on all interface endpoints | `aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $VPCE_ID --query 'VpcEndpoints[*].PrivateDnsEnabled'` — expect `true` | 2, 3 |
| NET-06 | No route table in private subnets has `0.0.0.0/0` → IGW | `aws ec2 describe-route-tables --route-table-ids $RT_ID --query 'RouteTables[*].Routes[?DestinationCidrBlock==\`0.0.0.0/0\` && GatewayId.starts_with(@, \`igw-\`)]'` — expect empty | All |
| NET-07 | Security group for VPC endpoints allows only HTTPS from VPC CIDR | `aws ec2 describe-security-groups --group-ids $SG_ID --query 'SecurityGroups[*].IpPermissions[?FromPort==\`443\`]'` — verify source is VPC CIDR only | All |
| IAM-01 | Instance profile role has `aps:RemoteWrite` scoped to workspace ARN | `aws iam get-role-policy --role-name $ROLE_NAME --policy-name AMPRemoteWrite --query 'PolicyDocument.Statement[*].Action'` — expect only `aps:RemoteWrite`; resource must contain workspace ARN | 2, 3 |
| IAM-02 | Instance profile role has no `*` on `aps:*` actions | `aws iam list-role-policies --role-name $ROLE_NAME` then inspect each policy for wildcard resource on `aps:*` — expect none | 2, 3 |
| IAM-03 | No access keys or secrets in container environment variables | `aws elasticbeanstalk describe-configuration-settings --environment-name $ENV_NAME --query 'ConfigurationSettings[*].OptionSettings[?OptionName==\`AWS_ACCESS_KEY_ID\` || OptionName==\`AWS_SECRET_ACCESS_KEY\`]'` — expect empty | All |
| IAM-04 | AMG workspace permission type is `SERVICE_MANAGED` | `aws grafana describe-workspace --workspace-id $WORKSPACE_ID --query 'workspace.permissionType'` — expect `SERVICE_MANAGED` | 2 |
| IAM-05 | AMP workspace resource policy grants no external account access | `aws aps describe-workspace --workspace-id $WS_ID --query 'workspace.*'` combined with `aws aps get-workspace-policy --workspace-id $WS_ID` — verify no cross-account principals | 2, 3 |
| ENC-01 | Collector exporter has `insecure: false` (or omitted — defaults to TLS) | SSH to EB instance; inspect `otel-collector-config.yaml` — verify `insecure: false` or not present under `exporters.prometheusremotewrite.tls` | All |
| ENC-02 | AMP/AMG workspace uses KMS customer-managed key (optional) | `aws aps describe-workspace --workspace-id $WS_ID --query 'workspace.kmsKeyArn'` — verify ARN present if CMK policy requires it | 2 |
| ENC-03 | TLS 1.2+ on all non-localhost communication | `openssl s_client -connect aps-workspaces.$REGION.amazonaws.com:443 -tls1_2 </dev/null 2>&1 | grep 'Protocol'` — expect `TLSv1.2` or higher from within EB instance | 2, 3 |
| ACC-01 | Grafana authentication provider is `AWS_SSO` or `SAML` (no local admin) | `aws grafana describe-workspace-authentication --workspace-id $WORKSPACE_ID --query 'authentication.providers'` — expect `["AWS_SSO"]` or `["SAML"]` | 2 |
| ACC-02 | AMG workspace network access is VPC-restricted | `aws grafana describe-workspace --workspace-id $WORKSPACE_ID --query 'workspace.networkAccessControl'` — expect `vpcEndpointIds` or `prefixListIds` present, no `OPEN_ACCESS` | 2 |
| ACC-03 | Prometheus (self-hosted) listens on `localhost` only | SSH to EB instance; `docker exec $PROM_CONTAINER netstat -tlnp | grep 9090` — expect `127.0.0.1:9090` | 1 |
| ACC-04 | Grafana (self-hosted) accessed via internal ALB with IP whitelist | `aws elbv2 describe-load-balancers --names $ALB_NAME --query 'LoadBalancers[*].Scheme'` — expect `internal`; security group ingress rules must not contain `0.0.0.0/0` | 1 |
| CTR-01 | Collector OTLP receiver bound to `127.0.0.1` (not `0.0.0.0`) | SSH to EB instance; `docker exec $OTEL_CONTAINER netstat -tlnp | grep 4318` — expect `127.0.0.1:4318` [^74^] | All |
| CTR-02 | Container images sourced from private ECR (not Docker Hub) | `docker inspect $CONTAINER_NAME --format '{{.Config.Image}}'` — expect image URI starting with `$AWS_ACCOUNT_ID.dkr.ecr` | All |
| CTR-03 | Containers run as non-root user | `docker inspect $CONTAINER_NAME --format '{{.Config.User}}'` — expect non-empty, not `root` or `0` [^128^] | All |

Each control maps to a specific architectural decision made in Chapters 5 through 7. Controls NET-01 through NET-07 enforce the private-subnet isolation pattern. Without these, Elastic Beanstalk instances in an Auto Scaling group could receive public IP addresses or route traffic through an internet gateway, directly violating the zero-internet requirement [^32^]. Controls IAM-01 through IAM-05 implement the least-privilege authentication chain described in Chapter 4: the collector uses SigV4 authentication through the EC2 instance profile, with no long-lived credentials stored in containers [^126^]. ENC-01 and ENC-03 confirm that all outbound metric traffic traverses TLS-encrypted channels. ACC-01 and ACC-02 verify that Architecture 2 meets the same authentication standards defined for self-hosted Grafana in Architecture 1.

A recommended workflow for executing the checklist is to run the CLI commands from a bastion host or CI/CD pipeline agent that has IAM permissions for `ec2:Describe*`, `iam:Get*`, `elasticbeanstalk:Describe*`, `aps:Describe*`, `grafana:Describe*`, and `access-analyzer:ListFindings`. Store the outputs in a version-controlled artifact so compliance can be compared across deployments. If any control returns a non-compliant result, the remediation steps are contained in the relevant architecture chapter: network controls in Chapter 5, IAM controls in Chapter 6, and collector configuration in Chapter 7.

### 9.2 Automated Security Validation

Manual checklist execution provides a baseline, but automated validation catches configuration drift. This section describes three automated validation mechanisms: VPC Flow Logs analysis, IAM Access Analyzer review, and AWS Config rule deployment.

#### 9.2.1 VPC Flow Logs Analysis

VPC Flow Logs capture IP traffic metadata at the network interface level. For the observability stack, they serve two purposes: confirming that no traffic egresses to `0.0.0.0/0` from EB instances, and verifying that all AMP/AMG traffic resolves to VPC endpoint IP addresses rather than public service endpoints [^264^].

Enable VPC Flow Logs on the EB VPC with the following command:

```bash
aws ec2 create-flow-log \
  --resource-type VPC \
  --resource-ids vpc-$VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs/eb-observability \
  --deliver-logs-permission-arn arn:aws:iam::$ACCOUNT_ID:role/VPCFlowLogsRole
```

After 5–10 minutes of log accumulation, run the following CloudWatch Logs Insights query to detect any traffic from EB instances to internet destinations:

```sql
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter srcAddr like /10\.0\./
| filter dstAddr not like /10\.0\./
| filter dstAddr not like /^10\./
| filter action = "ACCEPT"
| stats count(*) as conn_count by bin(5m), srcAddr, dstAddr, dstPort
| sort conn_count desc
```

Replace `10.0.` with your VPC CIDR prefix. A compliant architecture returns zero results — all accepted traffic from EB instances should have destination addresses within the VPC CIDR, in the VPC endpoint IP range, or within connected VPC peers. Any result with a public destination IP indicates a routing or endpoint misconfiguration.

To verify AMP traffic flows through the VPC endpoint specifically, identify the endpoint network interface IPs:

```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $APS_ENDPOINT_ID \
  --query 'VpcEndpoints[*].NetworkInterfaceIds' --output text

aws ec2 describe-network-interfaces --network-interface-ids $ENI_IDS \
  --query 'NetworkInterfaces[*].PrivateIpAddress' --output text
```

Then filter Flow Logs for HTTPS traffic (port 443) from EB instances to those endpoint IPs:

```sql
fields @timestamp, srcAddr, dstAddr, dstPort
| filter srcAddr like /10\.0\./
| filter dstAddr in ("10.0.1.100", "10.0.2.100")
| filter dstPort = 443
| stats count(*) as endpoint_hits by bin(5m)
```

Non-zero results confirm that AMP remote-write traffic traverses the VPC endpoint. Zero results indicate the endpoint is not being used — traffic may be routing through a NAT gateway or failing entirely.

#### 9.2.2 IAM Access Analyzer

IAM Access Analyzer continuously evaluates resource policies for external access. For the observability stack, it validates that no AMP workspace resource policy grants cross-account or public access [^259^].

Create an external access analyzer (provided at no additional charge):

```bash
aws accessanalyzer create-analyzer \
  --analyzer-name EB-Observability-Analyzer \
  --type ACCOUNT
```

After creation (and up to 30 minutes for the first scan), list findings scoped to the AMP workspace:

```bash
aws accessanalyzer list-findings-v2 \
  --analyzer-arn arn:aws:accessanalyzer:$REGION:$ACCOUNT_ID:analyzer/EB-Observability-Analyzer \
  --filter '{
    "resource": {"contains": ["arn:aws:aps:"]},
    "resourceType": {"eq": ["AWS::APS::Workspace"]}
  }'
```

A compliant result returns zero `ExternalAccess` findings for the AMP workspace. If any findings appear, inspect the resource policy:

```bash
aws aps get-workspace-policy --workspace-id $WS_ID
```

The policy should contain only principals from the same AWS account or the `grafana.amazonaws.com` service principal for read-only querying. Remove any cross-account `Principal` entries that Access Analyzer flags [^296^].

Access Analyzer also validates general IAM policy grammar and security best practices through its `ValidatePolicy` API [^260^]. To programmatically check the IAM policy attached to the EB instance profile:

```bash
aws iam get-role-policy \
  --role-name aws-elasticbeanstalk-ec2-role \
  --policy-name AMPRemoteWrite \
  --query 'PolicyDocument' > /tmp/amp-policy.json

aws accessanalyzer validate-policy \
  --policy-document file:///tmp/amp-policy.json \
  --policy-type IDENTITY_POLICY \
  --query 'findings[?findingType==`SECURITY_WARNING`]'
```

An empty security-warning array confirms the policy follows least-privilege patterns. Non-empty results indicate issues such as overly broad `Resource` wildcards or unnecessary actions.

#### 9.2.3 AWS Config Rule Compliance

AWS Config provides managed rules that continuously evaluate resource configurations against desired states. For the observability stack, three rules are essential [^257^] [^269^] [^275^]:

**Table 9-2. AWS Config rules for observability stack validation**

| Config Rule | Source Identifier | Purpose | Compliant State |
|---|---|---|---|
| `vpc-endpoint-enabled` | `VPC_ENDPOINT_ENABLED` | Confirms required VPC endpoints are provisioned | `COMPLIANT` when `aps-workspaces` and `grafana-workspace` endpoints exist |
| `restricted-ssh` | `INCOMING_SSH_DISABLED` | Confirms no security group allows SSH from `0.0.0.0/0` | `COMPLIANT` when no EB or endpoint security group permits unrestricted SSH |
| `no-unrestricted-route-to-igw` | `NO_UNRESTRICTED_ROUTE_TO_IGW` | Confirms no private subnet has a default route to an internet gateway | `COMPLIANT` when private route tables lack `0.0.0.0/0` → `igw-*` entries |

Deploy these rules using AWS CLI:

```bash
# Rule 1: Verify VPC endpoints exist for required services
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "observability-vpc-endpoints",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "VPC_ENDPOINT_ENABLED"
    },
    "InputParameters": "{\"serviceName\": \"com.amazonaws.'$REGION'.aps-workspaces\"}"
  }'

# Rule 2: Block unrestricted SSH
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "observability-no-unrestricted-ssh",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "INCOMING_SSH_DISABLED"
    }
  }'

# Rule 3: Prevent default routes to internet gateway in private subnets
aws configservice put-config-rule \
  --config-rule '{
    "ConfigRuleName": "observability-no-igw-route",
    "Source": {
      "Owner": "AWS",
      "SourceIdentifier": "NO_UNRESTRICTED_ROUTE_TO_IGW"
    }
  }'
```

Retrieve compliance status:

```bash
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name observability-vpc-endpoints \
  --compliance-types COMPLIANT NON_COMPLIANT \
  --query 'EvaluationResults[*].[EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId,ComplianceType]'
```

All three rules should report `COMPLIANT`. A `NON_COMPLIANT` result on `observability-no-igw-route` is the most critical failure mode — it indicates that the private subnet route table contains a default route to an internet gateway, meaning traffic that should flow through VPC endpoints may instead egress to the public internet [^257^]. Remediate by removing the `0.0.0.0/0` route or replacing the target with a NAT gateway (only if specific non-endpoint-compatible services require outbound internet access).

### 9.3 Penetration Testing Considerations

Security scanners and penetration tests may flag elements of the observability stack as vulnerabilities. This section documents the expected attack surface, container-hardening requirements, and the correct response to common scanner findings.

#### 9.3.1 Attack Surface

The attack surface for all three architectures is intentionally minimal:

- **Internal Application Load Balancer**: Ports 80 and 443, accessible only from the corporate network CIDR. No public IP addresses. The ALB security group ingress rules should reference a specific CIDR block or a managed prefix list, never `0.0.0.0/0`.
- **Self-hosted Grafana (Architecture 1)**: Port 3000, accessible only from authorized CIDR blocks via the internal ALB. Grafana does not expose port 3000 directly to the VPC — traffic flows through the ALB listener.
- **Prometheus (Architecture 1) and Mimir (Architecture 3)**: No exposed ports. Prometheus listens on `127.0.0.1:9090` inside the EB instance; Mimir is behind an internal ALB restricted to the EB VPC CIDR [^72^].
- **OTLP receivers**: Port 4318 (HTTP) and 4317 (gRPC) on the collector are bound to `127.0.0.1` inside the Docker network namespace. These ports are not published to the host network interface.

During a penetration test, the only reachable entry points from the corporate network should be the internal ALB on ports 80/443 and (for Architecture 2) the AMG workspace endpoint through the `grafana-workspace` VPC endpoint. Any unexpected open port is a deployment defect.

#### 9.3.2 Container Security

All containers in the `docker-compose.yml` should implement the following runtime hardening controls [^128^] [^276^]:

- **Non-root user**: Every container `Dockerfile` must include a `USER` directive specifying a non-root UID. The collector container should run as UID 10001 (the default for the `aws-otel-collector` image). The Java application container should use a dedicated application user (UID 1000 or higher).
- **Read-only root filesystem**: Mount the container root filesystem as read-only. In `docker-compose.yml`, add `read_only: true` to each service. For directories that require temporary writes (`/tmp`), mount `tmpfs` volumes.
- **No sensitive data in environment variables**: Beyond temporary session tokens delivered by the EC2 instance metadata service, no container should receive passwords, API keys, or private tokens through environment variables. The collector's SigV4 authentication obtains credentials from the instance profile automatically — no `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` variables are needed [^126^].
- **Capability dropping**: Drop all Linux capabilities and add back only those required. For the collector, no additional capabilities are needed; use `cap_drop: [ALL]` in `docker-compose.yml`.
- **Resource limits**: Set explicit `mem_limit` and CPU constraints on every container to prevent denial-of-service via resource exhaustion.

The `docker-compose.yml` excerpt below shows a hardened collector service definition:

```yaml
  otel-collector:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/otel-collector:v0.42.0"
    user: "10001:10001"
    read_only: true
    cap_drop:
      - ALL
    tmpfs:
      - /tmp:noexec,nosuid,size=64m
    mem_limit: 256m
    expose:
      - "4317"
      - "4318"
      - "13133"
```

#### 9.3.3 Response to Security Scan Flags

Automated security scanners frequently flag the OpenTelemetry collector's OTLP port (4318) as an exposed service. The response to such findings must be documented in the security assessment report to prevent false-positive escalation.

**Finding**: "Port 4318 (OTLP HTTP receiver) is open on the host."

**Response**: Port 4318 is bound to the Docker bridge network interface (`127.0.0.1` inside the container network namespace) and is not published to the host network interface. The `docker-compose.yml` uses `expose` (not `ports`), which means the port is accessible only from other containers on the same Docker network — specifically, the co-located Java application container that sends OTLP metrics [^74^]. To verify this binding from the host:

```bash
# From the EB EC2 host - this should return nothing
ss -tlnp | grep 4318

# From inside the collector container - this should show 127.0.0.1:4318
docker exec otel-collector netstat -tlnp | grep 4318

# From the Java application container - this should succeed
docker exec web-app wget -qO- http://127.0.0.1:4318/v1/metrics
```

The collector's OTLP receiver configuration explicitly sets `endpoint: 127.0.0.1:4318` (HTTP) and `endpoint: 127.0.0.1:4317` (gRPC) [^52^]. Because Docker Compose on Elastic Beanstalk creates a default bridge network shared by all services, the Java application container reaches the collector via `localhost` within the shared network namespace. No external process on the host or from another instance can connect to these ports.

**Finding**: "Container running as root" or "No read-only root filesystem."

**Response**: If these findings are reported against the collector or application containers, the remediation is to update the `docker-compose.yml` and `Dockerfile` per Section 9.3.2. The `USER` directive in the Dockerfile takes precedence; if a third-party image lacks it, override at runtime with `user: "10001:10001"`. For read-only filesystems, ensure `read_only: true` is present and `tmpfs` mounts are configured for any required temporary directories.

**Finding**: "Prometheus/Mimir endpoint accessible without authentication."

**Response**: For Architecture 1, Prometheus listens on `127.0.0.1:9090` and is not exposed outside the EB instance. For Architecture 3, Mimir is deployed behind an internal ALB with security group rules restricted to the EB VPC CIDR. In both cases, the endpoint is not internet-accessible. Architecture 2 (AMP) uses IAM SigV4 authentication for all data-plane operations — no unauthenticated endpoint exists [^71^].

Security teams should document these responses in the penetration test report alongside evidence (CLI output, configuration excerpts) to close findings as false positives or accepted risks with compensating controls. The compensating control for the OTLP port exposure finding is the Docker network namespace isolation combined with localhost-only binding; the compensating control for Prometheus accessibility is the private subnet deployment with no public IP assignment. Together, these controls satisfy the zero-internet security requirement without modifying the collector's standard port configuration.

---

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

---

## 11. Cost Comparison and Recommendations

This chapter translates the architectural patterns from preceding chapters into concrete dollar estimates and provides a decision framework for selecting the appropriate observability backend. All figures are derived from published AWS pricing and Grafana Labs documentation; readers should validate against current rates in their target region before finalizing budgets. Costs assume the `us-east-1` region unless otherwise noted.

### 11.1 Cost Breakdown by Architecture

The three architectures share a common ingestion layer — the OpenTelemetry Collector sidecar running on Elastic Beanstalk instances — but diverge sharply in backend costs. A metric ingestion rate of 10,000 samples per second generates approximately 25.9 billion samples per month (10,000 × 2,592,000 seconds). All variable-cost calculations below use this conversion factor.

#### 11.1.1 Architecture 1 — In-House Prometheus + Grafana

This architecture runs Prometheus and Grafana as containers on EC2 instances. High availability requires two instances in different Availability Zones, with Prometheus in a federated or active-passive configuration. The fixed infrastructure cost for a minimal HA deployment is two `t3.medium` instances at $0.0416 per hour each [^276^], totaling $60.74 per month, plus 100 GB of `gp3` EBS at approximately $0.08 per GB-month [^280^]. Self-hosted Grafana OSS runs on one of these instances at no license cost. Data transfer within the same VPC incurs no AWS charge. The total fixed cost is approximately **$70 per month** regardless of ingestion volume — up to the CPU and memory limits of the selected instance type.

As ingestion grows, storage is the primary cost driver. At 100,000 samples per second, `t3.large` instances with 200 GB EBS raise the monthly cost to approximately **$140**. At 1,000,000 samples per second, `m5.xlarge` instances with 1 TB EBS push the total to approximately **$360 per month** — still lower than Architecture 2 at the same scale, but approaching the practical limits of single-node Prometheus.

#### 11.1.2 Architecture 2 — AMP + AMG

Amazon Managed Service for Prometheus (AMP) charges $0.90 per 10 million samples for the first 2 billion samples, $0.35 per 10 million for the next 250 billion, and $0.16 per 10 million beyond 252 billion [^109^]. Metric storage is included with a default 150-day retention. At 10,000 samples per second (25.9 billion samples per month), tiered pricing yields an ingestion charge of approximately **$1,017 per month**. Amazon Managed Grafana (AMG) adds $9 per editor per month [^146^], and eight VPC interface endpoints for private access to AWS services cost approximately $58 per month at $0.01 per endpoint per hour per AZ [^275^]. The Architecture 2 total at small scale is roughly **$1,085 per month** — approximately 15 times the infrastructure cost of Architecture 1.

The cost gap widens at scale. At 100,000 samples per second, AMP ingestion alone exceeds **$9,000 per month**. At 1,000,000 samples per second, ingestion costs approach **$46,000 per month**. The per-sample pricing model that makes AMP attractive at low volume becomes the dominant cost driver at high volume.

#### 11.1.3 Architecture 3 — Mimir on EKS

The Mimir architecture introduces a fixed Kubernetes foundation. The EKS control plane costs $73 per month. Three `t3.large` worker nodes across three AZs at $0.0832 per hour add $182 per month. Persistent EBS volumes for Mimir components add approximately $14, and S3 storage for TSDB blocks at $0.023 per GB-month contributes roughly $2 for 100 GB of compressed data [^109^]. The total at 10,000 samples per second is approximately **$271 per month** — roughly 4 times Architecture 1 and one-quarter of Architecture 2.

Because Mimir's cost is dominated by fixed infrastructure rather than per-sample pricing, increasing ingestion to 100,000 samples per second raises the monthly bill by only approximately 18%, to roughly **$320 per month**. At 1,000,000 samples per second, the total reaches approximately **$593 per month** — less than one-eighth the cost of Architecture 2 at equivalent scale.

#### 11.1.4 Comparative Summary

| Architecture | Monthly Fixed Costs | Variable Cost Driver | Cost at 10K samples/sec | Cost at 100K samples/sec | Cost at 1M samples/sec | Operational FTE |
|---|---|---|---|---|---|---|
| **1 — In-House** | ~$70 (EC2 + EBS) | EBS storage (~$0.08/GB) | ~$70 | ~$140 | ~$360 | 0.2–0.3 |
| **2 — AMP + AMG** | ~$67 (VPC endpoints + AMG base) | Ingestion ($0.90→$0.35→$0.16 / 10M samples) + AMG editors ($9/user) | ~$1,085 | ~$9,150 | ~$46,600 | 0.05–0.1 |
| **3 — Mimir on EKS** | ~$269 (EKS + 3 nodes + EBS PVCs) | S3 storage ($0.023/GB) + node scaling | ~$271 | ~$320 | ~$593 | 0.5–1.0 |

Three patterns emerge from this comparison. First, Architecture 1 is the cost leader in pure infrastructure terms, but its advantage narrows when operational labor is included. At 0.25 FTE ($3,125 per month in loaded labor), the true cost of Architecture 1 at small scale rises to approximately **$3,195 per month** — exceeding Architecture 3. Second, Architecture 2's per-sample pricing creates a convex cost curve: competitive below 5,000 samples per second, but the most expensive option above 50,000 samples per second. Third, Architecture 3's high fixed cost produces a concave curve — expensive at low scale but increasingly cost-effective as volume grows, with an infrastructure crossover point against Architecture 2 at approximately 25,000–30,000 samples per second, shifting to approximately 50,000 samples per second when operational labor is included [^58^].

```mermaid
xychart-beta
    title "Monthly Infrastructure Cost by Architecture"
    x-axis "Samples/sec" [1000, 5000, 10000, 25000, 50000, 100000, 500000, 1000000]
    y-axis "Monthly Cost (USD, log scale)" 10 --> 50000
    line "Architecture 1 (In-House)" [70, 70, 70, 75, 90, 140, 250, 360]
    line "Architecture 2 (AMP+AMG)" [120, 260, 1085, 2600, 5100, 9150, 24000, 46600]
    line "Architecture 3 (Mimir)" [271, 271, 271, 285, 300, 320, 450, 593]
```

### 11.2 Decision Framework

The choice between architectures should be driven by organizational constraints rather than technical feasibility. The framework below evaluates each architecture against four decision dimensions.

**Choose Architecture 1 when data sovereignty is non-negotiable and ingestion remains below 10,000 samples per second.** This is the only option where metric data never leaves infrastructure under direct organizational control — no VPC endpoint connects to an AWS-managed metrics service. For teams with existing Prometheus expertise and engineering labor treated as a fixed cost, the approximately $70 per month infrastructure spend is the lowest of all three options. Do not select this architecture if long-term retention beyond 60 days is required, if the team lacks on-call capacity for database operations, or if horizontal scaling is anticipated within 12 months.

**Choose Architecture 2 when minimizing operational overhead is the top priority or scale is unknown and variable.** AMP eliminates all backend operational tasks, requiring only 0.05–0.1 FTE for IAM management and collector health monitoring. A production-ready workspace can be provisioned in under 30 minutes. The serverless ingestion model auto-scales without configuration changes, eliminating capacity-related risk. AMP and AMG inherit AWS SOC 2, PCI-DSS, and ISO 27001 compliance — valuable for startups pursuing enterprise sales. However, this architecture becomes financially untenable above approximately 50,000 sustained samples per second, and the 150-day retention limit may be insufficient for long-term analytical requirements. Implement the metric filtering patterns from Chapter 4 to prevent accidental cardinality explosions from directly inflating the AWS bill.

**Choose Architecture 3 when ingestion exceeds 50,000 samples per second, custom long-term retention is required, or multi-tenancy is a platform requirement.** At 100,000 samples per second, Mimir costs approximately $320 per month versus $9,150 with AMP — a 96% infrastructure cost reduction. S3-backed storage enables retention of years of compressed TSDB blocks at $0.023 per GB-month. Native multi-tenant support via the `X-Scope-OrgID` header allows a single cluster to serve isolated metrics workspaces for multiple teams [^85^]. The prerequisite is non-negotiable: at least one engineer comfortable operating production Kubernetes clusters, with 0.5–1.0 FTE dedicated to ongoing Mimir operations including ring health monitoring, compactor lag management, and ingester WAL recovery [^77^]. This operational investment pays dividends at scale but is wasted if the cluster is underutilized.

### 11.3 Migration Path Between Architectures

**From Architecture 1 to 2.** Configure the OpenTelemetry Collector sidecar for dual remote-write: add the `prometheusremotewrite` exporter pointing to the AMP workspace endpoint alongside the existing Prometheus target. Run the parallel write phase for a minimum of 7 days, comparing query results between in-house Prometheus and AMP using identical PromQL queries. Once data parity is validated, switch the Grafana data source to AMP and decommission local Prometheus instances.

**From Architecture 2 to 3.** Deploy the Mimir cluster on EKS following the Helm chart from Chapter 7. Configure the collector to remote-write to both AMP and the Mimir distributor simultaneously, including the `X-Scope-OrgID` header if multi-tenancy is enabled. Run parallel write for 14–30 days; use a Grafana panel to overlay metrics from both sources and confirm sustained difference below 0.1%. Once validated, switch the data source and decommission the AMP workspace.

**From Architecture 1 to 3.** Establish dual write from the collector to both existing Prometheus and the new Mimir cluster. Validate data parity over 7–14 days, then cut over the Grafana data source. The intermediate step through AMP is unnecessary because Mimir exposes the same Prometheus remote-write API.

**Migration readiness checklist.** Before any migration: (1) verify target architecture VPC endpoints and security groups allow connections from all EB instance subnets; (2) confirm IAM policies grant `aps:RemoteWrite` or S3 write access to the EB instance role; (3) pre-warm Mimir store-gateways by running the cluster for 24 hours before validating historical queries; (4) schedule cutover during a low-traffic maintenance window; (5) retain the source architecture in read-only mode for 48 hours post-cutover as a rollback option.

---

