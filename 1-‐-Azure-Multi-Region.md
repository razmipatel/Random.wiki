https://learn.microsoft.com/en-us/azure/reliability/regions-list
https://learn.microsoft.com/en-us/azure/reliability/regions-paired
https://azure.microsoft.com/explore/global-infrastructure/products-by-region/table

https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/failover-group-configure-sql-mi
https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/failover-group-configure-sql-mi?view=azuresql
https://learn.microsoft.com/en-us/azure/aks/reliability-multi-region-deployment-models
https://learn.microsoft.com/en-us/azure/reliability/reliability-key-vault


## The big decisions to lock down (so the workshop stays focused)

1. **What “multi-region” means for you:** active/active, active/passive (warm standby), or “pilot light/cold DR”.
2. **Target RTO/RPO per workload tier:** what *must* be back in minutes vs hours, and how much data loss is acceptable.
3. **Why Sweden specifically (vs Azure paired-region guidance):** some Azure geo-redundancy features rely on **paired regions**. North Europe’s paired region is **not Sweden**, so you may need more application-managed replication.
4. **Zone-first vs region-first:** which workloads can meet requirements with **Availability Zones** in North Europe, and which truly need **regional** failover.
5. **Traffic routing & failover approach:** Front Door / Traffic Manager / custom DNS + how you’ll do health probes and failback.

* * *

## Pre-work tasks for you (do these before the Microsoft session)

- **Create a 1-page “Workload Tiering” sheet**  
For each system: Tier (0–3), RTO, RPO, dependencies (SQL MI, Storage, AKS, Key Vault, private endpoints, on-prem), and current AZ usage.
- **Decide your failure scenarios to design for**

    - AZ outage (within North Europe)
    - Regional outage (North Europe down)
    - Partial impairment (control plane issues, networking break, identity/provider dependencies)
- **Run a service availability check for Sweden** (SKUs + features you use: SQL MI options, AKS features, VM sizes, zones, etc.) using Microsoft’s “products by region” table.
- **Quota & capacity readiness**

    - vCPU quotas (AKS node pools), SQL MI vCores, Public IPs, Load Balancers, etc. in **Sweden** (separate from North Europe).

* * *

## Questions to drive the workshop (high value, decision-forcing)

### 1) Region strategy & platform constraints

- If we choose **Sweden as secondary**, what Azure resiliency features will **still replicate to the paired region** (not Sweden) and therefore *won’t* help our Sweden DR design?
- Should we consider **West Europe** (paired) for certain platform-level protections, while still using Sweden for specific workloads/users/compliance (or accept the added complexity)?

### 2) Networking & connectivity (usually the hidden critical path)

- What’s our **inter-region network model**?

    - Separate regional hubs? Global VNet peering vs Virtual WAN?
- How will **private endpoints** and **private DNS** behave during failover?

    - What’s our plan for **regional private endpoint duplication** and **DNS switching**?
- How do we keep **on-prem connectivity** resilient?

    - If ExpressRoute exists/arrives later: dual circuits + dual peering locations + routing failover plan.
- How will we validate **east-west** latency and throughput requirements between Ireland ↔ Sweden for any cross-region calls?

### 3) AKS multi-region

- Are we running:

    - **Two independent AKS clusters** (recommended), with traffic routed at the edge; or
    - A design that tries to “stretch” state across regions (usually painful)?
- What is the preferred **routing pattern** for your scenario (Front Door priorities/weights, active/active vs active/passive)?
- How will we handle **container images and dependencies** in region-fail?

    - ACR geo-replication vs separate registries; how do nodes pull images if a region is down?
- Operational question: do we need a **single “platform team” runbook** that works identically in both regions (same add-ons, policies, ingress, secrets, monitoring)?

### 4) SQL (including Managed Instance)

- Which databases need **true cross-region failover** vs restore-from-backup?
- For **SQL Managed Instance failover groups**, confirm prerequisites and constraints:

    - **DNS zone requirement** (this catches teams out) and the network/security rules needed for replication.
- Failover behaviour:

    - What’s the expected **failover time**, what breaks (connections, DNS, app config), and what must the app do to reconnect?
- Data consistency:

    - Which workloads require **near-zero RPO** (usually implies architecture changes rather than “turnkey DR”)?

### 5) Storage & data platform

- For each storage use case (blobs, files, queues, disks):

    - What redundancy is in use today (LRS/ZRS/GRS/GZRS)?
    - If you’re relying on **GRS/GZRS**, note that geo-replication is to the *secondary region* and isn’t app-accessible unless a failover occurs (and it’s based on Azure’s geo strategy).
