# Adabas & Natural on Azure – Basic

## Overview

The Basic blueprint runs Adabas & Natural on Azure Virtual Machines in a hub-and-spoke
network. It covers development, prototyping, test stages (INT, UAT, QA), and
lift-and-shift workloads that do not need high availability. Customers provision the
Azure resources shown in the diagrams and install the Adabas (data) and Natural
(application) components on those virtual machines.

## What's New in v3.0.0

- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI, so modern applications, portals, and integration platforms can call
  Natural business logic over HTTPS.
- **Natural Subprogram Server** – hosts and runs Natural subprograms on behalf of
  remote callers such as the Natural OpenAPI Server, separating API traffic from
  interactive Natural sessions.
- **Private access only in both variants** – the Distributed variant no longer has an
  Application Gateway (WAF_v2). Like the Development variant, clients reach the
  Natural OpenAPI Server and the Natural Availability Server directly over HTTPS
  through ExpressRoute / VPN; the servers terminate TLS themselves (certificate from
  Key Vault via the Key Vault VM extension), and an Azure Private DNS zone with a DNS
  Private Resolver inbound endpoint provides the names. An Application Gateway is
  added only when the servers must be reachable from the internet.

## Reference Architectures

The Basic blueprint has two variants. Both use the same hub-and-spoke network and the
same shared services, and neither has public ingress: users reach them privately
through ExpressRoute / VPN. They differ in how many VMs run the workload.

### Development – Single VM

A workspace for developers and internal teams. Every layer runs on one VM.

- **Development VM (`adabas-natural-dev`):** Natural OpenAPI Server, Natural Subprogram Server, Natural, and
  the Natural Development Server (NDV) alongside Adabas for Linux (ADA) with Adabas
  Encryption for Linux (AEL), the Adabas Rest Server, and Adabas Manager. Adabas data sits on Standard SSD managed disks, which
  are enough for development I/O at lower cost.
- **No public ingress:** there is no Application Gateway. Internal users and testers
  call the Natural OpenAPI Server over HTTPS, developers use terminal emulation over
  SSH and NaturalONE (NJX, VS Code) over SSL/TLS to NDV – all privately through
  ExpressRoute / VPN.
- **No OIDC:** API access is limited by the private network and NSG rules.
- **Admin access:** Azure Bastion to the VM.
- Not for production.

### Distributed – Application VM and Data VM

The Adabas and Natural layers run on separate VMs, so each can be sized, secured, and
maintained on its own. Suited to INT, UAT, and QA, or to production where HA is not
required.

- **Application VM (`natural`):** Natural OpenAPI Server with the Natural Subprogram Server behind
  it; Natural Availability Server (NHA) with the Natural Web I/O Server behind it;
  Natural Security and the Natural runtime underneath both.
- **Data VM (`adabas`):** Adabas for Linux (ADA) with Adabas Encryption for Linux (AEL), Adabas
  Rest Server, Adabas Manager, and Natural Batch.
  Adabas data sits on Premium SSD managed disks. Natural Batch needs its own Natural
  installation and licence on this VM.
- **No public ingress:** there is no Application Gateway. Users and API clients on the
  customer network call the Natural OpenAPI Server and the Natural Availability Server
  over HTTPS on the Application VM's private IP, through ExpressRoute / VPN and the hub
  (and Azure Firewall, where policy requires).
- **TLS on the servers:** the Natural OpenAPI Server and the Natural Availability
  Server terminate HTTPS themselves, on separate ports above 1024 (for example 9443
  and 8443). One certificate from the enterprise CA, with both host names as SANs, is
  kept in Key Vault; the Key Vault VM extension installs it on the VM and picks up
  renewals automatically.
- **Private DNS:** an Azure Private DNS zone maps the host names (for example
  `api.<domain>` and `nha.<domain>`) to the Application VM's static private IP. An
  Azure DNS Private Resolver inbound endpoint in the hub lets the on-premises DNS
  servers forward that zone, so clients on the customer network resolve the names.
- **Authentication:** API callers present OIDC bearer tokens from Microsoft Entra ID,
  which the Natural Subprogram Server validates.
- **Inside the Application VM:** the Natural OpenAPI Server calls the Natural
  Subprogram Server, and the Natural Availability Server calls the Natural Web I/O
  Server (Natural internal calls).
- **Application to data:** the Application VM reads and writes Adabas over
  **ADATCP/S**.
- **Admin access:** Azure Bastion to both VMs – the Application VM for patching,
  Natural deployment, and Natural Availability Server / Web I/O configuration; the
  Data VM for Adabas Manager.
- **Single instance:** every layer runs once. The Natural Availability Server keeps
  session state in memory, so no
  external session store is needed. Each VM sits in its own subnet with a layer-scoped
  NSG.
- **If internet access is needed:** publish the two servers through Azure Application
  Gateway (WAF_v2) in the hub VNet (often a shared one), with a path-based rule
  `/api/*` → Natural OpenAPI Server and `/*` → Natural Availability Server.

## Key New Products

### Natural OpenAPI Server

