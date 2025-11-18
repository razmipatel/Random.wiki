# **Databricks Daily – Summary**

## **Top Summary**

- **Phase structure clarified**:

    - *Phase 0* completed (Test workspace delivered in October).
    - *Phase 1* complete today (HLD, ALB, CFDF reviews; LLD submitted).
    - *Phase 2* = Production workspace deployment (replica of Test).
    - *Phase 3* = 2026 production–lower-environment integration work; not in current scope.
- **Current LLD will be submitted today**; a revised LLD may be required in 2026 once Security and Architecture agree requirements.
- **Team should not focus on 2026 changes now**; concentrate solely on closing the current LLD.
- **Nexus / Key Vault / Secret Scopes** need alignment and follow-up with Nitin and security.
- **Bucket connection and firewall changes** require testing.
- **Security controls dashboard** requires additional screenshots and filter updates.
- **Post-go-live support** will be primarily via Cloud Ops (Paul Berg) with ongoing Databricks support discussions.

* * *

# **Meeting Highlights**

## **1. Phase Clarifications**

### **Phase 0** (Completed)

- Test workspace delivered mid-October.
- Rajesh onboarded, loaded data, trained models for PoC.
- Bank leadership saw value; potential future funding.

### **Phase 1** (Completing today)

- Because Phase 0 was accelerated, it bypassed some design stages.
- Now caught up:

    - HLD done
    - ALB done
    - CFDF done
    - LLD is being finalised today

### **Phase 2 – Production Workspace**

- Target deployment: **28 November**
- Production workspace = **exact replica** of Test workspace.
- No dependency on Phase 3 or 2026 design discussions.

### **Phase 3 – Production–Lower Environment Data Integration (2026)**

- Not being delivered now.
- Security + Architecture + Rajesh to agree requirements next year.
- **Two options for 2026** (still open):

    1. Rework current LLD next year
    2. Create a brand-new LLD for 2026 integration work

### **Guidance to Team**

- **Do not worry about 2026 scope**; it only creates distraction.
- Focus on **closing the LLD for 2025**.

* * *

## **2. LLD for Today’s Review**

- Document will show:

    - **3 subscriptions**
    - **3 ADLS accounts**
    - Structure remains unchanged
- Appendix A explains:  
“Current LLD does not reflect the production–data integration pattern defined for 2026. A revised LLD will be created once Security and Architecture confirm requirements.”
- Some sections referencing **2026 data integration** need adjustment or removal where not applicable to 2025.

* * *

## **3. Post-Go-Live Support**

- **Infrastructure maintenance**: Cloud Ops (Paul Berg).
- **Databricks functional support**: still in discussion; Paul Berg expected to assist.

* * *

## **4. Nexus, Key Vault, and Secret Scope Alignment**

- Nexus access is available for Dev/Test.
- Currently using init scripts with hard-coded secrets → must be replaced with **Key Vault-backed secret scopes**.
- Actions:

    - Coordinate with **Nitin** today on Key Vault and secret scope enablement.
    - Request a **service account** for Nexus connection (avoid test/local accounts).
    - Review Prateek’s draft email to Security on init script storage locations (pros/cons) → **delay until after today’s LLD presentation**.

* * *

## **5. Bucket Connection / Firewall**

- Firewall changes *appear* to be completed.
- Team to validate connectivity internally.
- Call to be arranged with Prateek and Sachin for testing.

* * *

## **6. Security Controls Dashboard**

- Screenshots added for IAM control.
- Still missing several other controls.
- Not urgent but needs regular updates.
- Prateek to continue chasing/supporting.

* * *

## **7. Q&A and Clarifications**

- Team reassured that:

    - Current LLD is solely for 2025 deployment.
    - 2026 design decisions will be driven by Rajesh + Security/Architecture.
    - The team should not get distracted by future-state integration models.

* * *

## **8. Next Steps**

### **Immediate**

- Finalise LLD and present today.
- Complete Test Workspace handover to Rajesh today.
- Test bucket/firewall connectivity.
- Meeting with Nitin to align on Key Vault + secret scopes.
- Hold off sending email to Security re init scripts until after LLD approval.

### **Short Term**

- Prepare service account request for Nexus access.
- Continue updating security controls evidence.
- Review production workspace prerequisites.