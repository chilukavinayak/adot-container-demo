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
