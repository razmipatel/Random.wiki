### **Summary – B2B Identity Correlation Call**

**Key Takeaways (Executive Summary)**

- Current process **cannot support identity correlation natively** → requires enhancement.
- **Separate SailPoint identity cubes are mandatory** for B2B/privileged access vs staff identities.
- Correlation is **only required for offboarding**, not for access assignment.
- Proposed solution introduces:
    - **Staff ID capture + validation at onboarding**
    - **Post-processing correlation (rule/task-based, ideally automated)**
- Work is **in progress with Mike**, with follow-up design session planned.

* * *

### **1. Core Design Decision**

- B2B / external identities (or privileged identities) will:
    - Be created as **separate SailPoint identity cubes**
    - Have **independent entitlements** (e.g. Access Packages, PIM-enabled AZZ-RBAC groups)
- These **must remain separate from internal staff identities**due to:
    - Different entitlement models
    - Governance and lifecycle separation

* * *

### **2. Correlation Requirement**

- Correlation between identities is needed **only for offboarding scenarios**:
    - Ensures linked accounts are disabled/removed together
- Current state:
    - Manual process exists (mapping staff IDs to privileged accounts)
    - Driven by periodic feeds and manual reconciliation

* * *

### **3. Proposed Approach**

#### **A. Capture Staff ID During Onboarding**

- Add new field in SailPoint form:
    - “Existing AIB Staff ID?” (Yes/No)
    - If Yes → require **staff ID input**
- Implement **validation**:
    - Lookup to confirm user (first name / last name match)

#### **B. Store Attribute in Identity Cube**

- Staff ID stored as an attribute in the B2B/privileged identity cube

#### **C. Correlation Logic**

- Introduce **rule-based correlation**:
    - Match identity cubes using staff ID attribute
- Likely implemented as:
    - **Post-processing task**
    - Potentially automated (future state)

* * *

### **4. Constraints / Gaps**

- Cannot integrate correlation into **current onboarding flow**
- Requires:
    - Additional processing step after identity creation
- Existing SailPoint capabilities need:
    - Further validation (being investigated by Mike)

* * *

### **5. Actions & Ownership**

- **Mike**:
    - Investigating technical feasibility (rules, automation, validation)
- **Simon + Team**:
    - Progress design and alignment
    - Engage with Ian on related dependencies (e.g. branching)
- **Follow-up session planned (Wednesday)**:
    - Validate approach
    - Review implementation details
- **Razmi**:
    - To review/validate design once matured

* * *

### **Strategic Observations (for your architecture lens)**

- This aligns well with **separation-of-identity principle** (good practice for privileged/B2B access).
- Key risk area:
    - **Correlation integrity** → if staff ID is wrong or missing, offboarding gaps emerge.
- Consider strengthening with:
    - **Authoritative source validation** (e.g. HR/SAP lookup via API rather than manual entry)
    - **Immutable linking mechanism** (not just attribute-based matching)
    - **Audit visibility** → ensure correlation events are logged for compliance

* * *

### **Questions to Challenge the Design**

- Should correlation be **event-driven (real-time)** instead of batch/task-based?
- Can SailPoint leverage **identity stitching via authoritative source** rather than user input?
- What is the **failure mode** if correlation fails (e.g. orphaned privileged accounts)?
- Should this be extended to support **non-human identities / service principals** in future?