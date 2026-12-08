# Adabas & Natural on GCP – Basic

## Overview
The Basic blueprint runs Adabas & Natural on Google Compute Engine virtual machines. It
is intended for development, prototyping, and lift-and-shift workloads. Customers
provision the Google Cloud resources shown in the diagrams and install the Adabas
(data) and Natural (application) components on those virtual machines.

## What's New in v3.0.0
- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI, so modern applications, portals, and integration platforms can call
  Natural business logic over HTTPS.
- **Natural Subprogram Server** – hosts and runs Natural subprograms on behalf of
  remote callers such as the Natural OpenAPI Server, separating API traffic from
  interactive Natural sessions.
- **No load balancer** – the Development and Distributed shapes no longer have an
  internal Application Load Balancer with Cloud Armor. Clients reach the Natural
  OpenAPI Server (and, in the Distributed shape, the Natural Availability Server)
  directly over HTTPS through Cloud Interconnect / HA VPN; the servers terminate TLS
  themselves, and a Cloud DNS private zone with an inbound server policy provides the
  names. A load balancer is added only when the servers must be reachable from the
  internet.

## Network Layout
- **Customer access:** all client traffic (HTTPS, and SSH / SSL/TLS for developers in
  the Development shape) arrives from the customer network over Cloud Interconnect or
  HA VPN, terminated on a Cloud Router in the host project. Nothing is exposed to the
  internet, the VMs have no external IP addresses, and there is no load balancer:
  clients connect directly to the servers on the VM's internal IP.
- **Host project (Shared VPC):** Cloud NGFW firewall policies, Cloud Router with HA VPN
  / Interconnect attachments, Cloud DNS private zones (with a DNS server policy for
  inbound forwarding, so the customer network resolves the internal names), Private
  Service Connect endpoints for Google APIs, and Cloud NAT for outbound OS and package
  updates.
- **Service project:** the Compute Engine VMs, placed in Shared VPC subnets – one
  subnet for the Development VM, or separate app and data subnets in the Distributed
  shape – with layer-scoped firewall rules (network tags or secure tags).
- **TLS on the servers:** the Natural OpenAPI Server (and, in the Distributed shape,
  the Natural Availability Server) terminates HTTPS itself on its own port above 1024
  (for example 9443 and 8443), with a certificate from the enterprise CA kept in Secret
  Manager and installed on the VM; renew it through the customer's certificate
  process.
- **If internet access is needed:** publish the servers through a load balancer with
  Cloud Armor (often a shared one), with a path-based rule `/api/*` → Natural OpenAPI
  Server and `/*` → Natural Availability Server.

## Architecture Layers
- **API layer (Natural OpenAPI Server):** publishes selected Natural subprograms as
  OpenAPI-described REST services over **HTTPS**. Callers present OIDC bearer tokens,
  which the Natural Subprogram Server validates. Clients reach
  it directly on the VM over private connectivity.
- **Application layer (Natural):** the Natural runtime and applications, plus the
  **Natural Subprogram Server** that runs the subprograms behind each API call.
  Reachable by end users on the Natural/application ports.
- **Data layer (Adabas):** Adabas for Linux (ADA) with Adabas Encryption for Linux
  (AEL), the Adabas Rest Server, and Adabas Manager. The database files sit on
  dedicated Hyperdisk Balanced (or Persistent Disk SSD) volumes encrypted with Cloud
  KMS keys.

The Basic blueprint supports three shapes:
- **Development – Single Instance:** all layers, including the Natural OpenAPI Server
  and the Natural Subprogram Server, co-located on one VM (`adabas-natural-dev`) for
  simplicity.
- **Distributed:** the Adabas and Natural layers run on separate VMs (`natural` and
  `adabas`), each in its own
  Shared VPC subnet, so each layer can be sized, secured, and maintained
  independently. The Natural OpenAPI Server and the Natural Subprogram Server run
  alongside Natural on the application VM, next to the Natural Availability Server
  (NHA) with the Natural Web I/O Server behind it. Natural Batch runs on the data VM.
  Users and API clients call the Natural OpenAPI Server and the Natural Availability
  Server over HTTPS on the application VM's static internal IP; a Cloud DNS private
  zone maps the host names (for example `api.<domain>` and `nha.<domain>`) to it, and
  one certificate carries both names as SANs.