- If Sweden is the DR target, ask:  
**“What’s our explicit replication method to Sweden?”** (separate accounts + app replication, data pipelines, backups, etc.)

### 6) Security, keys, and “global services” reality check

You’re right that Entra ID is a highly resilient global service, but confirm dependencies you still must design:

- Where do you store **secrets/keys/certs**, and how do apps run if a region is down?
- Key Vault is zone-resilient in AZ-supported regions; but if you need **regional failover**, you still need an explicit strategy (duplicate vaults/secret sync/runbooks).
- What security controls must be **identical** in both regions (policy, RBAC, network security, logging)?

### 7) Observability, operations, and DR validation

- Monitoring architecture:

    - Central Log Analytics/Sentinel vs per-region workspaces; how you keep visibility during a regional incident.
- Runbooks:

    - Who declares failover, who executes, who communicates, and how do we avoid “split brain”?
- Testing:

    - What’s the cadence for **failover drills**, and what is considered “passing” (RTO/RPO met + business sign-off)?

### 8) Cost & service management

- What is the acceptable “standby cost” (warm/hot standby can be expensive)?
- Do we have budgets for duplicated:

    - AKS clusters, node pools, SQL MI secondary, gateways/firewalls, monitoring, egress.

* * *

## Two “gotcha” prompts to ask Microsoft directly (they surface real complexity)

1. **“Given North Europe isn’t paired with Sweden, list the Azure resiliency features in our stack that assume paired regions—and what we must redesign if Sweden is the failover target.”**
2. **“For SQL MI + AKS + Private Endpoints, walk us through the *exact* failover sequence and what must change in DNS/app config for clients to reconnect cleanly.”**



**Paired regions** are a *Microsoft-defined* relationship between two Azure regions (usually in the same geography). Some Azure services use these **region pairs** for built-in geo-replication/geo-redundancy and for platform behaviours like **staggered (sequential) planned updates** across the pair. 

**Unpaired (nonpaired) regions** are regions that **don’t have a designated Microsoft “pair.”** In those cases, Azure expects **Availability Zones** and/or **service-specific geo options** (where supported) to be the primary resilience mechanisms, and you often end up doing more of the cross-region design yourself (app replication, data movement, failover orchestration). 

### Why this matters in practice

- If you use a **paired region as your DR region**, some services can “just work” more naturally with Azure’s built-in geo patterns (depending on the service).
- If you pick a **non-paired combination** (e.g., “primary region A, secondary region B” where B isn’t A’s pair), you can absolutely still do multi-region — but you should assume **less automatic platform help** and more **explicit replication/failover design**.

(Concrete example from your context: **North Europe is paired with West Europe**, not Sweden. )


## Workshop outcomes to drive (so you leave with decisions, not just discussion)

- **Target multi-region pattern** per workload tier (AZ-only vs multi-region; active/active vs active/passive).
- **Regional landing zone blueprint** for Sweden (what gets duplicated, what stays global).
- **Failover approach**: traffic, DNS/private endpoints, data replication, runbooks, testing cadence.
- **Action list + owners** (Microsoft asks, internal asks, gaps/risks).

* * *

## Proposed workshop agenda (mapped to your ALZ Hub & Spoke HLD)

### 0) Opening & scope boundaries (10 mins)

**Purpose:** confirm what “multi-region” means in your context (Ireland → Sweden).  
**Decision points**

- Are we designing for **AZ outage**, **regional outage**, or both?
- Confirm **RTO/RPO tiers** (even rough) for: AKS apps, SQL MI, Storage.
- Confirm target posture: **active/passive** (most common) vs **active/active** (higher complexity).

* * *

### 1) Current-state walkthrough of the HLD (15 mins)

**Purpose:** align everyone on the baseline ALZ components you already have:

- Management subscription (monitoring/automation)
- Identity subscription (DNS/private link, identity services)
- Connectivity subscription (hub VNet, firewall, gateways, DNS private resolver)
- Landing zone subscriptions (dev/test/pre/prod spokes, private endpoints)
- ARC subscription
- DevOps tooling (repo/pipelines/policy deployment)

**Decision points**

- Which components are **global** vs **regional** vs **per-subscription** by design?

* * *

### 2) Regional blueprint: what must be duplicated in Sweden (25 mins)

**Purpose:** define the “Sweden landing zone pattern” aligned to your HLD.

**Decision points / key questions**

