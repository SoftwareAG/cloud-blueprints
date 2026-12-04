# Adabas & Natural on Azure – Advanced (AKS)

## Overview

The Advanced blueprint runs Adabas & Natural as containers on Azure Kubernetes
Service (AKS) across three Availability Zones in one region, in a hub-and-spoke
network. It is intended for scalable, resilient production workloads on Kubernetes.
It is based on the v3.0.0 Resilient HA reference architecture, with the virtual machines
replaced by Kubernetes workloads, the web and app tiers running in all three zones
instead of two, and Natural Batch running as a Deployment that Kubernetes reschedules. Customers provision the AKS cluster and supporting
resources shown in the diagram and deploy the official Software AG Adabas and Natural
container images.

## What's New in v3.0.0

- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI, deployed as replicas in all three zones.
- **Natural Subprogram Server** – runs Natural subprograms on behalf of the Natural
  OpenAPI Server, deployed as its own Deployment behind its own Service.

## Reference Architecture

### Ingress (hub VNet)

Azure Application Gateway + WAF (v2, zone-redundant) receives public HTTPS traffic
from browser, mobile, and API clients; internal and admin traffic comes in privately
over ExpressRoute / VPN. Through AGIC the gateway publishes one HTTPS endpoint with a
path-based rule that routes to two Kubernetes Services:

| Path rule      | Kubernetes Service | Backend pods                |
| -------------- | ------------------ | --------------------------- |
| `/api/*`       | `natural-api`      | Natural OpenAPI Server      |
| `/*` (default) | `natural-online`   | Natural Availability Server |

One listener and TLS certificate (from Key Vault) serve both paths; each Service has
its own backend pool, WAF policy, and health probe, so API traffic and online user
traffic can be secured, scaled, and monitored independently. The ingress can strip the
`/api` prefix (AGIC backend-path-prefix annotation) if the Natural OpenAPI Server does
not serve under `/api/`. If the API needs its own domain or certificate (for example for partners), host-based
routing (`api.…` and `nha.…`) works the same way.

AGIC sends traffic straight to pod IPs, so the cluster must use **Azure CNI**
networking for the gateway in the hub to reach the pods across the peering.
**Application Gateway for Containers** is Microsoft's newer ingress option for AKS
and can replace AGIC in new deployments.

### Web tier (`adanat-web` namespace, zones 1–3)

- **Natural OpenAPI Server** (`natural-api`) and **Natural Availability Server (NHA)**
  (`natural-online`) Deployments, one replica per zone, each behind its own Service.
- The Natural Availability Server keeps Natural session affinity in Azure Cache for
  Redis (zone-redundant), so a user's session survives the loss of a Natural
  Availability Server pod or zone.

### App tier (`adanat` namespace, zones 1–3)

Two internal Services (ClusterIP) connect the web tier to the app tier:

- **`natural-natsubsrv`** → **Natural Subprogram Server** pods (Natural Subprogram
  Server, Natural Security, Natural), serving calls from the Natural OpenAPI Server.
- **`natural-webio`** → **Natural Web I/O Server** pods (Natural Web I/O Server,
  Natural Security, Natural), serving the online applications behind the
  Natural Availability Server.

Both run one replica per zone, so every tier keeps a healthy target if a zone is lost.

### Data tier (`adanat` namespace, zones 1–3)

- **Adabas Cluster** – a 3-replica **StatefulSet** (`adabas-0`, `adabas-1`,
  `adabas-2`), one pod per zone. Each pod runs Adabas for Linux (ADA) with Adabas
  Cluster for Linux (ADC) and Adabas Encryption for Linux (AEL), plus the Adabas Rest
  Server, and has its own zonal Premium SSD persistent volume (shared-nothing).
- **Primary and secondaries:** one pod is the primary and takes all read/write (R/W)
  calls over **ADATCP/S**; the other two are secondaries that also serve reads.
  **SYNC replication** runs between all three pods. The diagram shows `adabas-0` as
  the current primary, but the role moves on failover; Natural's Adabas client
  locates the primary, so Natural reconnects without configuration changes.