- **Production – Single Instance:** a single hardened VM for small production
  footprints, with the API endpoint published only over HTTPS.

## Key New Products

### Natural OpenAPI Server
The Natural OpenAPI Server turns existing Natural subprograms into REST APIs without
changes to the Natural code.

- **API-first access:** each exposed subprogram becomes a REST endpoint with an
  OpenAPI specification that client teams can use to generate code and test.
- **No code changes:** existing business logic stays in Natural. The server maps the
  subprogram parameters to JSON request and response bodies.
- **Secure by default:** HTTPS for transport. The server does not authenticate
  callers itself: it passes the caller's OIDC bearer token (from Cloud Identity,
  Workforce Identity Federation, or another OIDC provider) with each call to the
  Natural Subprogram Server.
- **Integration ready:** can sit behind an API management gateway of the customer's
  choice for rate limiting, versioning, and a developer portal.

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
Every shape runs a single Adabas database, so Adabas Cluster for Linux (ADC) is not
needed. For high availability with ADC, use the Resilient HA or Advanced blueprint.

| Product / feature                 | Basic shapes | Role in this blueprint                              |
|-----------------------------------|--------------|-----------------------------------------------------|
| Adabas for Linux (ADA)            | Yes          | Adabas database on the Development or Data VM       |
| Adabas Encryption for Linux (AEL) | Yes          | Encrypts Adabas data at rest                        |
| Adabas Cluster for Linux (ADC)    | No           | Not used – single instance                          |
| Adabas Role-based Security (RBAC) | Yes          | Grants Adabas administration and access by role     |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas Rest Server
  and Adabas Manager beside it.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files, so the
  data stays protected even if a disk, snapshot, or backup is copied. It works on top
  of CMEK disk encryption, which encrypts the volumes underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need.

## Cloud & Security Resources
- **Compute Engine** – VMs hosting the API, application, and data layers.
- **Hyperdisk Balanced / Persistent Disk** – persistent storage for Adabas data and
  Natural files; encrypted at rest with **Cloud KMS** customer-managed keys (CMEK).
- **Shared VPC** – private network boundary; the host project owns the network and
  shares its subnets with the service project that runs the workload.
- **Cloud NGFW & Firewall Rules** – layer-scoped firewalls. Allow the HTTPS ports of
  the Natural OpenAPI Server and the Natural Availability Server only from approved
  customer network ranges, and the Adabas ports only from the Natural layer. SSH and NDV (SSL/TLS)
  ports are opened only to developer ranges in the customer network, and only in the
  Development shape; administrators use IAP instead of direct SSH.
- **Identity-Aware Proxy (IAP) TCP forwarding** – administrative SSH access to the VMs
  without bastion hosts, open SSH ports to the network, or external IPs (allow the
  IAP range `35.235.240.0/20` on port 22).
- **Cloud NAT & Private Service Connect** – outbound updates without external IPs;
  private access to Google APIs (Cloud Storage, Secret Manager, Cloud KMS).
- **Cloud Identity (OIDC)** – identity provider for API authentication; **Managed
  Service for Microsoft Active Directory** for LDAP/S where Natural Security uses it.
- **Secret Manager & Certificate Manager** – TLS certificates and secrets used by the
  Natural OpenAPI Server and the Natural Availability Server.
- **Service Accounts (IAM)** – least-privilege access from VMs to Google Cloud
  services (e.g. Cloud Storage for backups, Secret Manager for certificates).
- **Cloud Interconnect / HA VPN + Cloud Router** – private connectivity from the
  customer network into the Shared VPC.
- **Cloud Logging, Cloud Monitoring, Backup and DR, Security Command Center, VPC Flow
  Logs** – logging, monitoring, backup, threat detection, and network logging.

## Architecture Diagrams
See the `docs` folder:
- `Adabas and Natural on GCP - Basic Development v3.0.0.gif`
- `Adabas and Natural on GCP - Basic Distributed v3.0.0.gif`

Abbreviations: ADA – Adabas for Linux; AEL – Adabas Encryption for Linux (shown as
"Adabas + Encryption" in the diagrams); NDV – Natural Development Server; RBAC – Role-Based Access Control (Adabas Role-based Security).

## Intended Use
Development, prototyping, API enablement pilots, and small production workloads. For
high availability and fault tolerance, use the Resilient HA blueprint; for
scaling on Kubernetes, use the Advanced blueprint.
