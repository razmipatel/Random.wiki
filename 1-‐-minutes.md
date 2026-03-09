**Summary of the Multi-Region Azure Call**

**Key Takeaways**

- AIB is expanding its Azure footprint from **North Europe (Ireland)** to a **secondary region: Sweden Central**.
- The objective is **Disaster Recovery (DR)** for the **Mobile 4 platform**, not high availability.
- The **target RTO is 4 hours**, with a **DR exercise scheduled for 13 June (Week 15)**.
- The work will progress through **Design → Build → Deployment → Testing → DR Exercise → Hypercare**.
- Initial work focuses on **landing zone capabilities, networking, and connectivity**, followed by workload enablement (primarily **AKS**).
- Several services and workloads (e.g., **Databricks, Teradata, some databases**) remain **out of scope**.

* * *

# Multi-Region Azure Call – Summary

## 1. Objective of the Initiative

The program aims to **extend AIB’s Azure environment from a single-region deployment (North Europe) to a secondary region (Sweden Central)** to support **Disaster Recovery for Mobile 4 services**.

Key objectives:

- Implement **DR capability for critical Mobile 4 workloads**
- Establish a **secondary landing zone in Sweden Central**
- Enable **failover capability within a 4-hour RTO**
- Prepare for a **DR test scheduled for 13 June**

This initiative focuses specifically on **resilience**, not active-active architecture.

* * *

# 2. Scope of the Work

## In Scope

The following elements will be implemented in the secondary region:

### Core Platform

- Landing zone foundation
- Logging and monitoring
- Security controls
- Base networking

### Connectivity

- Hub networking
- ExpressRoute connectivity
- Gateways
- Firewalls
- Traffic routing changes

### Application Layer

- **AKS clusters supporting Mobile 4 services**
- Deployment pipelines enabling applications to deploy into Sweden Central

### Environments in the Secondary Region

Three environments will exist:

| Environment | Purpose |
| --- | --- |
| **Lab** | Infrastructure testing and validation |
| **Pre-Production** | Application validation |
| **Production** | DR failover target |

The **lab environment** will primarily validate infrastructure components such as networking, connectivity, and failover mechanics.

* * *

# 3. Out of Scope

Several workloads are excluded from the current DR scope:

- Databricks
- Teradata
- Some database workloads
- Meniga application
- Certain value stream databases (decision pending)

Reason for exclusions:

- **Application complexity**
- **Difficulty synchronising data across regions**

For example:

- The **Meniga application** was excluded due to **data synchronisation complexity across regions**.

* * *

# 4. DR Architecture Approach

### Strategy

This design implements **Disaster Recovery, not High Availability**.

Implications:

- No **active-active architecture**
- No **blue-green deployments**
- Services remain **primary in Ireland**
- Sweden Central acts as a **standby DR region**

### Example Database Model

If databases are included later:

| Region | Role |
| --- | --- |
| Ireland | Primary (read/write) |
| Sweden | Secondary (read-only until failover) |

Failover would be managed using **cluster failover mechanisms**.

* * *

# 5. Traffic and Workload Distribution

For networking and connectivity:

- **Hub networking will be fully replicated** in Sweden Central.

For workloads:

- Only **5–10% of workload capacity initially deployed in Sweden**.

This supports:

- Failover readiness
- Infrastructure validation
- Reduced cost footprint

* * *

# 6. Design and Delivery Timeline

### Phase 1 – Design (3–4 weeks)

Activities:

- Technical workshops
- Architectural decisions
- Low-level design definition
- Risk and dependency identification

### Phase 2 – Build

Deployment of:

- Landing zone components
- Networking and connectivity
- Security baseline

### Phase 3 – Workload Enablement

- AKS deployment
- Pipeline deployment capability
- Application onboarding

### Phase 4 – Testing

Testing will include:

- Infrastructure validation
- Connectivity checks
- DR readiness testing

### Phase 5 – DR Exercise

- **Scheduled: Saturday 13 June**
- Simulated failover event

### Phase 6 – Hypercare

- **3–4 weeks post-DR test**

* * *

# 7. Key Risks and Dependencies Identified

Several technical risks still need validation:

### Azure Platform Limits

- CPU quota limits
- Subscription limits
- Availability zone capacity in Sweden Central

### Infrastructure Readiness

- ExpressRoute connectivity
- Networking topology replication

### Design Dependencies

- Final decision on database inclusion
- Traffic management updates (Front Door / Akamai)

These items will be addressed during the **design workshops starting this week**.

* * *

# 8. Governance and Stakeholders

A stakeholder list has been created covering:

- Cloud Infrastructure
- Networking
- Security
- Microsoft CSA team
- Enterprise Architecture
- Application teams

A **RACI model will be created** to clarify ownership.

Leadership has designated **Multi-Region as a priority initiative**, meaning:

- Regular **stand-ups**
- Weekly **leadership reporting**
- Strict milestone tracking

* * *

# 9. Next Steps

Immediate next steps:

1. Conduct **technical workshops to refine design**
2. Define **detailed prerequisites and deployment dependencies**
3. Confirm **database scope decisions**
4. Validate **Azure capacity and quotas in Sweden Central**
5. Finalise **HLD and LLD documentation**
6. Establish **environment deployment cadence**

* * *

✅ **Bottom line:**  
AIB is implementing a **Sweden Central DR region for Mobile 4**, focusing on **warm-standby recovery within a 4-hour RTO**, with the goal of validating the design through a **DR exercise in June**.

* * *

## One strategic question worth raising in your architecture discussions

Given your environment includes **AKS, SQL, and significant networking complexity**, it would be valuable to confirm:

**How traffic failover will be orchestrated across layers:**

- DNS / Front Door
- AKS ingress
- API gateways
- database failover mechanisms

Many DR programs fail because **traffic orchestration isn't clearly defined early**.