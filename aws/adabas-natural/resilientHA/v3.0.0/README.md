# Adabas & Natural on AWS – Resilient HA

## Overview

The Resilient HA blueprint runs Adabas & Natural on Amazon EC2 spread across three
Availability Zones in one region, in a hub-and-spoke network (hub VPC and workload VPC
connected through AWS Transit Gateway). Every tier survives the loss of an instance or
a whole Availability Zone. It is intended for production workloads. Customers
provision the AWS resources shown in the diagram and install the Adabas (data) and
Natural (application) components on those instances.

## What's New in v3.0.0

- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI. In this blueprint it runs active-active in two Availability Zones behind
  the Application Load Balancer.
- **Natural Subprogram Server** – hosts and runs Natural subprograms on behalf of
  remote callers. It runs on an App instance in each of two zones behind an internal
  Network Load Balancer, so API calls survive the loss of an instance or a zone.

## Reference Architecture

### Web tier (web subnets, zones A and B)

- **Natural OpenAPI Server** (`natural-api`) – one Web EC2 instance per zone,
  active-active.
- **Natural Availability Server (NHA)** (`natural-online`) – one Web EC2 instance per
  zone. The Natural
  Availability Server keeps Natural session affinity in **Amazon ElastiCache**
  (Valkey / Redis OSS, Multi-AZ), so a session keeps working when it lands on the
  other Natural Availability Server instance.
- **Ingress:** an internet-facing Application Load Balancer with AWS WAF (Multi-AZ) in
  the hub VPC is the public HTTPS entry point for browser, mobile, and API clients, in
  front of both services. One HTTPS listener with path-based rules sends `/api/*` to
  the `natural-api` target group and everything else (`/*`, default rule) to the
  `natural-online` target group; each target group has its own health check. API
  callers present OIDC bearer tokens from IAM Identity
  Center or another OIDC provider, which the Natural Subprogram Server validates. Internal and admin traffic from the customer
  network comes in privately over Direct Connect / Site-to-Site VPN.

### App tier (app subnets, zones A and B)

