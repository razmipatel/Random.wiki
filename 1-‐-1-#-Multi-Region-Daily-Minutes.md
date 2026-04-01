### **High-Level Summary – Multi-Region Standup**

**1. HLD Progress & Governance**

- Initial **High-Level Design (HLD) review with Satish** scheduled.
- Plan to introduce a **central “index page” (one-page overview)** linking all HLDs for better structure and navigation.
- Most teams progressing well; **some designs moving into LLD phase**.

**2. Delays & Non-Critical Dependencies**

- **MDET-related HLD is behind**, with vendor engagement required.
- Not on the **critical path**, so overall programme risk remains low.

**3. Logging & Monitoring Scope Control**

- Logging/monitoring HLD expanding beyond scope (towards enterprise integration).
- Direction given to **focus only on Sweden-specific use cases** for now.
- Additional use cases deferred to later phases.

**4. DNS Architecture – Key Design Decision Pending**

- Two approaches under review with Microsoft:
    - **Global DNS zones (single metadata location – North Europe)**
    - **Regional DNS zones (separate per region – improved resilience)**
- Key concern: **loss of DNS change capability if North Europe fails**.
- Decision expected imminently following Microsoft input.

**5. Key Vault & Secrets Management**

- **Key Vault replication/update mechanism still unresolved**.
- Dependency on discussion with Microsoft.
- Likely requirement for **Service Principal-based automation**.

**6. Deployment & Engineering Progress**

- **ExpressRoute build code for Sweden completed** and ready for deployment.
- Ongoing work:
    - LLD development
    - Test strategy documentation
    - Diagram finalisation

**7. Integration & Security Discussions**

- Logging integration discussions ongoing (e.g., QRadar alignment).
- Continued coordination with Microsoft on:
    - DNS
    - Testing strategy
    - Front Door / traffic management considerations

**8. Operating Model & Coordination**

- Strong emphasis on:
    - **Pre-briefing Microsoft with topics** to maximise productivity
    - Cross-team collaboration (e.g., DNS, logging, identity)

**9. Schedule Update**

- Daily standup **moving 30 minutes later (10:00 Ireland time)** starting next week.

**10. Team Update**

- New team member **Orla joining as Delivery Lead**.

* * *

### **Strategic Observations (for your role)**

- DNS decision is **architecturally critical** → impacts resilience, failover operations, and potentially identity/service endpoints.
- Key Vault + secrets replication remains a **design gap** → ties directly to your identity/SP automation model.
- Logging scope creep is a classic issue → good to see **use-case-driven containment** being enforced.

* * *

### **Questions to Consider**

- Should DNS be aligned with your **identity failover model (Entra endpoints, private endpoints, AKS ingress)** rather than treated purely as networking?
- For Key Vault replication, do you want:
    - **Pipeline-driven sync (CI/CD + SP)**
    - Or **event-driven replication (e.g., Event Grid + Functions)** for near real-time consistency?
- Does the logging design align with your **cross-region SOC visibility requirements**, especially if North Europe is unavailable?