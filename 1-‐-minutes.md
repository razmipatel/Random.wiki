**Summary of the Multi-Region Daily Stand-up**

**Key Points**

- All planned **technical workshops for the week were completed**, giving the team enough clarity to move into the **design documentation phase**.
- The team is now focused on producing **High-Level Designs (HLDs)** for the multi-region architecture ahead of upcoming architecture review milestones.
- **Scope discipline is critical**: the project timeline is compressed (3 months instead of 6), so only **minimum DR capabilities for the second region** will be implemented initially.
- The second region is intended primarily as a **disaster recovery site for workloads currently hosted in North Europe**, not a fully replicated production environment.
- Teams are progressing across **ELZ, networking, ingress/egress architecture, connectivity, and monitoring**, with most work moving into documentation and diagram creation.

* * *

# Detailed Call Summary

## 1. Project Status & Direction

- All scheduled **multi-region design workshops** (including Microsoft participation) were completed successfully.
- The team now has a **clear direction of travel for the architecture**, though detailed technical work is still required.
- Focus has shifted to:

    - Producing **design documentation**
    - Preparing **architecture diagrams**
    - Capturing **scenarios and architecture decisions**

Upcoming milestones:

- **Architecture submission in ~2 weeks**
- **HLD presentation shortly after**
- Work must progress quickly to avoid delays that could cascade into downstream milestones.

* * *

# Workstream Updates

## Enterprise Landing Zone (ELZ)

- Key questions from workshops have been answered.
- Work has begun on:

    - **High-Level Design documentation**
    - **Architecture diagrams**
    - **“As-is vs To-be” architecture views**
- A follow-up discussion is scheduled on **DevOps and automation aspects**, which may influence some design areas.

* * *

## Networking & Connectivity

- Networking team has begun:

    - Creating **high-level connectivity diagrams**
    - Preparing architecture documentation.
- Need clarity on:

    - **External integrations for the Mobile 4 application**
    - Which integrations require **private endpoints** or external connectivity.
- Some external integrations (e.g., those not using private link) currently **route through proxies** and need to remain visible in the design.

* * *

## ExpressRoute & Firewall (Checkpoint)

- Initial architecture discussions are complete.
- Design work can begin, pending confirmation with the broader networking team.
- Automation of **Checkpoint deployment** is being explored.

* * *

## Ingress / Egress Architecture

- Design options for the **egress architecture** will be documented next week.
- One risk identified:

    - **Layer-7 capabilities (CDN, compression)** may be excluded from scope.
- This reduction in scope must be formally **documented as a risk** because it affects resilience goals.

* * *

## Front Door / Gateway / Firewall Responsibilities

Responsibilities for edge services were clarified:

| Component | Owner |
| --- | --- |
| Azure Front Door | Sachin / Connectivity team |
| Application Gateway | Sachin / Connectivity team |
| Akamai | Networking |
| Checkpoint Firewall | Networking |
| Firewall configuration | Connectivity |

* * *

## Logging and Monitoring

- Progress delayed due to **personal circumstances affecting the responsible engineer**.
- If the person does not return next week, the workstream will be **reassigned**.

* * *

## Splunk Logging Architecture

- Discussion underway with the Splunk team on **how the service will operate in a second region**.
- The team will return with **deployment options** which will then be evaluated against:

    - Cost
    - Resilience
    - Risk

* * *

## Storage & Data Replication

- There was discussion about **storage accounts and replication strategies**.
- No universal solution exists since **replication requirements vary by service**.
- The team will define a **high-level strategy**, while individual services decide their replication requirements.

However, a key decision from leadership:

> 
> **Data replication for this phase is largely out of scope.**

This significantly simplifies the design.

* * *

# Strategic Direction for the Multi-Region Design

The most important message from the call was around **scope and expectations**.

### Project Timeline

- Originally a **6-month project**, now compressed into **3 months**.

### Design Goal

- Build a **DR capability for Mobile 4 workloads**, not a full active-active multi-region platform.

### Disaster Scenario Being Designed For

- Complete failure of the **North Europe Azure region**.

### Recovery Expectations

- **4-hour recovery objective**
- **Degraded service is acceptable**
- Only **critical components of Mobile 4** will run in the DR region.

### Scope Reduction Decisions

To meet the timeline:

- Data replication is largely excluded.
- Full production-grade hosting capability is not required.
- Some components may remain single-region for Phase 1.

This will enable the team to deliver a **Phase 1 DR capability**, with further improvements in later phases.

* * *

# Phase Approach

**Phase 1**

- Meet June milestone.
- Provide basic DR capability.
- Degraded service acceptable.

**Phase 2**

- Improve resilience.
- Expand services replicated to DR.
- Enhance platform maturity.

* * *

# Delivery Expectations

- Work will follow a **weekly delivery cadence**.
- Any blockers must be **escalated immediately**.
- The primary objective is **meeting the timeline**, not perfecting the platform.

* * *

✅ **Overall conclusion:**  
The multi-region project has moved out of discovery and into **design production**. The architecture direction is now largely agreed, with the focus shifting to documenting HLDs while strictly managing scope to ensure the DR capability can be delivered within the compressed project timeline.