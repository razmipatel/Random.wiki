### **Call Summary (Joined Late – Key Points Only)**

**1. Identity Correlation Gap Identified**

- Current challenge: weak correlation between **Global ID and AID (staff ID)** for users, particularly B2B.
- Existing approach is **manual and not tightly governed**, creating risk of mismatch (up to ~3 months).

**2. SailPoint as the Core Solution**

- Proposal to use **SailPoint Identity Cubes** to:

    - Store and maintain correlation (Global ID ↔ Staff ID).
    - Stamp **staff ID onto B2B identities** where available.
- Introduce **automated processes** to manage and clean up identity relationships.

**3. B2B Lifecycle Integration Opportunity**

- Strong onboarding process already exists (roles, approvals, start/end dates, IDs).
- Gap identified specifically in **Azure B2B access management integration**.
- Opportunity to:

    - Embed B2B access into the **existing SailPoint lifecycle workflows**.
    - Align onboarding/offboarding with access provisioning and removal.

**4. Access Provisioning Model**

- Plan to:

    - Define **personas → map to access groups**.
    - Pre-assign users into baseline groups (e.g. initial 100–130 users).
    - Backend automation (your side) will enforce access via Entra ID / groups.

**5. Offboarding & Access Removal**

- Proposed improvement:

    - Trigger **SailPoint-driven deprovisioning** during termination.
    - Ensure:

        - Removal from all groups
        - IT-level access revocation
        - Periodic **attestation reviews** for validation

**6. Automation Direction**

- General agreement that:

    - Current process is **manual but simple → good candidate for automation**.
    - Aim is to create a **holistic, automated identity + access workflow** across SailPoint and Entra ID.

**7. Next Steps Agreed**

- Razmi to:

    - Schedule **checkpoint meeting (early next week, likely Tuesday)**.
- Stakeholders to:

    - Update and return **Excel (XLS)** with:

        - Personas
        - Access requirements
        - Owners / deputy owners
- Joint review session to validate approach before full implementation.

**8. Testing & Collaboration**

- There will be a **testing phase**:

    - Stakeholder team to provide users for **use case validation**.
    - Goal: ensure lifecycle + access behaves as expected end-to-end.

* * *

### **Key Takeaway**

The discussion is converging on **SailPoint-driven identity correlation + lifecycle automation**, with Entra ID B2B access tightly integrated—moving from fragmented/manual processes to a **standardised, automated identity governance model**.

* * *

### **Strategic Observations (for your role)**

- This is effectively evolving into a **source-of-truth decision**: SailPoint → Identity, Entra → Enforcement.
- The biggest design risk will be:

    - **Attribute authority (who owns staff ID?)**
    - **Timing of correlation vs access provisioning**
- You may want to formalise:

    - A **correlation policy** (mandatory vs optional attributes)
    - A **failure handling model** (what if no staff ID exists?)

* * *

### **Questions to Drive the Next Session**

- Should **access be blocked if identity correlation is missing/incomplete?**
- Do we need a **“pre-access quarantine” model** for uncorrelated B2B users?
- Who is the **system of record for identity attributes** long-term (SailPoint vs HR vs Entra)?
- How do we handle **re-hires or returning contractors** with previous identities?