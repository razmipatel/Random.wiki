### 🧩 **Purpose of the Call**

To review the **status, timelines, and next steps** for ongoing SailPoint IdentityIQ (IIQ) development activities — primarily the **Entra ID connector plug-in**, **application merging**, and **certification campaign design** — as well as to align on **PO hours**, **invoicing**, and **release planning**.

* * *

### 🔑 **Key Discussion Points**

#### 1. **Development Progress & Pending Work**

- **Plugin Testing**:

    - Minor work (~8 hours) remaining for testing and documentation of the new plug-in.
    - Expected completion: **next week (mid–late October)**.
- **Hardcoded App Name Issue**:

    - Currently hardcoded; needs to be passed dynamically from config.
    - Considered **low priority** and deferred for now.
- **Plugin Merging (Two Applications)**:

    - Need to **merge existing “AD” and new “Entra ID” connectors**.
    - The AD connector uses PowerShell scripts to aggregate entitlements; Entra ID connector does not.
    - Tasks:

        - Move and test PowerShell aggregation scripts.
        - Clean up redundant scripts (Razmi to review/advise).
    - Estimated effort: **~5 days**.

* * *

#### 2. **Certification Campaigns**

- **With Provisioning Turned Off**:

    - Focus on aggregation and running certifications only.
    - Minimal complexity; estimated **5 days**.
- **With Provisioning Turned On**:

    - Complex — involves rules for revocation of roles and groups, plus PowerShell integration.
    - Requires custom “before provisioning” rule to differentiate certification-driven revocations.
    - **Estimated 3 weeks**, possibly longer due to multiple scenarios and dependencies.

* * *

#### 3. **Microsoft 365 (M365) Integration**

- **Current State**:

    - Some groups handled natively.
    - **Compliance roles** require PowerShell for aggregation and provisioning.
- Razmi to provide PowerShell scripts for provisioning/deprovisioning of compliance roles.
- Complexity due to mixed entitlement sources — may extend beyond current 3-week estimate.

* * *

#### 4. **Timeline & Release Strategy**

- Developer working **part-time (~2 hours/day)**; timelines to extend accordingly.
- Constraints:

    - **AIB service protection period (Nov–Dec)**.
    - Potential **resource changes** in programme team.
- **Two release options discussed**:

    1. **Split Release**

        - First release: Read-only (aggregation, certifications only).
        - Second release: Full provisioning integration (next year).
        - Pros: Enables attestation earlier.
        - Cons: Doubles test/release effort for both Bavana and Infosys.
    2. **Single Combined Release**

        - Simplifies deployment but defers automation benefits.
- **Decision pending** AIB’s internal review (target: end of next week or early following week).

* * *

#### 5. **POs, Effort, and Invoicing**

- **PO1 (180 hours)**: 27.5 hours used.
- **PO2 (160 hours)**: ~11.5 hours used (testing hours not yet added).
- Some unplanned additional work (especially around application merging) requires **extra hours / new PO**.
- Bavana to:

    - Recalculate and issue **updated quote** for additional effort.
    - Clarify overlap and ensure effort mapping to correct PO.
- AIB to:

    - Review PO utilisation and **confirm payment schedule**.
    - **Invoice due dates passed** (4th & 9th October); need confirmation to avoid work stoppage.

* * *

#### 6. **Action Items & Next Steps**

| **Action** | **Owner** | **Due/Notes** |
| --- | --- | --- |
| Complete plug-in testing & documentation | Developer | ~Next week |
| Review PowerShell aggregation script cleanup | Razmi | During merging activity |
| Confirm if Entra ID connector already aggregates entitlements | Razmi & Developer | Before merge |
| Provide PowerShell scripts for M365 compliance roles | Razmi | Upcoming iteration |
| Map current PO usage and identify new PO for extra work | Komal / Bavana | Before next call |
| Align internal AIB team on release approach (split vs single) | Razmi / Komal / AIB PM | By end of next week |
| Plan timeline with service protection & resource availability | AIB PM (Ed) | In coordination with Bavana |
| Confirm invoice payment schedule | AIB Programme Leadership | Urgent (overdue) |

* * *

### 🧠 **Key Risks / Dependencies**

- Delay in **I-Request form readiness** may impact provisioning work.
- Complex rule logic for certification revocation may exceed current estimates.
- Pending **internal AIB planning decisions** could shift December timelines.
- **Invoice delays** may temporarily halt ongoing development.

* * *

### 📅 **Summary Timeline (Tentative)**

| Phase | Description | Target |
| --- | --- | --- |
| Plugin testing & cleanup | Complete testing, doc updates | End of next week |
| Merge AD + Entra ID connectors | Aggregation & script validation | Late Oct / Early Nov |
| Certification (read-only) | Campaigns without provisioning | November |
| Certification (full provisioning) | Complex rule integration | December–January |
| Production/UAT Support | Final phase | Early 2026 |