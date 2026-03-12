### Summary of Azure Multi-Region Daily Stand-Up

**Key points**

- The team has begun **daily stand-ups to coordinate the Azure multi-region design effort**, focusing on blockers and alignment rather than detailed status updates.
- Current workstreams include **identity design updates, ExpressRoute design, disaster recovery planning, and ingress architecture**.
- Several **design dependencies and open questions remain**, particularly around **DR definitions (RTO/RPO), DNS architecture, and cross-team ownership of ingress components**.
- Most teams are **still in the design phase**, with more detailed work expected to progress next week.

* * *

## 1. Stand-Up Format and Objectives

- This was the **first structured daily stand-up** for the multi-region initiative.
- The meeting will:

    - Focus on **blockers, risks, and coordination**, not deep status reporting.
    - Shift focus depending on the phase (e.g., design, build, operations).
- Current emphasis is **design work across multiple infrastructure components**.

* * *

## 2. Workstream Updates

### SECO / Database Design

- Initial design discussion completed.
- The architect is currently handling **change requests related to build activities**.
- **High-Level Design (HLD)** work will begin **next week**.
- No blockers identified.

* * *

### ExpressRoute Design

- ExpressRoute architecture work is underway.
- Follow-up discussions have clarified **design direction and technical details**.
- Work continues on refining the design documentation.
- No major blockers reported.

* * *

### Identity Architecture (Razmi)

- Question raised regarding whether to **update the existing Identity HLD**.
- Decision:

    - **Existing ratified designs cannot be modified** for audit and traceability reasons.
    - Instead:

        - **Copy the existing design**
        - Create a **new version**
        - Highlight only **changes required for multi-region support**.
- Identity design work will **start next week**.

* * *

## 3. Disaster Recovery Planning

Discussion raised around **availability and DR assumptions**.

Key gaps identified:

- No **formal list of failure scenarios** defined yet.
- DR events and availability risks need to be defined at the **business level**, not only technical.
- These scenarios will shape architecture decisions.

Example considerations raised:

- Loss of application services or web capabilities.
- Need to evaluate **partial feature availability vs full failover**.

Next steps:

- **Dan is preparing a list of failure scenarios**.
- These will inform DR architecture decisions.

* * *

## 4. RTO and RPO Clarification

- **RTO (Recovery Time Objective)** has been discussed previously.
- **RPO (Recovery Point Objective)** values were requested by the team.
- Some numbers exist but require verification before sharing.

* * *

## 5. Ingress Architecture Ownership

The ingress architecture is complex and involves **multiple teams and technologies**.

Proposed ownership model:

| Component | Owner |
| --- | --- |
| Akamai layer | Jordan / Barry |
| Azure Front Door → Application layer | Sachin |
| Checkpoint infrastructure | Air team |
| Firewall layer | Sachin |
| DNS | Shared (Azure + Air responsibilities) |
| Private Link / Private Endpoints | Sachin |

Leadership coordination:

- A central coordination group (including **Ramesh, Andy, Sachin, Daniel and others**) will ensure **integration across all components**.