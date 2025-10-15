## **Summary of SailPoint Security Meeting**

### **1. Purpose of the Meeting**

The meeting was convened to:

- Review the **SailPoint integration options and roadmap** prepared by Command and Razmi.
- Address **Leandro’s concerns** raised during the M4 working group regarding SailPoint’s progress and alignment with the **Cloud Control Framework (CCF)** readiness checklist.
- Clarify **delivery timelines, ownership, and dependencies** for the automated attestation and access governance workstream.

* * *

### **2. Key Discussion Points**

#### **a. Current State & Checklist Review**

- Leandro highlighted an **amber (in-progress)** status for **Identity Governance and Administration (IGA)** in the CCF checklist.
- The concern centres on **automated attestation** of user access to Azure and Entra ID workloads via SailPoint.
- The current process relies on **manual scripts** to export and review account and role assignments, which need automation via SailPoint integration.

#### **b. Expectations and Timelines**

- Leandro requested **clarity and confidence in the delivery plan**—not immediate completion.
- A **formal plan or timeline** is needed by **3rd November** to update the programme’s readiness report.
- The group agreed **Q1 2026** is a realistic delivery target for full SailPoint attestation integration.

#### **c. Scope and Coverage**

- The attestation scope will include:

    - **Azure RBAC groups** specific to the Mobile 4 (M4) programme.
    - **Entra ID built-in roles** (e.g., Global Administrator, Intune Administrator).
    - **Microsoft 365 roles**, though some dependencies remain.
- The **automation proof of concept** for built-in roles is already working in **Dev**, and the **M365 roles automation** is live in **Production**.

* * *

### **3. Delivery Ownership and Dependencies**

#### **a. Key Delivery Parties**

- **Infosys**: Responsible for attestation integration and deployment.
- **KTSL / Service Engineering (Kenny’s team)**: Building the new **iRequest forms** and workflow logic.
- **Cloud Foundations**: Likely overall delivery lead, coordinating dependencies and approvals.
- **ITPAM Project**: Provides integration touchpoints between iRequest and SailPoint APIs.
- **SailPoint Professional Services**: Developing the **custom plugin** to support API-based integration.

#### **b. Dependencies and Overlaps**

- Multiple dependencies exist between **Cloud Foundations**, **Identity**, and **ITPAM** projects.
- Coordination required among **Infosys, KTSL, and SailPoint PS** to ensure sequencing of:

    1. iRequest → SailPoint integration
    2. New connector deployment into Production
    3. Attestation automation rollout

* * *

### **4. Risks and Concerns**

- **Resource continuity risk:** Key contributors like Razmi and others may roll off before Q1 2026 delivery.
- **Dependency complexity:** Cross-team coordination between Cloud Foundations, ITPAM, and service engineering is critical.
- **Historical delivery challenges:** Similar integrations have failed in the past due to lack of ownership and prioritisation.
- **Governance and oversight:** Without a consolidated plan, progress visibility remains limited.

* * *

### **5. Agreed Actions / Next Steps**

1. **Razmi and Command** to:

    - Finalise and document the **implementation plan** covering:

        - Scope and dependencies
        - Roles and responsibilities
        - Delivery timeline and resource ownership
        - Risks and mitigation
    - Share the plan with **Colm** for review and socialisation.
2. Present the plan to **Leandro** and the **programme leadership** for agreement and tracking.
3. Confirm alignment between **Infosys**, **KTSL**, and **SailPoint PS** on delivery effort and resource availability.
4. Schedule a **follow-up meeting** in a few days to validate the plan.
5. Update the **CCF readiness checklist** once the plan is approved, to move IGA from *amber* to *green*.

* * *

### **6. Conclusion**

The meeting concluded with agreement to:

- Proceed with **Option 2 + Option 3**, prioritising **attestation automation** via SailPoint integration.
- Treat **Q1 2026** as the delivery target, contingent on resource retention and inter-team coordination.
- Focus on producing a **documented, actionable plan** as evidence for governance readiness and programme reporting.## **ailPoint Integration – Executive Summary**

### **Objective**

Enable automated **attestation and governance of privileged access** across Azure, Entra ID, and Microsoft 365 via SailPoint integration.

* * *

### **Current Status**

| **Area** | **Status** | **Notes** |
| --- | --- | --- |
| Identity Governance & Administration (IGA) | 🟠 *Amber* | Manual attestation scripts in use; automation planned via SailPoint |
| Azure & Entra ID Role Attestation | 🟢 In Progress | Automation proven in Dev; production connector pending |
| M365 Role Attestation | 🟢 Automated | Live in production; minor role coverage gaps |
| iRequest ↔ SailPoint Integration | 🔵 Dependency | Requires IT PAM integration touchpoints and new request forms |

* * *

### **Key Dependencies**

- **Infosys:** Attestation build and deployment
- **KTSL / Service Engineering:** iRequest form and workflow build-out
- **SailPoint Professional Services:** Custom API plugin
- **IT PAM Project:** Delivers integration layer for iRequest ↔ SailPoint
- **Cloud Foundations:** Overall delivery lead and governance coordination

* * *

### **Risks & Issues**

- **Resource continuity:** Key SMEs (Razmi, Command) may roll off before Q1 2026
- **Complex inter-team dependencies** between Cloud Foundations, IT PAM, and KTSL
- **Historical delivery challenges** from prior integration attempts
- **Programme visibility:** Requires formal plan for CCF readiness evidence

* * *

### **Next Steps**

1. **Finalize Implementation Plan** (Command & Razmi)

    - Define scope, roles, dependencies, and Q1 2026 milestones
2. **Align Delivery Ownership** with Infosys, KTSL, and SailPoint PS
3. **Review with Colm and Programme Leadership**
4. **Update CCF Checklist** to reflect agreed plan and risk mitigations
5. **Follow-up Meeting:** Validate plan and readiness by **3 Nov 2025**

* * *

### **Target Outcome**

By **Q1 2026**, achieve:

- Automated attestation for Azure RBAC & Entra ID roles
- Full governance integration with SailPoint
- CCF IGA status → 🟢 Green
- Improved compliance and operational efficiency across privileged access reviews