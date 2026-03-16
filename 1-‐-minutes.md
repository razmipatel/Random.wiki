**Summary – Azure Multi-Region Daily Stand-Up**

**Key points**

- Focus remains on **preparing the Sweden region deployment**, starting with **core components in a lab environment**.
- Work continues on **automation, DevOps integration, AKS HLD design, and architecture diagrams**.
- **Networking design (IP ranges and naming conventions)** for the secondary region was clarified.
- **Resilience design concerns** raised around **Front Door, caching, and compression architecture** (Akamai vs Azure Front Door).
- Some **documentation and integration workstreams** are progressing in parallel.
- Razmi will begin contributing to the **IAM aspects later in the week**.

* * *

# 1. Multi-Region Deployment Progress

- The team is preparing a **lab environment for the Sweden region** before redeploying production components.
- The **deployment sequence** will be:

    1. Deploy **core components**
    2. Deploy **other infrastructure components (ITH)**
- The lab environment will primarily support the **internal infrastructure team**, not wider teams like security.

This lab deployment is intended to validate **automation and infrastructure setup before full multi-region rollout**.

* * *

# 2. DevOps and Automation

- A **separate DevOps and automation call** is scheduled to discuss:

    - Replication requirements
    - Infrastructure automation design
- Microsoft is expected to provide **clarification on replication approaches**.

Marcelo is also:

- Working through **failure scenarios for the architecture**
- Planning to publish documentation summarising **failure modes and resilience considerations**.

* * *

# 3. AKS Architecture Work

- Work on the **AKS High-Level Design (HLD)** will begin soon.
- Current priorities include:

    - Completing **backlog items**
    - Finishing **change request testing**
- Additional discussions may be needed on:

    - **Key vault usage**
    - Other infrastructure dependencies.

* * *

# 4. Networking Design for the Secondary Region

Networking details for the Sweden region were clarified.

**IP addressing scheme**

- North Europe: `172.19.x.x`
- Sweden region: `172.29.x.x`

This keeps regional addressing **clearly separated and easier to manage**.

A shared **networking spreadsheet** exists to track:

- VNet ranges
- Subnet allocations
- Other network configuration.

* * *

# 5. Naming Conventions

- No separate naming convention will be introduced for the secondary region.
- The team will continue following **Microsoft Cloud Adoption Framework (CAF) naming standards**.

Example approach:

- Replace the region identifier (e.g. **NEU → SDC** for Sweden).

* * *

# 6. Integration Architecture Work

Work is underway to document **external integrations**.

Focus areas:

- Integrations through **private endpoints**
- Integrations through **proxy services**
- Determining which integrations occur **inside vs outside the region**

Marcelo will help confirm the **list of integrations**.

* * *

# 7. Documentation Work

Documentation tasks underway:

- Reviewing **existing HLD documentation**
- Preparing **multi-region architecture documentation**
- Documenting:

    - **Out-of-scope components**
    - **risk areas**
    - **resilience architecture**

* * *

# 8. Architecture Risk Identified – Front Door / Akamai

A significant architecture concern was raised.

### Current situation

Capabilities are split between:

- **Azure Front Door**
- **Akamai**

Functions involved:

- Web Application Firewall
- Caching
- Compression

### Risk

If **Azure Front Door experiences a global outage**, both regions could become unavailable.

### Proposed mitigation

Allow **DNS failover to bypass Front Door** and route traffic directly.

Trade-off:

- Loss of **caching and compression features**.

This requires discussion with:

- Application teams
- Akamai team
- Architecture team.

* * *

# 9. Actions / Follow-Ups

Key follow-ups from the call:

- Confirm **replication approach with Microsoft**
- Complete **lab deployment of core components in Sweden region**
- Document **failure scenarios for multi-region architecture**
- Validate **Front Door vs Akamai design**
- Confirm **integration architecture**
- Finalise **network addressing documentation**

* * *

# 10. Identity / IAM Work

Razmi was mentioned in the call.

- Identity work for the multi-region architecture will begin **later in the week (from Wednesday)**.
- Razmi will join the **DevOps call later today**.

* * *

💡 **Identity angle you may want to bring into the multi-region discussions (when you start Wednesday):**

1. **Regional identity dependencies**

    - Entra ID availability vs regional services
2. **Key Vault failover patterns**

    - secret replication or dual vault design
3. **Managed Identity behaviour across regions**
4. **PIM and RBAC propagation considerations**
5. **Break-glass access strategy during regional outages**