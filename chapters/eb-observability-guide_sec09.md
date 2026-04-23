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
