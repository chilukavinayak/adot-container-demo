# Dimensional Research: Amazon Managed Prometheus (AMP) and Amazon Managed Grafana (AMG)

**Research Date:** 2025  
**Focus Areas:** Private networking, security, workspace configuration, IAM policies, remote write setup  
**Sources:** AWS official documentation, Grafana Labs documentation, AWS samples, Terraform registry, AWS re:Post  

---

## Table of Contents
1. [Amazon Managed Prometheus (AMP) - Overview](#1-amazon-managed-prometheus-amp)
2. [AMP Workspace Creation and Endpoint Format](#2-amp-workspace-creation)
3. [AMP VPC Endpoint and Private Access](#3-amp-vpc-endpoint-private-access)
4. [Prometheus Remote Write Configuration for AMP](#4-prometheus-remote-write-configuration)
5. [Amazon Managed Grafana (AMG) - Overview](#5-amazon-managed-grafana-amg)
6. [AMG Workspace Setup and Authentication](#6-amg-workspace-setup)
7. [AMG Network Access Control and VPC](#7-amg-network-access)
8. [IAM Policies - AMP](#8-iam-policies-amp)
9. [IAM Policies - AMG](#9-iam-policies-amg)
10. [Connecting AMG to AMP as Data Source](#10-amg-amp-datasource)
11. [Costs, Limits, and Quotas](#11-costs-limits-quotas)
12. [Security Best Practices](#12-security-best-practices)
13. [Terraform Examples](#13-terraform-examples)
14. [Key Citations](#14-citations)

---

## 1. Amazon Managed Prometheus (AMP) - Overview

Amazon Managed Service for Prometheus (AMP) is a fully managed, Prometheus-compatible monitoring service that makes it easy to monitor containerized applications at scale [^137^]. It is a serverless service, so users do not need to manage the underlying Prometheus infrastructure (storage, scaling, patching, high availability).

**Key characteristics:**
- Prometheus-compatible: Uses PromQL for querying and the Prometheus remote_write protocol for metric ingestion
- Serverless: No infrastructure to manage; AWS handles scaling, availability, and maintenance
- Regional service: Workspaces are created in a specific AWS region
- IAM-authenticated: All endpoints require AWS SigV4 signed requests; no username/password authentication
- Integration: Native integration with Amazon Managed Grafana, EKS, CloudWatch, and AWS Distro for OpenTelemetry

**Service prefix in IAM:** `aps`  
**Service endpoint pattern:** `aps-workspaces.{region}.amazonaws.com`  
**Supported data plane operations:** `aps:RemoteWrite`, `aps:QueryMetrics`, `aps:GetSeries`, `aps:GetLabels`, `aps:GetMetricMetadata` [^71^]

---

## 2. AMP Workspace Creation

### 2.1 Creating a Workspace

An AMP workspace is the primary logical container for storing and querying Prometheus metrics. Each workspace has:
- A unique workspace ID (e.g., `ws-abc123-def456`)
- An optional human-readable alias
- A remote write endpoint (for metric ingestion)
- A query endpoint (for PromQL queries)

**AWS CLI:**
```bash
# Create workspace
aws amp create-workspace --alias "production-metrics" --region us-east-1

# List workspaces
aws amp list-workspaces --region us-east-1

# Get workspace details
aws amp describe-workspace --workspace-id ws-xxxxx --region us-east-1
```

**Terraform:**
```hcl
resource "aws_prometheus_workspace" "example" {
  alias       = "production-metrics"
  kms_key_arn = aws_kms_key.example.arn  # Optional: customer-managed CMK
  
  tags = {
    Environment = "production"
    Team        = "platform"
  }
}
```

**Note:** `kms_key_arn` is immutable after workspace creation [^128^][^133^]. Choose encryption strategy before creating the workspace.

### 2.2 Endpoint URL Formats

After workspace creation, two primary endpoints are available [^72^]:

| Purpose | Endpoint Format |
|---------|-----------------|
| Remote Write (Ingestion) | `https://aps-workspaces.{region}.amazonaws.com/workspaces/{workspace-id}/api/v1/remote_write` |
| Query (PromQL) | `https://aps-workspaces.{region}.amazonaws.com/workspaces/{workspace-id}/` |

**Example:**
```
Remote Write: https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-abc123-def456/api/v1/remote_write
Query:        https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-abc123-def456/
```

**Note:** The query endpoint is used without `/api/v1/query` suffix when configuring Grafana data source; Grafana appends the path automatically [^91^].

---

## 3. AMP VPC Endpoint and Private Access

### 3.1 VPC Endpoint Support

**YES** - Amazon Managed Service for Prometheus supports VPC endpoints via AWS PrivateLink [^91^]. This allows metric ingestion and querying to remain entirely within the AWS network without traversing the public internet.

**VPC Endpoint Service Name:** `com.amazonaws.{region}.aps-workspaces`

**Example:** `com.amazonaws.us-east-1.aps-workspaces`

### 3.2 Setting Up the VPC Endpoint

1. Navigate to **VPC -> Endpoints -> Create Endpoint**
2. Choose **AWS services**
3. Search for `com.amazonaws.{region}.aps-workspaces`
4. Select your VPC and subnets (preferably private subnets)
5. Attach a security group that allows outbound HTTPS (port 443) from your scrapers/collectors
6. Enable **Private DNS names** (recommended)

```
Key setting: The security group for the VPC endpoint should allow
inbound HTTPS (port 443) from the security groups of your Prometheus
scrapers, OpenTelemetry collectors, or EC2 instances.
```

**Important note from AWS docs:** "You do not need to change the settings for AMP. AMP calls other AWS services using either public endpoints or private interface VPC endpoints, whichever are in use. For example, if you create an interface VPC endpoint for AMP, and you already have metrics flowing to AMP from resources located on your VPC, these metrics begin flowing through the interface VPC endpoint by default." [^91^]

### 3.3 Private Access Architecture

```
+------------------+      PrivateLink      +------------------+
|  EC2/EKS (VPC)   | <-------------------> | AMP Workspace    |
|  Prometheus/OTel |    VPC Endpoint       | (aps-workspaces) |
|  (sigv4 signed)  |                       |                  |
+------------------+                       +------------------+
       |                                           |
       |  No internet traversal                      |
       |                                           |
  Private Subnet                              AWS Managed
  (10.0.x.x)                                  Service
```

### 3.4 Alternative: NAT Gateway Pattern

If VPC endpoints are not used, Prometheus remote_write traffic from private subnets must egress via:
- **NAT Gateway** (for outbound-only internet access)
- **Internet Gateway** (for subnets with public IPs)

Best practice for private subnets is to use the VPC endpoint to avoid NAT Gateway data transfer costs and keep traffic private.

---

## 4. Prometheus Remote Write Configuration

### 4.1 Basic Prometheus remote_write Block

Prometheus server configuration (`prometheus.yml`) for writing metrics to AMP [^72^]:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'my-application'
    static_configs:
      - targets: ['localhost:8080']

remote_write:
  - url: "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-abc123-def456/api/v1/remote_write"
    sigv4:
      region: us-east-1
    queue_config:
      max_samples_per_send: 1000
      max_shards: 200
      capacity: 2500
```

### 4.2 OpenTelemetry Collector Configuration

For the AWS Distro for OpenTelemetry (ADOT) Collector with AMP [^19^]:

```yaml
exporters:
  prometheusremotewrite:
    endpoint: "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-abc123-def456/api/v1/remote_write"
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
      receivers: [prometheus]
      exporters: [prometheusremotewrite]
```

### 4.3 SigV4 Authentication Options

SigV4 signing can be configured in multiple ways [^72^]:

| Method | Description | Use Case |
|--------|-------------|----------|
| Built-in `sigv4` (Prometheus 2.26+) | Native Prometheus SigV4 support | Self-managed Prometheus |
| ADOT `sigv4auth` extension | OpenTelemetry native | EKS, ECS, EC2 with OTel |
| `aws-sigv4-proxy` sidecar | Proxy that signs requests | Legacy setups, Docker |
| IAM instance profile | EC2 instance role credentials | EC2-based scrapers |
| IRSA (IAM Roles for Service Accounts) | EKS pod role credentials | EKS-based scrapers (recommended) |

### 4.4 Queue Configuration Tuning

For high-volume ingestion, tune the `queue_config` block [^72^]:

```yaml
remote_write:
  - url: "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-xxx/api/v1/remote_write"
    sigv4:
      region: us-east-1
    queue_config:
      capacity: 10000          # Per-shard buffer (3-10x max_samples_per_send)
      max_shards: 50           # Max parallel outgoing connections
      min_shards: 1            # Starting shards
      max_samples_per_send: 2000  # Batch size per request
      batch_send_deadline: 10s    # Max wait before sending partial batch
      min_backoff: 30ms           # Initial retry backoff
      max_backoff: 5s             # Max retry backoff
    write_relabel_configs:
      - source_labels: [__name__]
        regex: 'go_.*'          # Drop unneeded metrics
        action: drop
```

---

## 5. Amazon Managed Grafana (AMG) - Overview

Amazon Managed Grafana (AMG) is a fully managed service for Grafana, the popular open-source analytics and visualization platform [^25^].

**Key characteristics:**
- Fully managed: No infrastructure to manage; AWS handles scaling, patching, and availability
- Supports Grafana versions: `8.4`, `9.4`, and `10.4` [^148^]
- Authentication: Supports AWS IAM Identity Center (AWS_SSO) and SAML 2.0
- Data sources: Pre-integrated with AWS services (CloudWatch, Prometheus, X-Ray, etc.)
- Network access: Supports public access, VPC endpoint-based access, and prefix list restrictions

**Service prefix in IAM:** `grafana`

---

## 6. AMG Workspace Setup

### 6.1 Creating a Workspace

**Terraform example [^74^]:**
```hcl
resource "aws_grafana_workspace" "monitoring" {
  name                     = "production-grafana"
  account_access_type      = "CURRENT_ACCOUNT"    # or "ORGANIZATION"
  authentication_providers = ["AWS_SSO"]            # or ["SAML"] or both
  permission_type          = "SERVICE_MANAGED"     # or "CUSTOMER_MANAGED"
  role_arn                 = aws_iam_role.grafana.arn
  data_sources             = ["CLOUDWATCH", "PROMETHEUS", "XRAY"]
  
  tags = {
    Environment = "production"
  }
}
```

**Configuration options:**

| Parameter | Valid Values | Description |
|-----------|--------------|-------------|
| `account_access_type` | `CURRENT_ACCOUNT`, `ORGANIZATION` | Scope of data source access |
| `authentication_providers` | `AWS_SSO`, `SAML` | User authentication method |
| `permission_type` | `SERVICE_MANAGED`, `CUSTOMER_MANAGED` | Who manages IAM roles |
| `data_sources` | `CLOUDWATCH`, `PROMETHEUS`, `XRAY`, `TIMESTREAM`, `SITEWISE`, `ATHENA`, `REDSHIFT`, `AMAZON_OPENSEARCH_SERVICE`, `TWINMAKER` | Allowed data sources |
| `notification_destinations` | `SNS` | Alert notification channel |

### 6.2 Authentication Methods

**Option 1: AWS IAM Identity Center (AWS_SSO)** [^25^][^146^]
- Requires IAM Identity Center to be enabled in the AWS account
- Users sign in through the AWS access portal
- Supports automatic user/group assignment from IAM Identity Center
- Recommended for teams already using AWS SSO

**Option 2: SAML 2.0** [^21^][^74^][^75^]
- Supports external identity providers (Azure AD/Entra ID, Okta, Google Workspace, etc.)
- SP-initiated SSO only (login starts from Grafana)
- Supports group-based role mapping:
  - Assertion attribute `role` maps to Grafana roles (`Admin`, `Editor`, `Viewer`)
  - Group claim values determine role assignment
- Configuration steps:
  1. Get Service Provider metadata from AMG workspace (Entity ID, ACS URL, Login URL)
  2. Create application in IdP with the SP metadata
  3. Import IdP metadata URL or XML into AMG SAML configuration
  4. Configure assertion attribute mappings
  5. Assign users/groups in IdP

**Option 3: Both AWS_SSO and SAML** [^148^]
- Both authentication methods can be enabled simultaneously

### 6.3 Permission Types

| Type | Description | When to Use |
|------|-------------|-------------|
| `SERVICE_MANAGED` | AMG automatically creates IAM roles and policies | Quick setup, standard permissions |
| `CUSTOMER_MANAGED` | You manage all IAM roles and policy attachments | Custom permissions, least-privilege requirements |

### 6.4 User and Team Management

**With IAM Identity Center:**
1. Create workspace -> Go to workspace details
2. Click **Assign user/group**
3. Select IAM Identity Center users/groups
4. Assign role: `Admin`, `Editor`, or `Viewer` [^146^]

**With SAML:**
- Users are JIT-provisioned on first login
- Role determined by SAML assertion attribute values
- Groups configured in the IdP are mapped via assertion attributes

**Grafana roles:** [^143^]
- **Admin**: Full workspace management (users, data sources, dashboards, alerts)
- **Editor**: Create/edit dashboards and alerts, cannot manage users/data sources
- **Viewer**: Read-only access to dashboards

---

## 7. AMG Network Access Control

### 7.1 Network Access Options

AMG supports three network access modes [^146^]:

1. **Open Access** (default): Workspace URL is publicly reachable over the internet
2. **Restricted Access - VPC Endpoints**: Only specific VPC endpoints can access the workspace
3. **Restricted Access - Prefix Lists**: Only specific IP CIDR ranges (via managed prefix lists) can access

### 7.2 VPC Endpoint for AMG Workspace

**VPC Endpoint Service Name:** `com.amazonaws.{region}.grafana-workspace` [^145^][^20^]

**Example:** `com.amazonaws.us-east-1.grafana-workspace`

**Setup:**
```
VPC -> Endpoints -> Create Endpoint
  - Service category: AWS services
  - Service name: com.amazonaws.{region}.grafana-workspace
  - VPC: Your VPC
  - Subnets: Private subnets in multiple AZs
  - Security Group: Allow inbound HTTPS (443) from your corporate network
  - Private DNS: Enabled (recommended)
```

**Important:** Only interface VPC endpoints for the `grafana-workspace` service can be specified. Other VPC endpoints will be ignored [^145^].

### 7.3 Restricted Access with Prefix Lists

For organizations that need IP-based access control without VPC endpoints [^146^]:

1. Create a **Managed Prefix List** in VPC console
2. Add your organization's public IP CIDR blocks
3. When creating/updating AMG workspace, select **Restricted access**
4. Choose **Prefix lists** and select your prefix list(s)

### 7.4 Outbound VPC Configuration for Data Sources

AMG can connect to data sources inside a VPC (e.g., self-managed Prometheus, RDS, OpenSearch) [^141^]:

```hcl
resource "aws_grafana_workspace" "monitoring" {
  # ... other config ...
  
  vpc_configuration {
    subnet_ids         = [aws_subnet.private_a.id, aws_subnet.private_b.id]
    security_group_ids = [aws_security_group.grafana_outbound.id]
  }
}
```

The `vpc_configuration` block tells AMG to create an outbound network connection into your VPC to reach private data sources. This is separate from the inbound network access control.

**Supported for VPC data source access in regions:** US East (Ohio), US East (N. Virginia), US West (Oregon), EU (Ireland), EU (Frankfurt), Asia Pacific (Sydney), Asia Pacific (Tokyo) [^141^]

---

## 8. IAM Policies - AMP

### 8.1 AMP Resource Policy (Workspace-Level)

AMP uses a **resource policy** attached to each workspace to control access. This is separate from IAM identity policies [^71^].

**Available actions:**

| Action | Description | Access Level |
|--------|-------------|--------------|
| `aps:RemoteWrite` | Write metrics via remote_write | Write |
| `aps:QueryMetrics` | Execute PromQL queries | Read |
| `aps:GetSeries` | Retrieve time series | Read |
| `aps:GetLabels` | Retrieve label names/values | Read |
| `aps:GetMetricMetadata` | Retrieve metric metadata | Read |

**Resource policy - Same account access:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": [
        "aps:RemoteWrite",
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

**Resource policy - Cross-account access:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::999999999999:root"
      },
      "Action": [
        "aps:RemoteWrite",
        "aps:QueryMetrics"
      ],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

**Resource policy - Grafana service access (read-only):**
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
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

### 8.2 IAM Role for EC2 Instance to Write to AMP

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMPRemoteWrite",
      "Effect": "Allow",
      "Action": [
        "aps:RemoteWrite"
      ],
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-abc123-def456"
    }
  ]
}
```

### 8.3 IAM Role for Querying AMP (Grafana/Read-Only)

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

### 8.4 EKS IRSA (IAM Roles for Service Accounts)

For EKS-based collectors, use IRSA instead of instance profiles [^72^]:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: otel-collector
  namespace: monitoring
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/OTelCollectorAMPWriteRole
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: monitoring
spec:
  template:
    spec:
      serviceAccountName: otel-collector
      containers:
        - name: otel-collector
          image: public.ecr.aws/aws-observability/aws-otel-collector:latest
```

### 8.5 IAM Actions for Workspace Management

| Action | Description |
|--------|-------------|
| `aps:CreateWorkspace` | Create a new workspace |
| `aps:DeleteWorkspace` | Delete a workspace |
| `aps:DescribeWorkspace` | Get workspace details |
| `aps:ListWorkspaces` | List all workspaces |
| `aps:UpdateWorkspaceAlias` | Update workspace alias |
| `aps:CreateRuleGroupsNamespace` | Create recording/alerting rules |
| `aps:PutAlertManagerDefinition` | Configure alert manager |
| `aps:CreateLoggingConfiguration` | Enable CloudWatch logging |
| `aps:CreateScraper` | Create a managed scraper |

---

## 9. IAM Policies - AMG

### 9.1 AMG IAM Actions

The following IAM actions are available for Amazon Managed Grafana [^147^]:

| Action | Access Level | Description |
|--------|--------------|-------------|
| `grafana:CreateWorkspace` | Write | Create workspace |
| `grafana:DescribeWorkspace` | Read | View workspace details |
| `grafana:UpdateWorkspace` | Write | Modify workspace |
| `grafana:DeleteWorkspace` | Write | Delete workspace |
| `grafana:ListWorkspaces` | List | List all workspaces |
| `grafana:CreateWorkspaceApiKey` | Write | Create API key |
| `grafana:CreateWorkspaceServiceAccount` | Write | Create service account |
| `grafana:UpdatePermissions` | Permissions | Manage workspace permissions |
| `grafana:ListPermissions` | Permissions | List workspace permissions |
| `grafana:UpdateWorkspaceAuthentication` | Write | Update SAML/SSO config |
| `grafana:DescribeWorkspaceAuthentication` | Read | View authentication config |

### 9.2 Least-Privilege Policy for AMG Administrators

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AMGManageWorkspaces",
      "Effect": "Allow",
      "Action": [
        "grafana:CreateWorkspace",
        "grafana:DescribeWorkspace",
        "grafana:DescribeWorkspaceAuthentication",
        "grafana:DescribeWorkspaceConfiguration",
        "grafana:UpdateWorkspace",
        "grafana:UpdateWorkspaceAuthentication",
        "grafana:UpdateWorkspaceConfiguration",
        "grafana:UpdatePermissions",
        "grafana:ListPermissions",
        "grafana:ListWorkspaces",
        "grafana:DeleteWorkspace",
        "grafana:TagResource",
        "grafana:UntagResource",
        "grafana:ListTagsForResource"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

### 9.3 Trust Policy for AMG Workspace Role

When using `CUSTOMER_MANAGED` permission type, the workspace assumes a role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "grafana.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

---

## 10. Connecting AMG to AMP as Data Source

### 10.1 Data Source Configuration

To connect AMG to AMP within the same AWS account [^102^]:

1. In AMG workspace, go to **Configuration -> Data sources**
2. Click **Add data source**
3. Select **Amazon Managed Service for Prometheus**
4. Configure:
   - **URL**: `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-xxx/`
   - **Auth**: SigV4 auth enabled
   - **Authentication Provider**: `Workspace IAM role` (for AMG) or `AWS SDK Default`
   - **Default Region**: Workspace region
5. Click **Save & test**

### 10.2 Provisioning Configuration (YAML)

```yaml
apiVersion: 1
datasources:
  - name: 'AMP Production'
    type: 'grafana-amazonprometheus-datasource'
    url: 'https://aps-workspaces.us-west-2.amazonaws.com/workspaces/ws-12345678-1234-1234-1234-123456789012/'
    jsonData:
      httpMethod: 'POST'
      sigV4Auth: true
      sigV4AuthType: 'default'  # Uses workspace IAM role
      sigV4Region: 'us-west-2'
```

### 10.3 AMP Resource Policy for Grafana

The AMP workspace must have a resource policy allowing the Grafana service principal to query [^71^]:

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
      "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-xxx"
    }
  ]
}
```

**Note:** When using `SERVICE_MANAGED` permissions in AMG, the console can automate this resource policy creation.

---

## 11. Costs, Limits, and Quotas

### 11.1 AMP Pricing (as of 2025)

| Dimension | Price (First 2B samples) | Price (Next 250B) | Price (Over 252B) |
|-----------|-------------------------|-------------------|-------------------|
| Metrics ingestion | $0.90 per 10M samples | $0.35 per 10M | $0.16 per 10M |
| Metrics storage | $0.03 per GB-month | $0.03 per GB-month | $0.03 per GB-month |
| Query processing | $0.10 per billion samples scanned | - | - |

Source: [^109^] (Note: Check current pricing at aws.amazon.com/prometheus/pricing/)

**Default metric retention:** 150 days (not configurable per workspace) [^72^]

### 11.2 AMP Quotas and Limits

| Limit | Default | Notes |
|-------|---------|-------|
| Workspaces per region per account | 10 | Can be increased via Service Quotas |
| Active time series per workspace | Varies | Label-based limits now supported [^138^] |
| Ingestion rate per workspace | Varies | Monitor via CloudWatch `IngestionRate` metric |
| Alert rules per workspace | Varies | Check current limits in console |
| Rule groups per workspace | 100 | Can be increased |
| Scrapers per workspace | 10 | For managed scrapers |

**CloudWatch metrics available:** `IngestionRate`, `ActiveSeries`, `QueryMetricsTPS`, `DiscardedSamples` [^138^]

### 11.3 AMG Pricing

AMG pricing is based on:
- **License edition**: Enterprise or standard
- **Active users per workspace** (billed monthly)
- **Data query volume**

Check current pricing at: aws.amazon.com/grafana/pricing/

### 11.4 Cost Optimization Best Practices

1. **Control label cardinality** - Avoid high-cardinality labels like `request_id`, `user_id` [^137^]
2. **Increase scrape intervals** where 30s or 60s is acceptable (halves or thirds ingestion)
3. **Drop unneeded metrics** at the collector using `write_relabel_configs`
4. **Use separate workspaces** for dev/test vs production to prevent test noise from inflating costs
5. **Use VPC endpoints** instead of NAT Gateway to avoid data transfer charges

---

## 12. Security Best Practices

### 12.1 Network Security

**AMP:**
- Use VPC endpoints (`com.amazonaws.{region}.aps-workspaces`) for private ingestion [^91^]
- Restrict VPC endpoint security groups to only collector/scraper subnets
- Monitor endpoint access with VPC Flow Logs

**AMG:**
- Use VPC endpoints (`com.amazonaws.{region}.grafana-workspace`) for private workspace access [^145^]
- Apply prefix lists to restrict access to corporate IP ranges
- Enable VPC configuration for secure data source connections [^141^]

### 12.2 IAM Security

- **Least privilege**: Grant only the specific `aps:*` actions needed [^71^]
- **Separate roles for write vs read**: Ingestion roles should NOT have query permissions
- **Use IAM roles, not access keys**: IRSA for EKS, instance profiles for EC2, task roles for ECS
- **Resource-scoped policies**: Always specify the workspace ARN, not `*`

### 12.3 Encryption

**AMP:**
- All data encrypted in transit via TLS (HTTPS endpoints)
- Default: AWS-owned encryption keys at rest
- Option: Customer-managed KMS key (`kms_key_arn` at workspace creation) [^128^]
- KMS key is immutable after creation

**AMG:**
- TLS in transit for all connections
- At-rest encryption managed by AWS
- Optional KMS key for workspace encryption

### 12.4 Monitoring and Audit

- Enable CloudTrail for workspace management API audit logging
- Enable CloudWatch logging on AMP workspaces for operational insights [^128^]
- Monitor AMP CloudWatch metrics: `IngestionRate`, `ActiveSeries`, `DiscardedSamples`
- Set up alerts on `DiscardedSamples` to detect throttling [^144^]

### 12.5 Common Security Mistakes to Avoid

- Granting `aps:*` on `*` to broad roles
- Using one shared workspace for all environments
- Storing AWS access keys in Prometheus config files
- Exposing Grafana publicly without strong authentication
- Embedding PII in metric labels (service names, hostnames can be sensitive)

---

## 13. Terraform Examples

### 13.1 Complete AMP + AMG Stack

```hcl
# Variables
variable "region" {
  default = "us-east-1"
}

# AMP Workspace
resource "aws_prometheus_workspace" "monitoring" {
  alias       = "production-metrics"
  kms_key_arn = aws_kms_key.monitoring.arn

  tags = {
    Environment = "production"
  }
}

# AMP Resource Policy - Allow Grafana to query
resource "aws_prometheus_resource_policy" "grafana_access" {
  workspace_id = aws_prometheus_workspace.monitoring.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "grafana.amazonaws.com"
        }
        Action = [
          "aps:QueryMetrics",
          "aps:GetSeries",
          "aps:GetLabels",
          "aps:GetMetricMetadata"
        ]
        Resource = aws_prometheus_workspace.monitoring.arn
      }
    ]
  })
}

# VPC Endpoint for AMP (private ingestion)
resource "aws_vpc_endpoint" "amp" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.aps-workspaces"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.amp_endpoint.id]
  private_dns_enabled = true
}

# Security group for AMP VPC endpoint
resource "aws_security_group" "amp_endpoint" {
  name_prefix = "amp-endpoint-"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
    description = "HTTPS from VPC for AMP"
  }
}

# KMS Key for AMP encryption
resource "aws_kms_key" "monitoring" {
  description             = "KMS key for AMP workspace encryption"
  deletion_window_in_days = 7
  enable_key_rotation     = true
}

# AMG Workspace
resource "aws_grafana_workspace" "monitoring" {
  name                     = "production-grafana"
  account_access_type      = "CURRENT_ACCOUNT"
  authentication_providers = ["AWS_SSO"]
  permission_type          = "SERVICE_MANAGED"
  role_arn                 = aws_iam_role.grafana_workspace.arn
  data_sources             = ["CLOUDWATCH", "PROMETHEUS", "XRAY"]
  grafana_version          = "10.4"

  network_access_control {
    prefix_list_ids = [aws_ec2_managed_prefix_list.corp_access.id]
  }

  tags = {
    Environment = "production"
  }
}

# VPC Endpoint for AMG (private workspace access)
resource "aws_vpc_endpoint" "amg" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.grafana-workspace"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.amg_endpoint.id]
  private_dns_enabled = true
}

# IAM Role for Grafana workspace
resource "aws_iam_role" "grafana_workspace" {
  name = "grafana-workspace-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "grafana.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

# Outputs
output "amp_workspace_endpoint" {
  value = aws_prometheus_workspace.monitoring.prometheus_endpoint
}

output "amg_workspace_endpoint" {
  value = aws_grafana_workspace.monitoring.endpoint
}
```

### 13.2 IAM Role for EC2 Ingestion

```hcl
resource "aws_iam_role" "amp_ingest" {
  name = "amp-ingest-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "amp_ingest" {
  name = "amp-ingest-policy"
  role = aws_iam_role.amp_ingest.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid    = "AMPRemoteWrite"
      Effect = "Allow"
      Action = ["aps:RemoteWrite"]
      Resource = aws_prometheus_workspace.monitoring.arn
    }]
  })
}

resource "aws_iam_instance_profile" "amp_ingest" {
  name = "amp-ingest-profile"
  role = aws_iam_role.amp_ingest.name
}
```

---

## 14. Key Citations

| Ref | Source | Key Information |
|-----|--------|-----------------|
| [^19^] | OneUptime Blog | OTel Collector Prometheus remote write exporter config with SigV4 |
| [^20^] | GitHub hashicorp/terraform-provider-aws | AMG network access control - VPC endpoint and prefix list options |
| [^21^] | CloudKeeper Blog | AMG SAML integration with IAM Identity Center step-by-step |
| [^22^] | IBM Kubecost Docs | AMP + Kubecost remote_write integration with Helm values |
| [^23^] | AWS OTel Docs | ADOT collector advanced Prometheus remote write configurations |
| [^24^] | GroundCover Blog | Prometheus remote write tuning, queue_config parameters |
| [^25^] | Medium - Ranji niganeshan | AMG workspace creation with VPC endpoint and IAM Identity Center |
| [^71^] | Pulumi Guides - AMP Resource Policy | AMP resource policy actions: aps:RemoteWrite, aps:QueryMetrics, etc. |
| [^72^] | OneUptime - Setup AMP | Complete AMP setup guide with remote_write config, SigV4, cost info |
| [^74^] | William Khoo Blog | AMG Terraform + SAML with Entra ID integration |
| [^75^] | SAML Doc - Okta AMG | Okta SAML 2.0 configuration for AMG |
| [^91^] | GitHub aws-samples/prometheus-grafana | AWS samples: AMP VPC endpoint (`com.amazonaws.{region}.aps-workspaces`) |
| [^91^] | GitHub aws-samples | AMP PrivateLink setup, Grafana dashboard imports |
| [^102^] | Grafana Docs - Prometheus AWS Auth | AMG data source configuration with SigV4 |
| [^103^] | CloudPosse - managed-prometheus | Terraform component for AMP workspace with VPC endpoint |
| [^106^] | AWS re:Post - AMG IAM Role | Discussion on AMG workspace permissions for IAM roles |
| [^107^] | Grafana Docs - AWS Auth Methods | Workspace IAM role, assume role, credentials options |
| [^109^] | Sysdig Blog | AMP cost comparison and pricing analysis |
| [^110^] | terraform-aws-modules/AMP | Terraform module for AMP resources |
| [^111^] | Terraform Registry - aws_prometheus_workspace | Official Terraform AMP workspace resource |
| [^127^] | Upbound provider-aws-grafana | AMG network access control with `com.amazonaws.{region}.grafana-workspace` |
| [^128^] | Pulumi - AMP Workspace | Workspace creation with KMS and CloudWatch logging |
| [^133^] | GitHub - AMP KMS support | AMP customer-managed KMS key support in Terraform |
| [^137^] | DevOps School - AMP Tutorial | Comprehensive AMP tutorial with limits, pricing, security |
| [^138^] | aws-news.com | AMP label-based active series limits |
| [^139^] | Grafana Cloud PrivateLink docs | VPC endpoint setup for Grafana Cloud (reference pattern) |
| [^141^] | AWS re:Post - AMG VPC Data Sources | AMG VPC connectivity for private data sources |
| [^142^] | Grafana - Assume Role | AWS Grafana Assume Role for data sources (now in Grafana Cloud) |
| [^143^] | Grafana Docs - Roles | Grafana roles: Admin, Editor, Viewer |
| [^145^] | Upbound provider-aws-grafana | AMG workspace VPC endpoint service name confirmed |
| [^146^] | Dev.to - AWS Managed Grafana | Step-by-step AMG creation with all options |
| [^147^] | AWS Fundamentals - Grafana IAM | Complete list of 25 Grafana IAM actions |
| [^148^] | Pulumi - aws.grafana.Workspace | AMG workspace resource with all configuration options |
| [^149^] | permissions.cloud - Grafana IAM | Detailed IAM action definitions for AMG |

---

## Summary of Key Findings

1. **AMP supports VPC endpoints** via AWS PrivateLink using service name `com.amazonaws.{region}.aps-workspaces`, enabling fully private metric ingestion without internet traversal.

2. **AMG supports VPC endpoints** for workspace access via service name `com.amazonaws.{region}.grafana-workspace`, plus managed prefix lists for IP-based access control.

3. **Authentication for AMP** is exclusively IAM/SigV4 - no username/password. The `sigv4` section in Prometheus remote_write config handles this natively in Prometheus 2.26+.

4. **Authentication for AMG** supports AWS IAM Identity Center (SSO) and/or SAML 2.0. Group-based role mapping allows automatic Grafana role assignment.

5. **AMP IAM actions** use the `aps:` prefix with five key actions: `RemoteWrite`, `QueryMetrics`, `GetSeries`, `GetLabels`, `GetMetricMetadata`. Access is controlled via workspace resource policies.

6. **AMG IAM actions** use the `grafana:` prefix with 25+ actions for workspace CRUD, permissions management, and API key/service account management.

7. **Default AMP retention is 150 days** (not configurable). Cost optimization focuses on controlling label cardinality and dropping unneeded metrics.

8. **Security best practices**: Use VPC endpoints, separate read/write IAM roles, customer-managed KMS keys for sensitive data, and CloudTrail/CloudWatch for audit and monitoring.
