# Adabas & Natural on AWS – Basic

## Overview

The Basic blueprint runs Adabas & Natural on Amazon EC2 in a hub-and-spoke network:
a hub VPC for shared connectivity and security services, connected through AWS
Transit Gateway to a workload VPC. It covers development, prototyping, test stages
(INT, UAT, QA), and lift-and-shift workloads that do not need high availability.
Customers provision the AWS resources shown in the diagrams and install the Adabas
(data) and Natural (application) components on those instances.

## What's New in v3.0.0

- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI, so modern applications, portals, and integration platforms can call
  Natural business logic over HTTPS.
- **Natural Subprogram Server** – hosts and runs Natural subprograms on behalf of
  remote callers such as the Natural OpenAPI Server, separating API traffic from
  interactive Natural sessions.
- **Private access only in both variants** – the Distributed variant no longer has an
  internet-facing ALB + AWS WAF. Like the Development variant, clients reach the
  Natural OpenAPI Server and the Natural Availability Server directly over HTTPS
  through Direct Connect / Site-to-Site VPN; the servers terminate TLS themselves, and
  a Route 53 private hosted zone with a Resolver inbound endpoint provides the names.
  A load balancer is added only when the servers must be reachable from the internet.

## Reference Architectures

The Basic blueprint has two variants. Both use the same hub-and-spoke network and the
same shared services, and neither has public ingress: users reach them privately
through AWS Direct Connect / Site-to-Site VPN. They differ in how many instances run
the workload.

### Development – Single EC2 Instance

A workspace for developers and internal teams. Every layer runs on one EC2 instance.

- **Development EC2 instance (`adabas-natural-dev`):** Natural OpenAPI Server, Natural Subprogram Server,
  Natural, and the Natural Development Server (NDV) alongside Adabas for Linux (ADA)
  with Adabas Encryption for Linux (AEL), the Adabas Rest Server, and Adabas Manager. Adabas data sits on encrypted EBS gp3
  volumes, which are enough for development I/O at lower cost.
- **No public ingress:** there is no load balancer. Internal users and testers call
  the Natural OpenAPI Server over HTTPS, developers use terminal emulation over SSH
  and NaturalONE (NJX, VS Code) over SSL/TLS to NDV – all privately through AWS Direct
  Connect / Site-to-Site VPN.
- **No OIDC:** API access is limited by the private network and security groups.
- **Admin access:** AWS Systems Manager Session Manager – no bastion host, open SSH
  port from the internet, or public IP.
- Not for production.

### Distributed – App EC2 Instance and Data EC2 Instance

The Adabas and Natural layers run on separate instances, so each can be sized,
secured, and maintained on its own. Suited to INT, UAT, and QA, or to production where
HA is not required.

- **App EC2 instance (`natural`):** Natural OpenAPI Server with the Natural Subprogram Server
  behind it; Natural Availability Server (NHA) with the Natural Web I/O Server behind
  it; Natural Security and the Natural runtime underneath both.
- **Data EC2 instance (`adabas`):** Adabas for Linux (ADA) with Adabas Encryption for Linux
  (AEL), Adabas Rest Server, Adabas Manager, and Natural Batch. Adabas data sits on encrypted EBS volumes (gp3, or io2 for heavy
  I/O). Natural Batch needs its own Natural installation and licence on this instance.
- **No public ingress:** there is no load balancer. Users and API clients on the
  customer network call the Natural OpenAPI Server and the Natural Availability Server
  over HTTPS on the App instance's private IP, through Direct Connect / Site-to-Site
  VPN and the Transit Gateway (and AWS Network Firewall, where policy requires).
- **TLS on the servers:** the Natural OpenAPI Server and the Natural Availability
  Server terminate HTTPS themselves, on separate ports above 1024 (for example 9443
  and 8443). One certificate from the enterprise CA, with both host names as SANs, is
  kept in Secrets Manager and installed on the instance; renew it through the
  customer's certificate process (for example an SSM document).
- **Private DNS:** a Route 53 private hosted zone maps the host names (for example
  `api.<domain>` and `nha.<domain>`) to the App instance's fixed private IP. A Route 53
  Resolver inbound endpoint lets the on-premises DNS servers forward that zone, so
  clients on the customer network resolve the names.
- **Authentication:** API callers present OIDC bearer tokens from IAM Identity Center
  or another OIDC provider, which the Natural Subprogram Server validates.
- **Inside the App EC2 instance:** the Natural OpenAPI Server calls the Natural
  Subprogram Server, and the Natural Availability Server calls the Natural Web I/O
  Server (Natural internal calls).
- **App to data:** the App EC2 instance reads and writes Adabas over **ADATCP/S**.
- **Admin access:** SSM Session Manager to both instances – the App instance for
  patching, Natural deployment, and Natural Availability Server / Web I/O
  configuration; the Data instance for Adabas Manager.
- **Single instance:** every layer runs once. The Natural Availability Server keeps
  session state in memory, so no
  external session store is needed. Each instance sits in its own private subnet with
  a layer-scoped security group.
- **If internet access is needed:** publish the two servers through an internet-facing
  Application Load Balancer with AWS WAF in the hub VPC (often a shared one), with a
  path-based rule `/api/*` → Natural OpenAPI Server and `/*` → Natural Availability
  Server. As an internal-only alternative, an internal ALB with ACM certificates gives
  one HTTPS endpoint on port 443 and removes certificate renewal on the instance.

## Key New Products

### Natural OpenAPI Server

The Natural OpenAPI Server turns existing Natural subprograms into REST APIs without
changes to the Natural code.

