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
