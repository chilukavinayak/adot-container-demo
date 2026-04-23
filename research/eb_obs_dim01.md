# AWS Elastic Beanstalk Docker Platform: Multi-Container Applications with Sidecar Patterns

## Research Report - Deep Dive

**Date:** 2025-07-18
**Scope:** AWS Elastic Beanstalk Docker platform for multi-container applications with sidecar patterns, private subnet deployment, and VPC endpoint configuration.
**Sources:** AWS Official Documentation, AWS re:Post, Serverfault, Stack Overflow, Medium technical blogs, GitHub AWS roadmap/issues.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Dockerrun.aws.json Format Reference](#2-dockerrunawsjson-format-reference)
3. [Modern Docker Compose Approach (Recommended)](#3-modern-docker-compose-approach-recommended)
4. [Sidecar Container Patterns on EB](#4-sidecar-container-patterns-on-eb)
5. [Network Mode and Container Communication](#5-network-mode-and-container-communication)
6. [Private Subnet Deployment](#6-private-subnet-deployment)
7. [VPC Endpoint Requirements](#7-vpc-endpoint-requirements)
8. [IAM Instance Profile Requirements](#8-iam-instance-profile-requirements)
9. [Limitations and Gotchas](#9-limitations-and-gotchas)
10. [Reference Configurations](#10-reference-configurations)

---

## 1. Executive Summary

AWS Elastic Beanstalk offers two distinct Docker platform branches for containerized workloads [^30^]:

| Platform Branch | Use Case | Multi-Container Support | Format |
|----------------|----------|------------------------|--------|
| **Docker running on AL2/AL2023** | New deployments, simpler apps | Yes - Docker Compose | `docker-compose.yml` or `Dockerrun.aws.json` v1/v3 |
| **ECS running on AL2/AL2023** | Migration from retired AL1 Multi-container Docker | Yes - ECS Task Definitions | `Dockerrun.aws.json` v2 |

**Key Recommendation from AWS:** If you don't have an existing ECS-based platform environment, use the **"Docker running on 64bit AL2023"** platform branch. It offers a simpler approach and requires fewer resources [^30^].

**Critical Finding on Dockerrun.aws.json v3:** The v3 format is **not** a containerDefinitions-based JSON like v2. Instead, "version 3" in EB context means **Docker Compose v3 format** - i.e., the platform expects a `docker-compose.yml` file (Compose file format v3.x), NOT a `Dockerrun.aws.json` with `"AWSEBDockerrunVersion": 3` [^41^]. The error message confirms: *"Elastic Beanstalk only supports version 1 for non compose app and version 3 for compose app"* [^41^].

---

## 2. Dockerrun.aws.json Format Reference

### 2.1 Version 1 - Single Container (Non-Compose)

Used for single-container deployments on the Docker platform.

```json
{
  "AWSEBDockerrunVersion": "1",
  "Image": {
    "Name": "123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
    "Update": "true"
  },
  "Ports": [
    {
      "ContainerPort": "8080",
      "HostPort": "8080"
    }
  ],
  "Volumes": [
    {
      "HostDirectory": "/var/log/app",
      "ContainerDirectory": "/var/log/app"
    }
  ],
  "Logging": "/var/log/app",
  "Entrypoint": "/app/start.sh",
  "Command": "node server.js"
}
```

**Key fields:**
- `AWSEBDockerrunVersion`: Must be `"1"` for single-container
- `Image.Name`: Docker image URI (ECR, Docker Hub, or private registry)
- `Image.Update`: `"true"` to pull latest image on deployment
- `Ports`: Array of port mappings (container to host)
- `Volumes`: Host-to-container volume mounts
- `Logging`: Container directory to stream to CloudWatch

### 2.2 Version 2 - ECS Multi-Container (Legacy/ECS Platform Only)

**IMPORTANT:** Version 2 is ONLY for the **ECS managed platform branch**. It uses ECS Task Definitions under the hood [^30^][^45^].

```json
{
  "AWSEBDockerrunVersion": 2,
  "containerDefinitions": [
    {
      "name": "web-app",
      "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/web-app:latest",
      "essential": true,
      "memory": 512,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 3000
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "links": ["backend-api"],
      "mountPoints": [
        {
          "sourceVolume": "app-logs",
          "containerPath": "/var/log/app"
        }
      ]
    },
    {
      "name": "backend-api",
      "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/api:latest",
      "essential": false,
      "memory": 256,
      "portMappings": [
        {
          "hostPort": 8080,
          "containerPort": 8080
        }
      ]
    }
  ],
  "volumes": [
    {
      "name": "app-logs",
      "host": {
        "sourcePath": "/var/log/app"
      }
    }
  ],
  "family": "my-task-family"
}
```

**Key fields:**
- `AWSEBDockerrunVersion`: `2` (integer, not string)
- `containerDefinitions`: Array of container specs (ECS-style)
  - `name`: Container name
  - `image`: Docker image URI
  - `essential`: If true, task fails when this container exits
  - `memory`: Memory limit in MB
  - `portMappings`: Host-to-container port mapping
  - `environment`: Key-value env vars
  - `links`: Legacy Docker linking (deprecated, use networks instead)
  - `mountPoints`: Volume mounts referencing `volumes` array
- `volumes`: Named volumes for container-to-host or container-to-container sharing
- `family`: ECS task family name

### 2.3 Version 3 - Docker Compose (The "v3" Format)

The "v3" that EB references is the **Docker Compose file format version**, not a Dockerrun.aws.json format. When EB says it "supports version 3 for compose app" [^41^], it means you should provide a `docker-compose.yml` using Compose file format v3.x.

```yaml
# docker-compose.yml - This IS the "v3 format" EB expects
version: '3.8'

services:
  web:
    image: "123456789.dkr.ecr.us-east-1.amazonaws.com/web:latest"
    ports:
      - "80:8080"
    environment:
      - NODE_ENV=production
    depends_on:
      - redis
    mem_limit: 512m
    restart: always
    volumes:
      - /var/log/web:/var/log/web

  redis:
    image: "redis:7-alpine"
    mem_limit: 256m
    restart: always

  nginx-sidecar:
    image: "123456789.dkr.ecr.us-east-1.amazonaws.com/nginx-proxy:latest"
    ports:
      - "443:443"
    depends_on:
      - web
    mem_limit: 128m
    restart: always
```

---

## 3. Modern Docker Compose Approach (Recommended)

### 3.1 Platform Selection

For new multi-container deployments, use:
- **Platform:** Docker
- **Platform Branch:** Docker running on 64bit Amazon Linux 2023 (or AL2)
- **Configuration File:** `docker-compose.yml` [^30^][^34^]

### 3.2 Required docker-compose.yml Fields for EB

Based on migration experience from Dockerrun.aws.json v2 to docker-compose.yml [^30^]:

| EB Requirement | docker-compose.yml Field | Notes |
|----------------|-------------------------|-------|
| Memory limits | `mem_limit` | Required per container |
| Environment files | `env_file: .env` | Alternative to inline env vars |
| Non-essential containers | `restart: no` | For containers that were `essential: false` |
| Port mapping | `ports` | `host:container` format |
| Volume mounts | `volumes` | Host path or named volumes |
| Container dependencies | `depends_on` | Startup order |

### 3.3 Complete Multi-Container Example

```yaml
version: '3.8'

services:
  # Main application container
  web:
    image: "123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest"
    ports:
      - "8080:8080"
    environment:
      - NODE_ENV=production
      - REDIS_HOST=localhost
      - REDIS_PORT=6379
    depends_on:
      - redis
      - nginx-logger
    mem_limit: 1G
    restart: always
    volumes:
      - app-logs:/var/log/app

  # Sidecar: Redis cache (co-located)
  redis:
    image: "redis:7-alpine"
    mem_limit: 512m
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

  # Sidecar: nginx proxy / log shipper
  nginx-logger:
    image: "123456789.dkr.ecr.us-east-1.amazonaws.com/nginx-logger:latest"
    mem_limit: 256m
    restart: always
    volumes:
      - app-logs:/var/log/app:ro
    environment:
      - LOG_GROUP=/aws/elasticbeanstalk/myapp

  # Sidecar: monitoring agent (optional non-essential)
  datadog-agent:
    image: "datadog/agent:latest"
    mem_limit: 256m
    restart: no
    environment:
      - DD_APM_ENABLED=true
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro

volumes:
  app-logs:
  redis-data:
```

### 3.4 Source Bundle Structure

```
my-app/
├── docker-compose.yml          # Required - defines all containers
├── .ebextensions/              # Optional - EB configuration
│   ├── environment.config
│   ├── security.config
│   └── cloudwatch-logs.config
└── .platform/                  # Optional - AL2/AL2023 platform hooks
    └── nginx/
        └── nginx.conf
```

---

## 4. Sidecar Container Patterns on EB

### 4.1 What is a Sidecar on Elastic Beanstalk Docker Platform

A sidecar container is an auxiliary container that runs alongside the main application container to provide supporting functionality such as [^43^][^151^][^153^]:

- **Log shipping/aggregation** (e.g., Fluent Bit, Filebeat)
- **Monitoring/observability** (e.g., Datadog Agent, CloudWatch Agent)
- **Reverse proxy** (e.g., custom nginx for routing)
- **Message queue polling** (e.g., SQS daemon `simple-sqsd`) [^43^]
- **TLS termination**
- **Health check endpoints**

### 4.2 Implementing Sidecars in docker-compose.yml

All containers defined in `docker-compose.yml` run on the **same EC2 instance** and share the **same Docker network**. This enables sidecar patterns [^28^][^66^]:

```yaml
version: '3.8'

services:
  # Main application
  api:
    image: "123456789.dkr.ecr.us-east-1.amazonaws.com/api:latest"
    ports:
      - "8080:8080"
    mem_limit: 512m
    restart: always
    # Main app listens on 8080

  # Sidecar: SQS message polling daemon
  sqsd:
    image: "ghcr.io/fterrag/simple-sqsd:latest"
    mem_limit: 128m
    restart: always
    environment:
      # Sidecar reaches main app via localhost (same network namespace)
      SQSD_HTTP_URL: "http://localhost:8080/"
      SQSD_HTTP_CONTENT_TYPE: "application/json"
      SQSD_QUEUE_URL: "https://sqs.us-east-1.amazonaws.com/123456789/my-queue"
      SQSD_QUEUE_REGION: "us-east-1"
    # This sidecar polls SQS and POSTs messages to the main app
```

### 4.3 Sidecar Communication Patterns

| Pattern | Method | EB Docker Platform |
|---------|--------|-------------------|
| **Shared localhost** | Containers communicate via `localhost` | Works on default bridge network when using docker-compose |
| **Service name DNS** | Containers communicate via service name | Docker Compose creates default network with DNS |
| **Shared volumes** | Containers share files via named volumes | `volumes:` in docker-compose.yml |
| **Shared memory** | IPC between containers | Not directly supported |

**Important:** On the EB Docker platform (AL2/AL2023), Docker Compose creates a default bridge network. Containers can reach each other via **service name** (e.g., `http://redis:6379`) or **localhost** for port-based communication [^66^].

### 4.4 EB-Specific Sidecar: Nginx Reverse Proxy

Elastic Beanstalk uses nginx as the default reverse proxy. For multi-container setups where you need to route to specific services [^160^]:

```yaml
# .platform/nginx/conf.d/myapp.conf
upstream web_backend {
    server 127.0.0.1:5000;
    keepalive 256;
}

upstream api_backend {
    server 127.0.0.1:8080;
    keepalive 256;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://web_backend;
    }
    
    location /api/ {
        proxy_pass http://api_backend;
    }
}
```

Place this in `.platform/nginx/conf.d/` in your source bundle to override the default nginx configuration [^68^][^160^].

---

## 5. Network Mode and Container Communication

### 5.1 Default Network Behavior

The EB Docker platform uses Docker Compose, which creates a **default bridge network** for all services defined in `docker-compose.yml` [^28^][^34^].

Key characteristics:
- All containers on the same host share a private network
- Docker Compose DNS resolution allows reaching services by their **service name**
- Containers can communicate via **localhost** when ports are exposed
- No explicit network configuration needed for basic sidecar patterns

### 5.2 Network Mode Options

| Network Mode | EB Support | Use Case |
|-------------|------------|----------|
| **bridge** (default) | Full | Standard container-to-container communication |
| **host** | Limited [^117^][^120^] | Container needs host network stack (rare) |
| **none** | No | Isolated containers |
| **Custom networks** | Via docker-compose | Segmented container groups |

**Note:** There is a feature request on the EB roadmap for explicit `networkMode` configuration in Dockerrun.aws.json [^117^]. For docker-compose.yml, use the standard `networks:` key.

### 5.3 Custom Network Configuration

```yaml
version: '3.8'

services:
  web:
    image: "myapp:latest"
    networks:
      - frontend
      - backend

  redis:
    image: "redis:alpine"
    networks:
      - backend

  nginx-proxy:
    image: "nginx:alpine"
    networks:
      - frontend
    ports:
      - "80:80"

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

### 5.4 Container-to-Container Communication Best Practices

1. **Use service names for inter-service communication** instead of localhost when possible
   ```
   # Good - works across network changes
   REDIS_HOST=redis
   
   # Less flexible
   REDIS_HOST=localhost
   ```

2. **Always define `depends_on`** to ensure startup order

3. **Set explicit memory limits** (`mem_limit`) on every container

4. **Use named volumes** for shared data between containers

---

## 6. Private Subnet Deployment

### 6.1 Architecture Overview

A completely private Elastic Beanstalk environment has the following characteristics [^32^][^152^]:

- **Load balancer visibility:** Private
- **Load balancer subnets:** Both private subnets (in different AZs)
- **Instance public IP:** Disabled
- **Instance subnets:** Both private subnets (in different AZs)
- **No NAT Gateway** (optional - if no internet access needed)
- **All AWS service communication** via VPC endpoints

### 6.2 VPC Requirements

| Requirement | Configuration |
|-------------|--------------|
| **VPC** | Must have at least 2 private subnets in different AZs |
| **DNS hostnames** | Enabled on VPC |
| **DNS resolution** | Enabled on VPC |
| **Route tables** | Local route only; gateway endpoints for S3/DynamoDB |
| **Security groups** | Allow HTTPS (443) from VPC CIDR to endpoints; HTTP (80) from LB to instances |

### 6.3 Launch Configuration / ASG Settings

Configure via `.ebextensions/private-vpc.config`:

```yaml
option_settings:
  # VPC configuration
  aws:ec2:vpc:
    VPCId: vpc-xxxxxxxx
    Subnets: subnet-private1a,subnet-private1b
    ELBSubnets: subnet-private1a,subnet-private1b
    ELBScheme: internal
    AssociatePublicIpAddress: false
  
  # Load balancer (private)
  aws:elasticbeanstalk:environment:
    LoadBalancerType: application
    EnvironmentType: LoadBalanced
  
  # Instance settings - NO public IP
  aws:autoscaling:launchconfiguration:
    SecurityGroups: sg-xxxxxxxx
    IamInstanceProfile: aws-elasticbeanstalk-ec2-role
    DisableIMDSv1: true
```

### 6.4 Critical Configuration Notes

1. **DNS must be enabled** on the VPC - this is required for VPC endpoint private DNS to work [^32^]
2. **Disable public IP assignment** via `AssociatePublicIpAddress: false`
3. **Internal load balancer** via `ELBScheme: internal`
4. **No internet gateway route** in private subnet route tables
5. All required AWS services must have **VPC endpoints** configured

---

## 7. VPC Endpoint Requirements

### 7.1 Required VPC Endpoints (Complete List)

For a completely private EB environment on the **Docker platform (AL2/AL2023)**, the following VPC endpoints are **mandatory** [^32^][^152^]:

#### Standard Endpoints (All EB Environments)

| Service | Endpoint Type | Endpoint Name | Purpose |
|---------|--------------|---------------|---------|
| Elastic Beanstalk | Interface | `com.amazonaws.<region>.elasticbeanstalk` | EB control plane communication |
| EB Health | Interface | `com.amazonaws.<region>.elasticbeanstalk-health` | Health reporting |
| CloudFormation | Interface | `com.amazonaws.<region>.cloudformation` | Stack management |
| CloudWatch Logs | Interface | `com.amazonaws.<region>.logs` | Log streaming |
| SQS | Interface | `com.amazonaws.<region>.sqs` | SQS queue access (worker tier) |
| S3 | Gateway | `com.amazonaws.<region>.s3` | Source bundle storage |

#### Additional Endpoints (Docker Platform Only)

| Service | Endpoint Type | Endpoint Name | Purpose |
|---------|--------------|---------------|---------|
| ECR Docker Registry | Interface | `com.amazonaws.<region>.ecr.dkr` | Docker image pull |
| ECR API | Interface | `com.amazonaws.<region>.ecr.api` | ECR authentication |

#### Additional Endpoints (ECS Platform Only)

| Service | Endpoint Type | Endpoint Name | Purpose |
|---------|--------------|---------------|---------|
| ECS | Interface | `com.amazonaws.<region>.ecs` | Container orchestration |
| ECR API | Interface | `com.amazonaws.<region>.ecr.api` | ECR authentication |
| ECR Docker | Interface | `com.amazonaws.<region>.ecr.dkr` | Docker image pull |

#### Additional Recommended Endpoints

| Service | Endpoint Type | Endpoint Name | Purpose |
|---------|--------------|---------------|---------|
| Systems Manager (SSM) | Interface | `com.amazonaws.<region>.ssm` | Session Manager access |
| EC2 Messages | Interface | `com.amazonaws.<region>.ec2messages` | SSM communication |
| SSM Messages | Interface | `com.amazonaws.<region>.ssmmessages` | Session Manager sessions |
| Secrets Manager | Interface | `com.amazonaws.<region>.secretsmanager` | Secret retrieval |
| CloudWatch | Interface | `com.amazonaws.<region>.monitoring` | CloudWatch metrics |
| SNS | Interface | `com.amazonaws.<region>.sns` | Notifications |

### 7.2 VPC Endpoint Security Configuration

#### Interface Endpoint Security Group

Must allow HTTPS (port 443) inbound from the VPC or instance subnets:

```yaml
# Inbound rule for VPC endpoint security group
Type: HTTPS
Protocol: TCP
Port Range: 443
Source: <VPC CIDR block>  # e.g., 10.0.0.0/16
```

#### Instance Security Group

Must allow HTTP from the load balancer security group:

```yaml
# Inbound rule for instance security group
Type: HTTP
Protocol: TCP
Port Range: 80
Source: <Load balancer security group ID>
```

#### Load Balancer Security Group

Must allow inbound traffic from your application clients:

```yaml
# Inbound rule for load balancer security group
Type: HTTP/HTTPS
Protocol: TCP
Port Range: 80/443
Source: <Your client CIDR>  # Or 0.0.0.0/0 for public-facing
```

### 7.3 S3 Gateway Endpoint Policy

The S3 gateway endpoint requires a policy allowing EB bucket access [^32^]:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EBBucketAccess",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket",
                "s3:PutObject",
                "s3:PutObjectAcl",
                "s3:DeleteObject",
                "s3:PutBucketPolicy",
                "s3:PutObjectVersionAcl"
            ],
            "Resource": [
                "arn:aws:s3:::elasticbeanstalk-*",
                "arn:aws:s3:::elasticbeanstalk-*/*",
                "arn:aws:s3:::cloudformation*/*"
            ]
        }
    ]
}
```

### 7.4 Route Table Configuration

Gateway endpoints (S3, DynamoDB) must be associated with the **private subnet route tables**:

```
Route Table for Private Subnets:
+--------------------------------+------------------+
| Destination                    | Target           |
+--------------------------------+------------------+
| 10.0.0.0/16  (VPC CIDR)      | local            |
| pl-xxxxxxxx  (S3 prefix list) | vpce-xxxxxxxx    |
+--------------------------------+------------------+
```

### 7.5 Private DNS

**Enable private DNS** on all interface VPC endpoints. This adds DNS entries in your VPC that map the public service endpoint to the interface VPC endpoint [^32^][^152^]. Without this, services won't resolve to the VPC endpoint IPs.

---

## 8. IAM Instance Profile Requirements

### 8.1 Default Instance Profile

Elastic Beanstalk uses the **`aws-elasticbeanstalk-ec2-role`** instance profile by default [^164^][^167^]. AWS no longer creates this automatically for new accounts - you must create it manually in IAM [^164^].

### 8.2 Required Managed Policies

Attach the following AWS managed policies to the instance profile role [^164^][^165^]:

| Policy | Purpose | Required |
|--------|---------|----------|
| `AWSElasticBeanstalkWebTier` | Web tier permissions | Yes (web server environments) |
| `AWSElasticBeanstalkWorkerTier` | Worker tier permissions | Yes (worker environments) |
| `AWSElasticBeanstalkMulticontainerDocker` | ECS multi-container permissions | Yes (ECS platform only) |
| `AmazonEC2ContainerRegistryReadOnly` | ECR image pull access | Yes (Docker platform pulling from ECR) |
| `CloudWatchLogsFullAccess` | CloudWatch Logs streaming | Recommended |
| `AmazonSSMManagedInstanceCore` | Session Manager access | Recommended |

### 8.3 Trust Relationship

The instance profile role must trust EC2:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 8.4 ECR-Specific Permissions

For pulling private images from ECR, the instance profile needs [^161^][^167^]:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage"
            ],
            "Resource": "*"
        }
    ]
}
```

The `AmazonEC2ContainerRegistryReadOnly` managed policy includes these permissions.

### 8.5 Creating the Instance Profile (Manual Steps)

```bash
# 1. Create the IAM role
echo '{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}' > trust-policy.json

aws iam create-role \
  --role-name aws-elasticbeanstalk-ec2-role \
  --assume-role-policy-document file://trust-policy.json

# 2. Attach managed policies
aws iam attach-role-policy \
  --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier

aws iam attach-role-policy \
  --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly

aws iam attach-role-policy \
  --role-name aws-elasticbeanstalk-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess

# 3. Create instance profile
aws iam create-instance-profile \
  --instance-profile-name aws-elasticbeanstalk-ec2-role

# 4. Add role to instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name aws-elasticbeanstalk-ec2-role \
  --role-name aws-elasticbeanstalk-ec2-role
```

---

## 9. Limitations and Gotchas

### 9.1 Critical Limitations

| Limitation | Detail | Workaround |
|------------|--------|------------|
| **No `essential` equivalent in docker-compose** | Docker Compose has no `essential` flag like Dockerrun v2 [^170^] | Use `restart: always` or `--abort-on-container-exit` |
| **No native `networkMode: host` support** | Cannot configure Docker host network mode in EB [^117^] | Use bridge network with port mappings |
| **Single-host only** | All containers run on one EC2 instance | Use ECS platform if you need true multi-node orchestration |
| **No service discovery** | No built-in service mesh or advanced discovery | Use Docker Compose DNS or load balancer |
| **Memory limits required** | Must specify `mem_limit` per container [^30^] | Always set memory constraints |
| **Container restart behavior** | EB platform controls container lifecycle [^170^] | Use `restart` policy carefully |

### 9.2 Common Gotchas

1. **Dockerrun.aws.json v3 does NOT exist as a JSON format** - The "v3" EB references is Docker Compose format. If you see the error *"only supports version 1 for non compose app and version 3 for compose app"* [^41^], switch to `docker-compose.yml`.

2. **Public IP disabled without VPC endpoints = failed deployment** - If you disable public IPs without proper VPC endpoints, instances cannot communicate with EB service and deployment fails [^32^][^152^].

3. **ECR VPC endpoints must be in the same VPC** - Interface endpoints for ECR must be deployed in the same VPC as your EB environment [^32^].

4. **DNS must be enabled on VPC** - Without `enableDnsHostnames` and `enableDnsSupport`, VPC endpoint private DNS won't work [^32^].

5. **S3 endpoint type matters** - S3 uses **Gateway** endpoints (not Interface). DynamoDB also uses Gateway. All other services use Interface endpoints [^32^].

6. **Instance profile not auto-created** - AWS no longer auto-creates `aws-elasticbeanstalk-ec2-role` for new accounts [^164^].

7. **Memory values must match instance type** - If your container memory limits exceed the instance capacity, deployment will fail [^115^].

8. **Platform hooks require AL2/AL2023** - The `.platform/` directory for custom nginx configs only works on AL2/AL2023 platforms, not the legacy AL1 [^68^].

9. **No container-level health checks** - EB health check is at the instance level, not per-container. If a non-essential sidecar fails, the instance may still report healthy.

10. **Volume persistence** - Docker volumes are host-local. When an instance is replaced (Auto Scaling), data in named volumes is lost. Use external storage (S3, RDS, EFS) for persistent data [^28^].

---

## 10. Reference Configurations

### 10.1 Complete Private EB Environment with Sidecars

#### docker-compose.yml

```yaml
version: '3.8'

services:
  # Main application
  app:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/myapp:${VERSION:-latest}"
    ports:
      - "8080:8080"
    environment:
      - NODE_ENV=production
      - DB_HOST=${DB_HOST}
      - DB_PORT=5432
      - REDIS_HOST=redis
    depends_on:
      - redis
    mem_limit: 1G
    restart: always
    volumes:
      - app-logs:/var/log/app
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  # Sidecar: Co-located cache
  redis:
    image: "redis:7-alpine"
    mem_limit: 512m
    restart: always
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes

  # Sidecar: Fluent Bit log shipper
  fluent-bit:
    image: "amazon/aws-for-fluent-bit:latest"
    mem_limit: 256m
    restart: always
    volumes:
      - app-logs:/var/log/app:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - AWS_REGION=${AWS_REGION}
      - LOG_GROUP=/aws/elasticbeanstalk/myapp

  # Sidecar: Custom health check / proxy
  health-proxy:
    image: "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/health-proxy:latest"
    ports:
      - "80:80"
    mem_limit: 128m
    restart: always
    depends_on:
      - app
    environment:
      - UPSTREAM=http://localhost:8080

volumes:
  app-logs:
  redis-data:
```

#### .ebextensions/vpc-private.config

```yaml
option_settings:
  aws:ec2:vpc:
    VPCId: vpc-xxxxxxxxxxxxxxxxx
    Subnets: subnet-0aaaaaaaaaaaaaaa,subnet-0bbbbbbbbbbbbbbb
    ELBSubnets: subnet-0aaaaaaaaaaaaaaa,subnet-0bbbbbbbbbbbbbbb
    ELBScheme: internal
    AssociatePublicIpAddress: false
  
  aws:elasticbeanstalk:environment:
    EnvironmentType: LoadBalanced
    LoadBalancerType: application
  
  aws:autoscaling:launchconfiguration:
    InstanceType: t3.medium
    SecurityGroups: sg-xxxxxxxxxxxxxxxxx
    IamInstanceProfile: aws-elasticbeanstalk-ec2-role
  
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 4

Resources:
  # Additional security group rules for inter-container communication
  IngressFromLB:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: {"Fn::GetOptionSetting": {"OptionName": "SecurityGroups"}}
      IpProtocol: tcp
      FromPort: 80
      ToPort: 8080
      SourceSecurityGroupId: {"Fn::GetAtt": ["AWSEBLoadBalancer", "SourceSecurityGroup.GroupId"]}
```

#### .ebextensions/cloudwatch-logs.config

```yaml
files:
  "/etc/awslogs/config/docker.conf":
    mode: "000644"
    owner: root
    group: root
    content: |
      [docker]
      log_group_name=/aws/elasticbeanstalk/myapp/docker
      log_stream_name={instance_id}
      file=/var/log/eb-docker/containers/eb-current-app/*-stdouterr.log

option_settings:
  aws:elasticbeanstalk:cloudwatch:logs:
    StreamLogs: true
    DeleteOnTerminate: false
    RetentionInDays: 30
```

### 10.2 VPC Endpoint Deployment (CloudFormation)

```yaml
# Required VPC Endpoints for private EB Docker environment
AWSTemplateFormatVersion: '2010-09-09'

Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id
  PrivateSubnets:
    Type: List<AWS::EC2::Subnet::Id>
  RouteTableId:
    Type: String

Resources:
  # Interface Endpoints
  ElasticBeanstalkEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.elasticbeanstalk'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  EBHealthEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.elasticbeanstalk-health'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  CloudFormationEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.cloudformation'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  LogsEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.logs'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  SQSEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.sqs'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  ECRApiEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ecr.api'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  ECRDkrEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ecr.dkr'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  SSMEndpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.ssm'
      VpcEndpointType: Interface
      SubnetIds: !Ref PrivateSubnets
      SecurityGroupIds:
        - !Ref EndpointSecurityGroup
      PrivateDnsEnabled: true

  # Gateway Endpoint
  S3Endpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref VpcId
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.s3'
      VpcEndpointType: Gateway
      RouteTableIds:
        - !Ref RouteTableId

  EndpointSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Security group for VPC endpoints
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: {"Fn::GetAtt": [VpcId, CidrBlock]}
```

---

## 11. Source Attribution

| Citation | Source | Topic |
|----------|--------|-------|
| [^28^] | oneuptime.com | Docker Compose multi-container deployment on EB |
| [^30^] | serverfault.com | Migration options: Docker vs ECS platform branch |
| [^32^] | AWS re:Post (Knowledge Center) | VPC endpoint troubleshooting for private EB |
| [^34^] | medium.com/adessoturkey | EB with docker-compose.yml tutorial |
| [^38^] | GitHub aws/elastic-beanstalk-roadmap | Docker Compose support on AL2 |
| [^41^] | Stack Overflow | Dockerrun.aws.json v3 format clarification |
| [^43^] | it20.info | Sidecar pattern with simple-sqsd on ECS |
| [^45^] | GitHub awsdocs/elastic-beanstalk-samples | Multi-container Dockerrun.aws.json v2 |
| [^66^] | medium.com | Full-stack Docker app on EB with docker-compose |
| [^68^] | jackkuo.org | NGINX reverse proxy for WebSocket on EB |
| [^117^] | GitHub aws/elastic-beanstalk-roadmap | NetworkMode:host feature request |
| [^152^] | Stack Overflow | Private VPC EB without NAT |
| [^161^] | blog.eq8.eu | EB Docker with ECR |
| [^164^] | Stack Overflow | Instance profile creation for EB |
| [^170^] | GitHub aws/elastic-beanstalk-roadmap | Essential container behavior on Docker platform |

---

*Report compiled from AWS official documentation, AWS re:Post Knowledge Center, GitHub AWS repositories, and community-verified technical sources.*