- **API-first access:** each exposed subprogram becomes a REST endpoint with an
  OpenAPI specification that client teams can use to generate code and test.
- **No code changes:** existing business logic stays in Natural. The server maps the
  subprogram parameters to JSON request and response bodies.
- **Secure transport and identity:** HTTPS for transport. The server does not
  authenticate callers itself: it passes the caller's OIDC bearer token (from IAM
  Identity Center or another OIDC provider) with each call to the Natural Subprogram
  Server (used in the Distributed variant).
- **Integration ready:** can sit behind Amazon API Gateway for throttling, versioning,
  and usage plans.

### Natural Subprogram Server

The Natural Subprogram Server is the runtime that runs Natural subprograms requested
by remote callers.

- **Dedicated execution:** runs API-driven subprogram calls in their own server
  processes, separate from interactive Natural sessions.
- **Direct data access:** runs on the Natural application layer and reaches Adabas
  over **ADATCP/S**, like any other Natural workload.
- **Independent sizing:** the number of server processes can be tuned to API demand
  without affecting online users.
- **Authentication and impersonation:** validates the caller's token passed on by the
  Natural OpenAPI Server and runs each subprogram as the impersonated Natural user,
  with Natural Security applied.

## Adabas Products and Features

Both variants run a single Adabas database, so Adabas Cluster for Linux (ADC) is not
needed. For high availability with ADC, use the Resilient HA or Advanced blueprint.

| Product / feature                 | Development | Distributed | Role in this blueprint                              |
|-----------------------------------|-------------|-------------|-----------------------------------------------------|
| Adabas for Linux (ADA)            | Yes         | Yes         | Adabas database on the Development or Data instance |
| Adabas Encryption for Linux (AEL) | Yes         | Yes         | Encrypts Adabas data at rest                        |
| Adabas Cluster for Linux (ADC)    | No          | No          | Not used – single instance                          |
| Adabas Role-based Security (RBAC) | Yes         | Yes         | Grants Adabas administration and access by role     |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas Rest Server
  and Adabas Manager beside it.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files, so the
  data stays protected even if a volume, snapshot, or backup is copied. It works on
  top of KMS-encrypted EBS, which encrypts the volumes underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need.

## Cloud & Security Resources

### Network hub – VPC & regional services

- **AWS Network Firewall** – inspects and controls traffic between the hub, the
  workload VPC, and the internet.
- **AWS Transit Gateway + Site-to-Site VPN** – connects the customer network (with
  Direct Connect) and the hub and workload VPCs.
- **AWS Systems Manager Session Manager** – administrative access to the instances
  without bastion hosts or public IPs.
- **Amazon Route 53** – private hosted zones for internal names and VPC endpoints, and
  a Resolver inbound endpoint so the customer network can resolve them.
- **VPC endpoints** – interface endpoints for Secrets Manager, KMS, SSM, and CloudWatch,
  and a gateway endpoint for S3, so traffic to AWS services stays private.

### Workload VPC

- **Amazon EC2** – one instance (Development) or an App and a Data instance
  (Distributed), in one Availability Zone, in private subnets.
- **Security groups** – layer-scoped firewalls. Allow the HTTPS ports of the Natural
  OpenAPI Server and the Natural Availability Server only from approved customer
  network ranges, the Adabas ports only from the Natural layer, and no inbound SSH
  (SSM is used instead).

### Shared services

- **AWS Secrets Manager + ACM** – TLS certificates and secrets for the Natural OpenAPI
  Server and the Natural Availability Server.
- **Amazon S3** – backups and file exchange, reached through the S3 gateway endpoint.
- **Amazon CloudWatch & CloudWatch Logs** – metrics, logs, and alarms.
- **AWS Backup** – instance and EBS snapshot backup and restore.
- **Amazon EBS** – persistent storage for Adabas data and Natural files: gp3 in the
  Development variant, gp3 or io2 in the Distributed variant.
- **AWS KMS** – customer-managed keys for EBS, S3, and Secrets Manager encryption.
- **VPC Flow Logs** – Distributed only; network traffic logs.
- **Amazon GuardDuty** – threat detection.

### Tools & identity

- **IaC (Terraform / CloudFormation)** – provisions the resources above.
- **AWS CodePipeline** – Distributed only; build and release pipelines, deploying to
  the instances through SSM.
- **IAM Identity Center (OIDC)** – Distributed only; identity provider for API
  authentication.
- **AWS Directory Service (LDAP/S)** – directory for OS and Natural Security user
  authentication.
- **IAM roles** – least-privilege access from the instances to AWS services (e.g. S3
  for backups, Secrets Manager for certificates).

## Architecture Diagrams

See the `docs` folder:

- `Adabas and Natural on AWS - Basic Development v3.0.0.gif` – single EC2 instance,
  private access only.
- `Adabas and Natural on AWS - Basic Distributed v3.0.0.gif` – App and Data EC2
  instances, private access only.

Abbreviations: ADA – Adabas for Linux; AEL – Adabas Encryption for Linux (shown as
"Adabas + Encryption" in the diagrams); NDV – Natural Development Server; NHA – Natural
Availability Server; RBAC – Role-Based Access Control (Adabas Role-based Security).

## Intended Use

| Variant      | Typical use                                        | Public ingress   | HA |
|--------------|----------------------------------------------------|------------------|----|
| Development  | Developer workspaces, prototyping, API pilots      | No               | No |
| Distributed  | INT, UAT, QA; production where HA is not required  | No               | No |

For high availability and fault tolerance, use the Resilient HA blueprint; for
scaling on Kubernetes, use the Advanced blueprint.