- **Internal Network Load Balancer** (cross-zone) – distributes calls from the web
  tier to healthy App instances in either zone. Optionally, Availability Zone
  affinity keeps these calls in the caller's zone first (see
  [Option – Availability Zone affinity](#option--availability-zone-affinity-on-the-internal-nlb)).
- **App EC2 instances** – each runs Natural, Natural Security, and either the
  **Natural Subprogram Server** (`natural-natsubsrv`, behind the Natural OpenAPI
  Server) or the **Natural Web I/O Server** (`natural-webio`, behind the Natural
  Availability Server).

### Data tier (data subnets, zones A, B and C)

- **Adabas Cluster** – three Data EC2 instances (`adabas-1`, `adabas-2`, `adabas-3`),
  one per zone, each running Adabas for
  Linux (ADA) with Adabas Cluster for Linux (ADC) and Adabas Encryption for Linux
  (AEL), plus the Adabas Rest Server: one **primary** and two **secondaries**. The
  cluster uses a shared-nothing architecture: every node has its own encrypted EBS
  volumes (gp3 / io2), and **SYNC replication** runs between all three nodes, so every
  node holds the current data at all times.
- **Access:** the App instances send all read/write (R/W) calls to the primary over
  **ADATCP/S**; the two secondaries also serve read transactions.
- **Failover:** if the primary fails, a secondary takes over. Natural's Adabas client
  locates the new primary, so Natural reconnects without configuration changes.
- **Natural Batch** – installed on every Data instance but active on one node at a
  time (the primary's instance in the diagram); another node takes over on failover.
  Each Data instance needs a Natural installation and licence for this.

### Management (mgmt subnet, zone C)

- **Adabas Manager** (`adabas-manager`) – a dedicated EC2 instance that monitors and administers all three
  Adabas nodes. It has no public ingress and is not published through the ALB.
- **Admin access:** AWS Systems Manager Session Manager to every EC2 instance – no
  bastion hosts, jump hosts, open SSH ports, or public IPs.
- Adabas Manager is a single instance; it is not on the request path, so a zone C
  outage does not stop the application.

### Zonal variant – zone affinity and independent scaling

The Zonal diagram (`Resilient HA Zonal v3.0.0`) keeps the same data tier,
management, and shared services, but changes the web and app tiers so that a request
stays in one Availability Zone and each component scales on its own. It addresses the
latency concern for the closely coupled pairs Natural OpenAPI Server → Natural
Subprogram Server and Natural Availability Server → Natural Web I/O Server.

- **One stack per AZ:** AZ A and AZ B each have their own web and app tiers. A request
  that reaches a web instance in AZ A is handled by the app tier in AZ A; web-to-app
  calls never cross AZs.
- **Auto Scaling groups per component:** each component is its own Auto Scaling group
  in each AZ – `natural-api`, `natural-online`, `natural-natsubsrv`, and
  `natural-webio` – so the API path and the online path can be scaled out (1–n
  instances) without scaling the others.
- **Internal NLB per AZ:** one internal Network Load Balancer per AZ, with only that
  AZ's app Auto Scaling groups in its target groups and cross-zone load balancing
  turned off, replaces the cross-zone internal NLB.
- **ALB rules:** one HTTPS listener with path-based rules – `/api/*` goes to the
  `natural-api` target group and the default rule (`/*`) to the `natural-online`
  target group. Each target group contains the instances of both AZs and has its own
  health check.
- **AZ failover:** the ALB health checks take unhealthy instances, or all instances of
  a failed AZ, out of the target group; traffic then goes to the other AZ
  automatically. Zone affinity starts at the web tier.
- **Natural session affinity:** Amazon ElastiCache (Multi-AZ) still holds the Natural
  Availability Server sessions, so a session survives a move to the other AZ.

Points to confirm with product development before production use:

- **Deep health endpoint:** the health checks only see the web tier. For a failed app
  tier in one AZ to take that AZ out of the target group, the health endpoint of the
  Natural OpenAPI Server and the Natural Availability Server must also check its
  partner in the same AZ (Natural Subprogram Server or Natural Web I/O Server).
- **`/api` prefix:** the ALB forwards the full path and cannot strip a prefix. The
  Natural OpenAPI Server must serve its endpoints under `/api/`, or a rewrite must
  happen in front of it.

### Option – Availability Zone affinity on the internal NLB

This option applies to the single internal NLB of the reference architecture. It gives
zone-local web-to-app calls without the per-AZ stacks of the Zonal variant, which
keeps its two internal NLBs (one per AZ).

- **Setting:** set the NLB attribute `dns_record.client_routing_policy` (console:
  *Client routing policy (DNS record)*) to `availability_zone_affinity` (100% zonal
  affinity). `partial_availability_zone_affinity` (85%) is a softer alternative; the
  default `any_availability_zone` has no affinity.
- **Behaviour:** a web instance that resolves the NLB DNS name gets the NLB IP address
  in its own zone, so calls go to the App instances of that zone first. If that zone
  has no healthy NLB IP address (no healthy targets), DNS returns the IP addresses of
  the other zone, so cross-zone processing happens only as a fallback.
- **Cross-zone load balancing off:** AWS states that cross-zone load balancing should
  be turned off with affinity; otherwise the NLB can still forward a zone-local call
  to a target in the other zone.
- **DNS-based:** affinity works only for clients that resolve through the Route 53
  Resolver (the VPC default resolver). Fallback follows DNS health and TTL, not a
  per-request retry, so the Natural OpenAPI Server and the Natural Availability Server
  must not cache the NLB IP addresses longer than the DNS TTL (for example, through the
  JVM DNS cache).
- **Capacity per zone:** with affinity, load follows the callers' zones. Size and
  monitor each zone's App instances separately (NLB metrics such as
  `HealthyHostCount` and `ActiveFlowCount` per AZ).

## Key New Products

### Natural OpenAPI Server

The Natural OpenAPI Server turns existing Natural subprograms into REST APIs without
changes to the Natural code.

- **API-first access:** each exposed subprogram becomes a REST endpoint with an
  OpenAPI specification that client teams can use to generate code and test.
- **Active-active instances:** each API call is handled independently, so every
  instance behind the ALB can serve traffic at the same time.
- **Zone resilience:** instances in two Availability Zones keep the API available if a
  zone is lost.
- **Secure by default:** HTTPS for transport. The server does not authenticate
  callers itself: it passes the caller's OIDC bearer token with each call to the
  Natural Subprogram Server.
- **Integration ready:** Amazon API Gateway can optionally be added in front for
  throttling, versioning, and usage plans (not shown in the diagram).

### Natural Subprogram Server

The Natural Subprogram Server is the runtime that runs Natural subprograms requested
by remote callers.

- **Redundant execution:** an instance runs on an App instance in each zone, so the
  API layer always has a healthy target.
- **Isolation from online users:** API-driven calls run in their own server
  processes, separate from interactive Natural sessions.
- **Elastic capacity:** add App instances or server processes to scale API throughput
  without changing the application.
- **Authentication and impersonation:** validates the caller's token passed on by the
  Natural OpenAPI Server and runs each subprogram as the impersonated Natural user.
- **Consistent security:** Natural Security rules apply to subprograms run through the
  server, just as they do for online users.

### Why It Matters

With the Natural OpenAPI Server and the Natural Subprogram Server deployed across
zones, Natural business logic can be offered as highly available APIs alongside the
existing online applications. The same resilient application and data tiers serve
both channels.

## Adabas Products and Features

| Product / feature                 | Where                        | Role in this blueprint                                |
|-----------------------------------|------------------------------|-------------------------------------------------------|
| Adabas for Linux (ADA)            | All three Data instances     | Adabas database on each cluster node                  |
| Adabas Cluster for Linux (ADC)    | All three Data instances     | Primary/secondary cluster with SYNC replication       |
| Adabas Encryption for Linux (AEL) | All three Data instances     | Encrypts Adabas data at rest on every node            |
| Adabas Role-based Security (RBAC) | Adabas cluster               | Grants Adabas administration and access by role       |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas Rest Server
  beside it on each Data instance and Adabas Manager on its own instance.
- **Adabas Cluster for Linux (ADC)** – joins the three Adabas nodes into one
  shared-nothing cluster: one primary for read/write, two secondaries that also serve
  reads, SYNC replication between all three, and automatic failover to a secondary.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files on every
  node, so the data stays protected even if a volume, snapshot, or backup is copied.
  It works on top of KMS-encrypted EBS, which encrypts the volumes underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need.

## Cloud & Security Resources

### Network hub – VPC & regional services

- **Application Load Balancer + AWS WAF (internet-facing, Multi-AZ)** – TLS termination
  and the public HTTPS entry point for the Natural OpenAPI Server and the Natural Availability Server (IP targets
  in the workload VPC across the Transit Gateway).
- **AWS Network Firewall** – inspects and controls traffic between the hub, the
  workload VPC, and the internet.
- **AWS Transit Gateway + Site-to-Site VPN** – connects the customer network (with
  Direct Connect) and the hub and workload VPCs.
- **Amazon Route 53** – public hosted zone for the ALB hostname; private hosted zones
  for internal names such as Adabas Manager and the VPC endpoints.
- **AWS Systems Manager Session Manager** – admin access to every instance.
- **VPC endpoints** – interface endpoints for Secrets Manager, KMS, SSM, and
  CloudWatch, and a gateway endpoint for S3. ElastiCache runs inside the workload VPC,
  so it needs no endpoint.

### Workload VPC

- **Amazon EC2 (multi-AZ)** – Web, App, and Data instances across zones, plus the
  Adabas Manager instance in zone C.
- **Subnets** – private web, app, data, and mgmt subnets in each zone.
- **Internal Network Load Balancer (cross-zone)** – web tier to app tier. The Zonal
  variant uses one internal NLB per AZ, with cross-zone load balancing off, instead.
- **EC2 Auto Scaling (Zonal variant)** – one Auto Scaling group per component per AZ
  for the web and app tiers.
- **Security groups** – one per tier. HTTPS to the web tier only from the ALB, app tier
  only from the web tier, Adabas ports only from the app tier and Adabas Manager,
  Adabas cluster replication ports only between the three Data instances, and no
  inbound SSH (SSM is used instead).

### Shared services

- **AWS Secrets Manager + ACM** – TLS certificates and secrets for the web tier.
- **Amazon S3** – backups and file exchange.
- **Amazon ElastiCache (Valkey / Redis OSS, Multi-AZ)** – Natural session affinity for
  the Natural Availability Server.
- **Amazon CloudWatch & CloudWatch Logs** – metrics, logs, and alarms.
- **AWS Backup** – instance and EBS snapshot backup and restore.
- **Amazon EBS (gp3 / io2)** – per-node storage for Adabas data and Natural files.
- **AWS KMS** – customer-managed keys for EBS, S3, and Secrets Manager encryption.
- **VPC Flow Logs** – network traffic logs.
- **Amazon GuardDuty** – threat detection.

### Tools & identity

- **IaC (Terraform / CloudFormation)** – provisions the resources above.
- **AWS CodePipeline** – build and release pipelines, deploying to the instances
  through SSM.
- **IAM Identity Center (OIDC)** – identity provider for API authentication.
- **AWS Directory Service (LDAP/S)** – directory for OS and Natural Security user
  authentication.
- **IAM roles** – least-privilege access from the instances to AWS services.

## Regional Redundancy (optional)

The diagram covers one region: it protects against the loss of an instance or an
Availability Zone, not a whole region. Customers who need regional-level redundancy
can add **AWS Elastic Disaster Recovery** to replicate the instances to a second
region and fail over the whole stack there, together with cross-region AWS Backup
copies. Plan the recovery region's network, Route 53 records, and load balancer
alongside it, and agree recovery time and recovery point objectives with the business.

## Architecture Diagrams

See the `docs` folder:

- `Adabas and Natural on AWS - Resilient HA v3.0.0.gif` – the reference architecture.
- `Adabas and Natural on AWS - Resilient HA Zonal v3.0.0.gif` – the Zonal variant: one
  web/app stack per AZ, Auto Scaling groups per component, an internal NLB per AZ, and
  path-based ALB rules.

Resource names used in the diagrams: `natural-api` – Natural OpenAPI Server;
`natural-online` – Natural Availability Server; `natural-natsubsrv` – Natural
Subprogram Server; `natural-webio` – Natural Web I/O Server; `adabas-1` to
`adabas-3` – Adabas cluster nodes; `adabas-manager` – Adabas Manager.

Abbreviations: ADA – Adabas for Linux; ADC – Adabas Cluster for Linux; AEL – Adabas
Encryption for Linux (shown as "Adabas + Encryption" in the diagram); NHA – Natural
Availability Server; RBAC – Role-Based Access Control (Adabas Role-based Security).

## Intended Use

Production workloads requiring high availability and highly available API access to
Natural business logic, with optional regional redundancy through AWS Elastic Disaster
Recovery. For development and test stages, or production without HA, use the Basic
blueprint; for scaling on Kubernetes, use the Advanced blueprint.
