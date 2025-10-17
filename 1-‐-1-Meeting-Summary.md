## **Summary of Weekly SailPoint Call**

### **1. Context and Objectives**

- The meeting reviewed progress on the **SailPoint development work** for:

    - **B2B account creation and provisioning**
    - **Attestation process improvements**
    - **Replacement of the existing connector with a new one**
- **Nick Johnson’s handover**: Luke has stepped in to backfill delivery responsibilities previously managed by Nick.

* * *

### **2. Current Status**

- **Development Lead:** Bhavna

    - Most provisioning-related custom plugin work is completed, including:

        - B2B provisioning
        - Azure and Mobile4 RBAC groups
        - Entra roles and standard groups (e.g., Defender)
    - **Outstanding tasks:**

        - M365 roles provisioning
        - Aggregation work in preparation for attestation testing.
- **Testing Environment:** Development environment (Dev) in use for integration and initial testing.
- **Access:** Developer access to storage and databases confirmed.

* * *

### **3. Requirements and Dependencies**

- **Requirements:**

    - Drafted but **not yet finalized or signed off**.
    - Inputs required from multiple teams:

        - **Governance (Sean and Jay)** – attestation requirements.
        - **Project/IRequest (Kenny’s team)** – provisioning and approval workflows.
        - **Infosys team** – integration details and API alignment.
    - There’s concern that Bhavna is developing with **placeholders** due to incomplete requirements.
- **Dependency on I-Request Project:**

    - Integration expected **next year** due to IT PAM project timeline delays.
    - SailPoint work will proceed independently, with **API readiness** for future I-Request integration.

* * *

### **4. Key Technical Points**

- **Connector Replacement:**

    - New connector to replace existing app in SailPoint for provisioning and attestation.
    - Migration will include workflows from the current app.
- **Aggregation Logic:**

    - Most entitlement aggregation will work **out-of-the-box**.
    - **Custom PowerShell scripts** required only for:

        - PIM-enabled groups
        - M365 role groups
- **Testing Plan:**

    - Dev → Pre-Prod → Prod progression.
    - Some requirements can only be validated in Pre-Prod.

* * *

### **5. Timelines and Resource Considerations**

- **Development Timeline:**

    - Estimated **4–6 weeks** for full connector development, testing, and migration.
- **Target Dates:**

    - Aim to complete development by **end of November**.
    - **Production deployment** may move to **early December or early next year**, depending on testing outcomes.
- **Budget & PO:**

    - Existing PO includes **~200 forecasted hours**, with ~65 hours used.
    - 5 days of SailPoint Professional Services previously forecasted for integration into Access Reviews may still be required post-development.

* * *

### **6. Risks and Issues**

| **Risk/Issue** | **Impact** | **Mitigation** |
| --- | --- | --- |
| Requirements not finalized | Development rework or missed functionality | Urgent workshop to finalize and sign-off |
| Dependencies on I-Request project | Integration delay | Proceed independently, design APIs for future connection |
| Resource availability (Bhavna) | Development delay | Confirm access and workload priorities |
| Budget alignment | Possible shortfall | Reassess effort forecast once requirements are finalized |
| Overlapping assumptions across teams | Misaligned delivery | Consolidate requirements under single owner (Sean/Jay) |

* * *

### **7. Agreed Next Steps**

1. **Finalize Requirements:**

    - Consolidate inputs from Governance, I-Request, Infosys, and Identity teams.
    - Sign off by: Sean, Jay, Jared, Identity Management, and Security.
2. **Continue Development:**

    - Bhavna to progress with placeholders and aggregation work.
3. **Validate Access & Setup:**

    - Confirm Bhavna’s sandbox and development access.
4. **Prepare Revised Plan:**

    - Luke and Razmi to draft an updated delivery and testing plan.
5. **Next Checkpoint Meeting:**

    - **Early next week (after Wednesday)** to review finalized requirements and revised timelines.

* * *

### **8. Overall Summary**

The SailPoint connector redevelopment is progressing but hindered by **unfinalized requirements** and **unclear integration dependencies** with I-Request.  
The immediate focus is on:

- Completing development of provisioning and attestation components.
- Consolidating and signing off requirements.
- Planning a realistic delivery timeline before attempting production deployment.