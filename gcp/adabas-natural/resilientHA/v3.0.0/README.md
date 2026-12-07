# Adabas & Natural on GCP – Resilient HA

## Overview
The Resilient HA blueprint runs Adabas & Natural on Google Cloud across three zones of
one region for high availability and fault tolerance. It is intended for production
workloads. Customers provision the Google Cloud resources shown in the diagram and
install the Adabas (data) and Natural (application) components on those Compute
Engine VMs.

## What's New in v3.0.0
- **Natural OpenAPI Server** – exposes Natural subprograms as REST endpoints described
  by OpenAPI. In this blueprint it runs as multiple VMs across zones behind an internal
  Application Load Balancer.
- **Natural Subprogram Server** – hosts and runs Natural subprograms on behalf of
  remote callers. It runs on its own VMs in two zones, so API calls survive the loss of
  a single VM or zone.

## Network Layout
- **Customer access:** client traffic arrives from the customer network over Cloud
  Interconnect or HA VPN, terminated on a Cloud Router in the host project. The load
  balancer is internal; no VM has an external IP address.
- **Host project (Shared VPC):** the regional internal Application Load Balancer with
  a Cloud Armor security policy, the proxy-only subnet it requires, Cloud NGFW firewall
  policies, Cloud Router with HA VPN / Interconnect attachments, Cloud DNS private
  zones, Private Service Connect endpoints for Google APIs, and Cloud NAT.
- **Service project:** three tiers of Shared VPC subnets – web, app, and data. Subnets
  are regional in Google Cloud, so one subnet per tier spans all three zones; each tier
  is protected by its own firewall rules (network tags or secure tags).

## Architecture Layers
- **Ingress (host project):** an internal Application Load Balancer with Cloud Armor
  receives client HTTPS traffic and routes it by URL path to two backend services in
  the service project (cross-project service referencing):

  | URL map path rule | Backend service  | Backends                      |
  | ----------------- | ---------------- | ----------------------------- |
  | `/api/*`          | `natural-api`    | Natural OpenAPI Server        |
  | `/*` (default)    | `natural-online` | Natural Availability Server   |

  One HTTPS frontend and TLS certificate (from Certificate Manager) serve both paths.
  Each backend service has its own Cloud Armor policy and health check, so API traffic
  and online user traffic can be secured, scaled, and monitored independently. Each
  backend service uses a regional managed instance group spread across the three
  zones. The Natural OpenAPI Server must serve its endpoints under `/api/`, or a URL
  rewrite on the load balancer removes the prefix.
- **Web tier (web subnet):** **Natural OpenAPI Server** (`natural-api`) and **Natural
  Availability Server** (`natural-online`) VMs in all three zones. The Natural Availability Server VMs keep session
  state in Memorystore, so any VM can serve any user.
