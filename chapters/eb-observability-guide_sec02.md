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