- **Natural Batch** – a single-replica Deployment (or a CronJob for scheduled jobs)
  that connects to the primary through the Adabas client. It is not pinned to a zone;
  if its pod, node, or zone fails, Kubernetes reschedules it elsewhere.
- **Adabas Manager** – a pod that monitors and administers all three Adabas pods. It
  is not published through the Application Gateway.

### Administration

- **Private AKS API server** – the cluster is a private cluster. Administrators and
  the CI/CD agent reach the API server over the private network (ExpressRoute / VPN
  or a self-hosted agent in the spoke).
- **Azure Bastion (Standard SKU)** – in the hub for secure admin access without
  public IPs to any admin VM the customer runs alongside the cluster. Bastion
  connects to VMs, not to pods.
- **Adabas Manager access** – via `kubectl port-forward`, or through an internal load
  balancer reachable only over ExpressRoute / VPN.

### Namespaces and placement

- **`adanat-web`** – the web-facing tier; the only namespace exposed through the
  Application Gateway.
- **`adanat`** – the Natural and Adabas core: Natural Subprogram Server, Natural Web
  I/O Server, Natural Batch, Adabas Manager, and the Adabas cluster StatefulSet. It
  is reachable only from `adanat-web` and from administrators.
- Pods are spread across zones with topology spread constraints and anti-affinity, so
  the loss of a zone leaves the API, online, and database services running.
- Network policies allow only `adanat-web` pods to reach the Natural Services in
  `adanat`, and only Natural pods and Adabas Manager to reach the Adabas pods.

## Key Components on AKS

### Natural OpenAPI Server

- Turns existing Natural subprograms into OpenAPI-described REST endpoints without
  code changes.
- Exposed through its own Service (`natural-api`) and gateway endpoint.
- Runs active-active: each API call is handled independently, so every replica can
  serve traffic. Scale with replicas or a Horizontal Pod Autoscaler.
- HTTPS at the Application Gateway. The server does not authenticate callers itself:
  it passes the caller's OIDC bearer token (from Microsoft Entra ID or another OIDC
  provider) with each call to the Natural Subprogram Server.

### Natural Subprogram Server

- Runs the Natural subprograms requested through the Natural OpenAPI Server, in its
  own Deployment, separate from interactive Natural workloads.
- One replica per zone behind the `natural-natsubsrv` Service.
- Authenticates each API call: validates the caller's token passed on by the Natural
  OpenAPI Server and runs the subprogram as the impersonated Natural user, with
  Natural Security rules applied.

### Natural Availability Server

- Web front end for Natural online applications, running as replicas behind its own
  Service (`natural-online`) and gateway endpoint.
- Natural session affinity kept in Azure Cache for Redis, so a lost pod or zone does
  not interrupt users.
- Pods can be drained and updated one by one for maintenance without an outage.

### Adabas Cluster (StatefulSet)

- Three pods, one per zone, each with its own persistent volume and independent copy
  of the data – no shared disk.
- SYNC replication between all three pods; automatic failover to a secondary if the
  primary pod, node, or zone is lost.
- Rolling maintenance one pod at a time, and read scale-out on the secondaries.
- Data encrypted at rest by Adabas Encryption for Linux (AEL) and Disk Encryption
  Sets.

### Adabas Products and Features

| Product / feature                 | Where                        | Role in this blueprint                                |
|-----------------------------------|------------------------------|-------------------------------------------------------|
| Adabas for Linux (ADA)            | All three Adabas pods        | Adabas database in each StatefulSet pod               |
| Adabas Cluster for Linux (ADC)    | All three Adabas pods        | Primary/secondary cluster with SYNC replication       |
| Adabas Encryption for Linux (AEL) | All three Adabas pods        | Encrypts Adabas data at rest on every pod's volume    |
| Adabas Role-based Security (RBAC) | Adabas cluster               | Grants Adabas administration and access by role       |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas Rest Server
  in the same pod and Adabas Manager in its own pod.
- **Adabas Cluster for Linux (ADC)** – joins the three Adabas pods into one
  shared-nothing cluster: one primary for read/write, two secondaries that also serve
  reads, SYNC replication between all three, and automatic failover to a secondary.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files on every
  pod's persistent volume, so the data stays protected even if a volume, snapshot, or
  backup is copied. It works on top of Disk Encryption Sets, which encrypt the managed
  disks underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need. Adabas RBAC is separate from Kubernetes RBAC, which controls who can
  manage the cluster resources.