- **Hubs:** Do we deploy a **second regional hub** in Sweden (recommended for clean regional failover), or try to centralise connectivity in one region?
- **Shared services:** Do we need Sweden instances of:

    - Azure Firewall / NAT / egress controls
    - VPN/ER gateways (or at least VPN as DR)
    - DNS Private Resolver
    - Shared PaaS (Key Vault pattern, private endpoints)
- **Management plane:** Do we keep **one** Log Analytics/Sentinel workspace centrally, or **per-region workspaces** with cross-workspace queries?
- **Policy & RBAC:** Do we enforce identical Azure Policy/initiatives in Sweden from day 1 (usually yes)?

**Output**

- A simple table: **Component → Primary region → Secondary region → Notes/constraints**

* * *

### 3) Networking, routing, and private access (the critical path) (35 mins)

**Purpose:** ensure region failover doesn’t break private connectivity.

**Decision points / key questions**

- **Addressing:** Do we have a clean **IP plan** for Sweden (hub + spokes) that avoids overlap?
- **Inter-region connectivity:** What links hubs/spokes across regions (VNet peering / vWAN / NVA transit)?
- **Ingress:** Which pattern?

    - **Azure Front Door** (global entry) → region backends
    - App Gateway per region behind Front Door (common)
- **Egress:** Are egress controls duplicated per region (firewall policies, forced tunnelling, UDRs)?
- **Private Endpoints:** How will we duplicate and fail over:

    - Private endpoints per region
    - Private DNS zones + records
    - Resolver forwarding rules
- **On-prem connectivity:** What happens if North Europe is down?

    - Do we have an on-prem route to Sweden (ER / VPN DR)?
    - What’s the failover routing mechanism (BGP, SD-WAN, manual change)?

**Output**

- “Failover packet path” diagram (one slide): **Client → Front Door → Region hub → Spoke → PaaS via private endpoint**

* * *

### 4) Data layer: SQL (incl. Managed Instance) and Storage (35 mins)

**Purpose:** decide replication methods that actually meet RPO/RTO.

**Decision points / key questions**

- **SQL MI:** What is the target pattern per database/app?

    - Auto-failover group vs other approaches (where constraints exist)
    - Required network/DNS prerequisites and expected failover time
- **Backups & restore:** Is restore-from-backup acceptable for any tiers (cheapest DR)?
- **Storage:** For each storage type, decide:

    - Geo-redundancy settings vs explicit replication to Sweden
    - How apps will switch endpoints during failover
- **Key Vault / secrets:** Do we run **vaults per region** with sync + runbook, or rely on one region?

**Output**

- A “Data decision sheet” per workload tier: **replication method, RPO/RTO, cutover steps, owner**

* * *

### 5) AKS multi-region approach (25 mins)

**Purpose:** agree the operational model for two regions.

**Decision points / key questions**

- **Clusters:** One AKS cluster per region (almost always) vs any shared control-plane assumptions.
- **Traffic steering:** Active/active vs active/passive; health probes; failback rules.
- **Dependencies:** How do AKS workloads behave if these are regional:

    - ACR / image pulls
    - ingress controllers
    - external-dns and DNS ownership
    - secrets (Key Vault CSI) and identity (managed identity)
- **Stateful workloads:** What runs in AKS vs stays in managed PaaS (SQL/Storage)?

**Output**

- “AKS failover runbook skeleton”: detect → drain/scale → route flip → validate → failback

* * *

### 6) Operations, testing, and governance (20 mins)

**Purpose:** turn the design into something you can operate and evidence.

**Decision points / key questions**

- **DR testing cadence:** quarterly? twice a year? Who signs off?
- **Runbooks:** who declares an incident, who executes regional failover, who communicates?
- **Monitoring during incidents:** if one region is impaired, do you still have logs/alerts?
- **Change management:** how do you keep both regions in lockstep (pipelines, IaC, policy-as-code)?

**Output**

- RACI for failover + a DR test plan outline

* * *

### 7) Close: decision log + next steps (10 mins)

- Confirm decisions made (and explicitly list “open decisions”)
- Assign owners + dates for:

    - SKU/feature parity checks for Sweden
    - quota requests
    - PoC items (private endpoint/DNS failover, SQL MI failover, AKS traffic routing)

* * *

## Prep checklist to send Microsoft (so they come ready)

- Your HLD diagram + a short service inventory (AKS/SQL MI/Storage types, key dependencies)
- Your assumed **RTO/RPO tiers**
- Current **hub/spoke network details** (address spaces, private DNS zones, resolver design)
- Any constraints: regulatory, data residency, latency, on-prem connectivity