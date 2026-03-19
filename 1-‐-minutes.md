### **Summary of Key Points (Meeting Segment Only)**

- **Branching & Dev → Pre-Prod Deployment**

    - Unclear expectations around **branching strategy in SailPoint**.
    - Current blocker: cannot progress to **pre-prod without proper branching model**.
    - Decision: **defer detailed discussion to follow-up session**.
- **Approval Workflow Design (B2B Form)**

    - Confirmed **no manager dropdown required**.
    - Approval flow:

        1. **Line Manager (from SAP)**
        2. **B2B Partner Sponsor Group (via AD → SailPoint workgroup)**
        3. **Governance control via AD group ownership (Simon + Brian)**
    - Governance enforced through **AD group ownership for final approval layer**.
- **AD Group Strategy**

    - **One AD group per partner/application**.
    - Groups linked to SailPoint workgroups.
    - Naming approach discussed (example pattern):

        - `LG-Icertify-B2B-APP-<Partner>`
    - Managed **on-prem AD**, not cloud-native.
- **Access Packages & Ownership**

    - Ownership shifting toward **Mobile 4 stakeholders (John Lynch / team)**.
    - Razmi transitioning out but still supporting informally.
    - Need clarity on **long-term ownership of access package definitions**.
- **PIM-Enabled Groups Integration**

    - Unclear ownership of **PowerShell script for entitlement mapping into SailPoint**.
    - Previously assigned to Sean, but **capacity issues → needs reassignment**.
    - Action: confirm ownership (likely Mike or AIB internal team).
- **B2B Lifecycle & End-Date Handling**

    - Key requirement: **end-date driven lifecycle management** in SailPoint.
    - Approach:

        - B2B form includes **start + end date**.
        - SailPoint triggers:

            - Notification before expiry
            - Extension or deprovision workflow
    - Future consideration:

        - If user has **Staff ID (SAP)** → lifecycle tied to SAP termination.
        - Otherwise → managed purely via SailPoint.
- **Identity Correlation Challenge**

    - Need to correlate:

        - **B2B identity ↔ Staff ID ↔ other accounts**
    - Proposed solution:

        - Add **Staff ID field to B2B form**
        - Validate + store in identity cube
        - Enables automated lifecycle linkage
    - Alternative (less preferred): name-based matching.
- **Progress & Status Updates**

    - B2B form and notifications:

        - ~**75% complete (Dev)**
        - Remaining: approval flow tweaks + notification validation
    - Some tasks blocked until:

        - **Branching model agreed**
        - **Move to pre-prod**
- **Open Actions / Gaps**

    - Await:

        - Effort estimates (Mike) for lifecycle + end-date logic
        - Clarification on PIM entitlement script ownership
    - Need to:

        - Add **email templates**
        - Assign owners to newly identified tasks
        - Define correlation approach (staff ID vs other methods)

* * *

### **Key Takeaways (Architectural Perspective)**

- You are converging on a **clean governance model**:

    - Deterministic approvals (no user choice)
    - Strong separation of:

        - **Request flow (SailPoint)**
        - **Governance control (AD groups)**
- The biggest architectural risks emerging:

    1. **Branching / deployment model immaturity** (Dev → Pre-Prod gap)
    2. **Identity correlation strategy not fully defined**
    3. **Ownership ambiguity (scripts, lifecycle logic)**

* * *

### **Strategic Questions to Consider**

- Should identity correlation be **mandatory (Staff ID required)** for all B2B users to avoid future reconciliation issues?
- Do you want to **standardise lifecycle authority**:

    - SAP as source of truth for all identities (including B2B-linked)
    - vs dual model (SailPoint for external-only)?
- Is there a need to formalise a **DevSecOps model for SailPoint** (branching, versioning, promotion pipelines)?