## Cloud & Security Resources

### Hub VNet – connectivity & security

- **Azure Application Gateway + WAF (v2, zone-redundant, AGIC)** – ingress, TLS
  termination, and web application firewall, with separate listeners for the Natural
  OpenAPI Server and Natural Availability Server endpoints.
- **Azure Firewall** – AKS outbound traffic is forced through it with a route table
  (UDR); also controls traffic between hub, spoke, and internet.
- **Virtual Network Gateway** – terminates ExpressRoute / VPN from the customer
  network.
- **DNS zones** – public zone for the gateway host name; private zones for the
  private AKS API server and `privatelink.*` endpoints, linked to both VNets.
- **API Management (optional)** – throttling, versioning, and a developer portal in
  front of the Natural OpenAPI Server.
- **Private Endpoints** – Key Vault, Storage, Container Registry, and Azure Cache for
  Redis.
- **Azure Bastion (Standard SKU)** – secure admin access to VMs without public IPs.
- **VNet peering with gateway transit** – traffic from ExpressRoute / VPN reaches the
  spoke through the hub's Virtual Network Gateway.

### Spoke VNet – AKS

- **Azure Kubernetes Service (AKS)** – private cluster with Azure CNI; system and user
  node pools across three Availability Zones.
- **Kubernetes Services & network policies** – ClusterIP Services between tiers;
  policies as described above.
- **Network Security Groups (NSG)** – on the AKS subnets.

### Shared services

- **Azure Key Vault (CSI Secrets Store)** – TLS certificates, credentials, and licence
  files mounted into pods.
- **Storage Accounts** – Adabas-level backups and file exchange.
- **Azure Cache for Redis (zone-redundant)** – Natural session affinity for the
  Natural Availability Server.
- **Azure Container Registry** – Software AG container images, pulled through a
  private endpoint.
- **Log Analytics (Container Insights) & Azure Monitor** – metrics, logs, and alerts.
- **Backup Vault (AKS Backup)** – backup of cluster resources and persistent volumes.
  Volume snapshots of a running database are only crash-consistent, so also take
  Adabas-level backups to Storage.
- **Disk Encryption Sets** – customer-managed keys for disk encryption.
- **Managed Disks (Premium SSD, zonal)** – persistent volumes for the Adabas pods.
- **Microsoft Defender for Containers** – runtime and image threat protection.

### Tools & identity

- **IaC (Terraform / Bicep)** – provisions the Azure resources.
- **Azure DevOps (GitOps / Helm)** – deploys the Kubernetes workloads; use a
  self-hosted agent in the spoke, as the API server is private.
- **Microsoft Entra ID (OIDC)** – identity provider for users and API callers.
- **Workload Identity** – least-privilege pod access to Azure services.

## Regional Redundancy (optional)

The diagram covers one region: it protects against the loss of a pod, a node, or an
Availability Zone, not a whole region. Azure Site Recovery does not protect AKS
workloads. Customers who need regional-level redundancy can deploy a second AKS
cluster in a paired region from the same IaC and GitOps definitions, and restore it
from AKS Backup and Adabas backups kept in geo-redundant storage. Agree recovery time
and recovery point objectives with the business.

## Architecture Diagrams

See the `docs` folder:

- `Adabas and Natural on Azure - Advanced AKS v3.0.0.gif` – the reference architecture.

Abbreviations: ADA – Adabas for Linux; ADC – Adabas Cluster for Linux; AEL – Adabas
Encryption for Linux (shown as "Adabas + Encryption" in the diagram); NHA – Natural
Availability Server; RBAC – Role-Based Access Control (Adabas Role-based Security); AGIC – Application Gateway
Ingress Controller.

## Intended Use

Production, QA, and advanced development environments needing scalability,
zone-level resilience, API access to Natural business logic, and Kubernetes-based
operations. For non-containerized deployments use the Basic or Resilient HA
blueprints.
