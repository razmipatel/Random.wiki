### **Summary – Daily Multi-Region Call**

**Key Points (Executive Summary)**

- HLD (High-Level Design) is progressing well; first drafts are in place across teams.
- Missing diagrams from legacy HLD are causing delays—some need to be recreated.
- Decision leaning toward **enhancing the existing HLD rather than producing a separate LLD**.
- Integration scope (especially for “F4” in primary vs secondary region) remains unclear and needs definition.
- Security and logging considerations (notably Entra logs and regional resilience) are being actively reviewed.
- Tight timelines: **HLD review and stakeholder approval required by end of week**.

* * *

### **1. HLD Progress & Challenges**

- Initial HLD drafts are generally in good shape.
- Key issue:
    - **Legacy diagrams missing/unavailable** in Confluence and backups.
    - Result: Teams must **recreate diagrams from scratch**, impacting timelines.
- Updated diagram resources have been shared and should now be reusable.

* * *

### **2. LLD Approach Decision**

- Current direction:
    - **Extend the existing HLD** instead of producing a separate detailed LLD.
- Rationale:
    - Limited net-new complexity (e.g., minimal changes to RBAC/group structures).
    - Avoid duplication and streamline governance/approvals.
- Governance note:
    - Changes will be handled via **version updates to ratified documents**.

* * *

### **3. Integration Dependencies (Key Risk Area)**

- עדיין unclear:
    - What integrations exist in **primary region (F4)**.
    - What must be replicated in **secondary region (Sweden)**.
- Actions underway:
    - Ongoing analysis based on email responses (not yet definitive).
- Risk:
    - Potential design gaps if integrations are not fully identified early.

* * *

### **4. Security & Logging Considerations**

- Discussion on:
    - **Entra ID logs and regional resilience**.
    - Proposal:
        - Stream logs to **secondary region (Sweden)** for redundancy.
- Security team input required to finalise approach.

* * *

### **5. Timeline & Delivery Expectations**

- **End-of-week deadline** for HLD completion.
- Required steps before submission:
    - Internal team reviews (today/tomorrow).
    - Stakeholder review and approval.
- Emphasis on:
    - Early escalation if timelines are at risk.

* * *

### **6. Next Steps / Actions**

- Recreate missing diagrams and update HLD.
- Finalise integration mapping (primary → secondary region).
- Confirm logging and security architecture (with security team).
- Complete internal reviews and prepare for stakeholder sign-off.
- Schedule follow-up reviews (e.g., with Gordon, Marcello).

* * *

### **Strategic Observations (For You)**

- The **HLD vs LLD consolidation**is efficient but introduces risk:
    - Ensure **operational detail (normally LLD-level)**is not lost—especially for:
        - RBAC scoping
        - Identity flows (B2B / Access Packages)
        - Logging pipelines
- Integration ambiguity is your **biggest architectural risk right now**:
    - Consider driving a **formal integration inventory** (even lightweight) to de-risk Sweden rollout.

* * *

### **Questions to Consider**

- Do you need a **“minimum viable LLD appendix”** to avoid gaps later (e.g., for operations/SOC)?
- Should integration dependencies be **tracked as a formal deliverable** (e.g., matrix per region/workload)?
- Is the **logging design aligned with your earlier resilience concerns** (Log Analytics + Event Hub regional dependency)?