The Natural OpenAPI Server turns existing Natural subprograms into REST APIs without
changes to the Natural code.

- **API-first access:** each exposed subprogram becomes a REST endpoint with an
  OpenAPI specification that client teams can use to generate code and test.
- **No code changes:** existing business logic stays in Natural. The server maps the
  subprogram parameters to JSON request and response bodies.
- **Secure transport and identity:** HTTPS for transport. The server does not
  authenticate callers itself: it passes the caller's OIDC bearer token (from
  Microsoft Entra ID or another OIDC provider) with each call to the Natural
  Subprogram Server (used in the Distributed variant).
- **Integration ready:** can sit behind Azure API Management or another gateway for
  rate limiting, versioning, and a developer portal.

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
| Adabas for Linux (ADA)            | Yes         | Yes         | Adabas database on the Development VM or Data VM    |
| Adabas Encryption for Linux (AEL) | Yes         | Yes         | Encrypts Adabas data at rest                        |
| Adabas Cluster for Linux (ADC)    | No          | No          | Not used – single instance                          |
| Adabas Role-based Security (RBAC) | Yes         | Yes         | Grants Adabas administration and access by role     |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas Rest Server
  and Adabas Manager beside it.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files, so the
  data stays protected even if a disk, snapshot, or backup is copied. It works on top
  of Disk Encryption Sets, which encrypt the managed disks underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need.

## Cloud & Security Resources

### Hub VNet – connectivity & security

- **Azure Firewall** – controls and logs traffic between the hub, the spoke, and the
  internet.
- **Virtual Network Gateway** – terminates ExpressRoute / VPN from the customer
  network.
- **Azure Bastion** – administrative access without public IPs on the VMs. Bastion sits
  in the hub and reaches the spoke over peering, so use the Basic SKU or higher; the
  Developer SKU does not support peered VNets.
- **Private DNS zones + DNS Private Resolver** – `privatelink.*` private DNS zones,
  linked to both VNets, for the private endpoints; the Distributed variant adds a
  private zone for the Natural host names. The resolver's inbound endpoint lets the
  customer network resolve these zones.
- **Private Endpoints** – private access to Storage and Key Vault from the VNets.
- **VNet peering with gateway transit** – traffic from ExpressRoute / VPN reaches the
  spoke through the hub's Virtual Network Gateway.

### Spoke VNet – workload

- **Azure Virtual Machines** – one VM (Development) or an Application VM and a Data VM
  (Distributed), in one availability zone.
- **Network Security Groups (NSG)** – layer-scoped firewalls. Restrict SSH/RDP to
  trusted ranges, allow the HTTPS ports of the Natural OpenAPI Server and the Natural
  Availability Server only from approved customer network ranges, and allow the Adabas
  ports only from the Natural layer.

### Shared services

- **Azure Key Vault** – TLS certificates and secrets for the Natural OpenAPI Server and
  the Natural Availability Server.
- **Storage Accounts** – backups and file exchange, reached through private endpoints.
- **Log Analytics & Azure Monitor** – logs, metrics, and alerts for the VMs and
  network services.
- **Recovery Services Vault** – VM backup and restore.
- **Managed Disks** – persistent storage for Adabas data and Natural files: Standard
  SSD in the Development variant, Premium SSD in the Distributed variant.
- **Disk Encryption Sets** – encryption at rest with customer-managed keys.
- **Network Watcher** – Distributed only; network diagnostics and flow logs.
- **Microsoft Defender for Cloud** – security posture and threat protection.

### Tools & identity

- **IaC (Terraform / Bicep)** – provisions the resources above.
- **Azure DevOps** – Distributed only; build and release pipelines. With no public
  ingress to the VMs, use a self-hosted agent in the spoke.
- **Microsoft Entra ID (OIDC)** – Distributed only; identity provider for API
  authentication.
- **Entra Domain Services (LDAP/S)** – directory for OS and Natural Security user
  authentication.
- **Managed Identity** – least-privilege access from VMs to Azure services (e.g. Blob
  Storage for backups, Key Vault for certificates).

## Architecture Diagrams

See the `docs` folder:

- `Adabas and Natural on Azure - Basic Development v3.0.0.gif` – single VM, private
  access only.
- `Adabas and Natural on Azure - Basic Distributed v3.0.0.gif` – Application VM and
  Data VM, private access only.

Abbreviations: ADA – Adabas for Linux; AEL – Adabas Encryption for Linux (shown as
"Adabas + Encryption" in the diagrams); NDV – Natural Development Server; NHA – Natural
Availability Server; RBAC – Role-Based Access Control (Adabas Role-based Security).

## Intended Use

| Variant      | Typical use                                        | Public ingress | HA |
|--------------|----------------------------------------------------|----------------|----|
| Development  | Developer workspaces, prototyping, API pilots      | No             | No |
| Distributed  | INT, UAT, QA; production where HA is not required  | No             | No |

For high availability and fault tolerance, use the Resilient HA blueprint; for
scaling on Kubernetes, use the Advanced blueprint.