- **App tier (app subnet):** an internal passthrough Network Load Balancer distributes
  calls from the web tier (optionally with zonal affinity, see
  [Option – zonal affinity](#option--zonal-affinity-on-the-internal-passthrough-nlb)) to:
  - **Natural Subprogram Server** VMs (`natural-natsubsrv`: Natural Subprogram Server,
    Natural Security, Natural) in zones `europe-west3-a` and `-b`, serving the API calls.
  - **Natural Web/IO** VMs (`natural-webio`: Natural Web/IO, Natural Security, Natural) in zones `-a`
    and `-b`, serving the online applications.
  - an **Adabas Manager** VM (`adabas-manager`) in zone `-c` for database administration, reached by
    administrators through IAP TCP forwarding.
- **Data tier (data subnet):** a 3-node **Adabas cluster** with one VM per zone
  (`adabas-1` primary in `-a`, `adabas-2` and `adabas-3` secondaries in `-b` and `-c`). Each VM runs Adabas for Linux (ADA)
  with Adabas Cluster for Linux (ADC) and Adabas Encryption for Linux (AEL), plus the
  Adabas REST Server, on its own Hyperdisk Balanced volumes (CMEK) for ASSO/DATA/WORK.
  The primary handles reads and writes over **ADATCP/S** and synchronizes to the
  secondaries, which serve reads.
- **Natural Batch:** runs on each Adabas VM. The VM in zone `-a` is the **primary** and
  runs batch jobs against the Adabas primary; the VMs in zones `-b` and `-c` are
  **failover** instances that take over if the primary or its zone is lost.

### Zonal variant – zone affinity and independent scaling
The Zonal diagram (`Resilient HA Zonal v3.0.0`) keeps the same data tier, Adabas
Manager, host project, and shared services, but changes the web and app tiers so that
a request stays in one zone and each component scales on its own. It addresses the
latency concern for the closely coupled pairs Natural OpenAPI Server → Natural
Subprogram Server and Natural Availability Server → Natural Web/IO.

- **One stack per zone:** zones `europe-west3-a` and `-b` each have their own web and
  app tiers. A request that reaches a web VM in zone `-a` is handled by the app tier
  in zone `-a`; web-to-app calls never cross zones. Zone `-c` keeps Adabas Manager
  and the third Adabas node only.
- **Zonal managed instance groups per component:** each component is its own zonal
  MIG in each zone – `natural-api`, `natural-online`, `natural-natsubsrv`, and
  `natural-webio` – so the API path and the online path can be scaled out (1–n
  instances, autoscaling) without scaling the others.
- **Internal passthrough Network Load Balancer per zone:** one internal passthrough
  NLB per zone, with only that zone's app MIGs as backends, replaces the shared
  internal passthrough NLB.
- **URL map with path rules:** the internal Application Load Balancer uses one HTTPS
  listener and a URL map – `/api/*` goes to the `natural-api` backend service and
  `/*` (default) to the `natural-online` backend service. Each backend service has
  the MIGs of both zones as backends and its own health check.
- **Zone failover:** the health checks take unhealthy instances, or all instances of
  a failed zone, out of the backend service; traffic then goes to the other zone
  automatically. The load balancer has no zone preference – it balances across all
  healthy backends, and zone affinity starts at the web tier.
- **Natural session affinity:** Memorystore still holds the Natural Availability
  Server sessions, so a session survives a move to the other zone.

Points to confirm with product development before production use:
- **Deep health endpoint:** the health checks only see the web tier. For a failed app
  tier in one zone to take that zone out of the backend service, the health endpoint
  of the Natural OpenAPI Server and the Natural Availability Server must also check
  its partner in the same zone (Natural Subprogram Server or Natural Web/IO).
- **`/api` prefix:** the load balancer forwards the full path. Either the Natural
  OpenAPI Server serves its endpoints under `/api/`, or a URL rewrite in the URL map
  removes the prefix.

### Option – zonal affinity on the internal passthrough NLB
This option applies to the single internal passthrough Network Load Balancer of the
reference architecture. It gives zone-local web-to-app calls without the per-zone
stacks of the Zonal variant, which keeps its one internal passthrough NLB per zone.

- **Setting:** zonal affinity is set on the load balancer's backend service
  (`networkPassThroughLbTrafficPolicy.zonalAffinity`) with spillover
  `ZONAL_AFFINITY_SPILL_CROSS_ZONE` and a spillover ratio between 0 and 1.
  `ZONAL_AFFINITY_STAY_WITHIN_ZONE` never leaves the client's zone and is not used
  here; the default `ZONAL_AFFINITY_DISABLED` has no affinity.
- **Behaviour:** new connections from a web VM go to healthy app VMs in the web VM's
  own zone. If that zone does not have enough healthy backends (set by the spillover
  ratio; with 0.0, when it has none), new connections spill over to the other zone,
  so cross-zone processing happens only as a fallback.
- **New connections only:** affinity is applied when a connection is set up;
  established connections stay on their backend. Long-lived connections from the
  Natural OpenAPI Server or the Natural Availability Server move zone only after they
  are re-established.
- **Not compatible with:** backend subsetting and Packet Mirroring collector
  destinations on the same load balancer.
- **Capacity per zone:** with affinity, load follows the callers' zones. Size and
  monitor each zone's app VMs separately.

## Key New Products

### Natural OpenAPI Server
The Natural OpenAPI Server turns existing Natural subprograms into REST APIs without
changes to the Natural code.

- **API-first access:** each exposed subprogram becomes a REST endpoint with an
  OpenAPI specification that client teams can use to generate code and test.
- **Active-active instances:** each API call is handled independently, so every VM
  in the backend service can serve traffic at the same time.
- **Zone resilience:** VMs in three zones keep the API available if a zone is lost.
- **Secure by default:** HTTPS for transport. The server does not authenticate
  callers itself: it passes the caller's OIDC bearer token (from Cloud Identity,
  Workforce Identity Federation, or another OIDC provider) with each call to the
  Natural Subprogram Server.
- **Integration ready:** can sit behind an API management gateway of the customer's
  choice for rate limiting, versioning, and a developer portal.

### Natural Subprogram Server
The Natural Subprogram Server is the runtime that runs Natural subprograms requested
by remote callers.

- **Redundant execution:** VMs in two zones behind the internal passthrough Network
  Load Balancer, so the API layer always has a healthy target in another zone.
- **Isolation from online users:** API-driven calls run in their own server
  processes, separate from interactive Natural sessions.
- **Elastic capacity:** add VMs or server processes to scale API throughput without
  changing the application.
- **Authentication and impersonation:** validates the caller's token passed on by the
  Natural OpenAPI Server and runs each subprogram as the impersonated Natural user.
- **Consistent security:** Natural Security rules apply to subprograms run through the
  server, just as they do for online users.

### Why It Matters
With the Natural OpenAPI Server and the Natural Subprogram Server deployed across
zones, Natural business logic can be offered as highly available APIs alongside the
existing online applications. The same resilient application and data layers serve
both channels.

## Adabas Products and Features

| Product / feature                 | Where                        | Role in this blueprint                                |
|-----------------------------------|------------------------------|-------------------------------------------------------|
| Adabas for Linux (ADA)            | All three Adabas VMs         | Adabas database on each cluster node                  |
| Adabas Cluster for Linux (ADC)    | All three Adabas VMs         | Primary/secondary cluster with SYNC replication       |
| Adabas Encryption for Linux (AEL) | All three Adabas VMs         | Encrypts Adabas data at rest on every node            |
| Adabas Role-based Security (RBAC) | Adabas cluster               | Grants Adabas administration and access by role       |

- **Adabas for Linux (ADA)** – the Adabas database server, with the Adabas REST Server
  beside it on each Adabas VM and Adabas Manager on its own VM.
- **Adabas Cluster for Linux (ADC)** – joins the three Adabas nodes into one
  shared-nothing cluster: one primary for read/write, two secondaries that also serve
  reads, SYNC replication between all three, and automatic failover to a secondary.
- **Adabas Encryption for Linux (AEL)** – encrypts the Adabas database files on every
  node, so the data stays protected even if a disk, snapshot, or backup is copied. It
  works on top of CMEK disk encryption, which encrypts the volumes underneath.
- **Adabas Role-based Security (RBAC)** – restricts access by the roles assigned to a
  user and the permissions assigned to each role, at a broad or granular level, so
  each user gets only the privileges their tasks need.

## Cloud & Security Resources
- **Compute Engine (multi-zone)** – web, application, and data VMs across three zones,
  web and app tiers in regional managed instance groups.
- **Internal Application Load Balancer + Cloud Armor** – HTTPS entry point in the host
  project; TLS termination and a regional security policy in front of the Natural
  OpenAPI Server and Natural Availability Server VMs. Requires a proxy-only subnet in
  the region.
- **Internal passthrough Network Load Balancer** – distributes calls from the web tier
  to healthy Natural Subprogram Server and Natural Web/IO VMs. The Zonal variant uses
  one internal passthrough NLB per zone instead.
- **Cloud Interconnect / HA VPN + Cloud Router** – connects the customer network to
  the Shared VPC.
- **Cloud NGFW & Firewall Rules** – tier-scoped rules; HTTPS to the web tier only from
  the proxy-only subnet and health-check ranges, Natural ports only from the web tier,
  Adabas ports only from the Natural VMs.
- **Identity-Aware Proxy (IAP) TCP forwarding** – administrative access to Adabas
  Manager and the workload VMs without bastion hosts or external IPs.
- **Memorystore (Redis / Valkey)** – shared session state for the Natural Availability
  Server VMs.
- **Hyperdisk Balanced / Persistent Disk** – encrypted persistent storage for each VM.
- **Cloud DNS private zones, Private Service Connect & Cloud NAT** – private name
  resolution, private access to Google APIs, and outbound updates without external IPs.
- **Cloud Identity (OIDC)** – identity provider for API authentication.
- **Secret Manager & Certificate Manager** – TLS certificates and secrets for the API
  layer.
- **Service Accounts (IAM)** – least-privilege access to Google Cloud services
  (backups, monitoring, secrets).
- **Cloud KMS** – customer-managed keys for disks, Cloud Storage, and secrets.
- **Backup and DR, Cloud Storage** – disk snapshots and backup storage.
- **Cloud Logging, Cloud Monitoring, VPC Flow Logs, Security Command Center** –
  metrics, logs, alerts, network logging, and threat detection.
- **Encryption** – encryption in transit and at rest across the API, application,
  and data layers.

## Architecture Diagrams
See the `docs` folder:
- `Adabas and Natural on GCP - Resilient HA-v3.0.0.gif` – the reference architecture.
- `Adabas and Natural on GCP - Resilient HA Zonal v3.0.0.gif` – the Zonal variant: one
  web/app stack per zone, zonal MIGs per component, an internal passthrough NLB per
  zone, and path-based URL map rules.

Resource names used in the diagrams: `natural-api` – Natural OpenAPI Server;
`natural-online` – Natural Availability Server; `natural-natsubsrv` – Natural
Subprogram Server; `natural-webio` – Natural Web/IO; `adabas-1` to `adabas-3` –
Adabas cluster nodes; `adabas-manager` – Adabas Manager.

Abbreviations: ADA – Adabas for Linux; ADC – Adabas Cluster for Linux; AEL – Adabas
Encryption for Linux (shown as "Adabas + Encryption" in the diagram); RBAC – Role-Based Access Control (Adabas Role-based Security).

## Intended Use
Production workloads requiring high availability, business continuity, disaster
recovery, and highly available API access to Natural business logic. For simpler
development setups use the Basic blueprint; for scaling on Kubernetes use the
Advanced blueprint.
