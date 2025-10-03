### **Context**

- Discussion centered on SailPoint integration for AIB, focusing on automation of B2B user onboarding, group membership management, attestation, and alignment with the iRequest and ITPAM projects.
- Current manual processes (inviting B2B users, adding/removing users from Azure groups) would be automated through a SailPoint API plug-in.

* * *

### **Constituent Parts of the Integration**

1. **API Plug-in**

    - Automates B2B user invites (currently manual).
    - Adds/removes users from Azure RBAC groups.
    - Stores user/group information in SailPoint for lifecycle management.
2. **iRequest Integration**

    - New forms for external users and Azure group management.
    - Updates to the existing Privileged User Request (PUR) form for privileged groups.
    - Workflow routing based on partner organisation (e.g., Global Bank, Accenture).
3. **Attestation**

    - Quarterly campaigns managed in SailPoint.
    - Approvers validate continued access.
    - Dependent on Infosys team’s setup.
4. **Dependencies**

    - External database being built by ITPAM project.
    - Forms and orchestration require that database.

* * *

### **Options Discussed**

**Option 1 – Internal API & Attestation Only**

- Build/test API plug-in internally (no iRequest engagement).
- Store identities in SailPoint and allow Infosys to run attestation.
- Deliverable: proof API works + attestation readiness.
- **Pros**: Simple, limited scope.
- **Cons**: Nothing live in production; no iRequest integration.

**Option 2 – Full Build Ready for iRequest (Production)**

- Put API into production.
- Work with iRequest (Kenny’s team) so forms can go live once database is available.
- Includes attestation.
- **Pros**: End-to-end readiness, aligned with future iRequest.
- **Cons**: Risk of rework if ITPAM database design or form structure changes.

**Option 3 – Expanded Scope (M365 & Entra Roles)**

- Same as Option 2, but also integrate Microsoft 365 and Entra ID roles via API.
- Requires additional SME effort and API calls.
- **Pros**: Bank positioned better long-term; full SailPoint coverage of Microsoft cloud roles.
- **Cons**: New scope not originally planned; potential over-extension; higher cost/time.

**Option 4 – Pause Further Work**

- Hold off on iRequest integration until ITPAM deliverables are complete.
- Limited progress (API largely built but not moved forward).
- **Pros**: Avoids wasted effort if dependencies shift.
- **Cons**: Delays integration; funding/accrual challenges.

* * *

### **Consensus / Next Steps**

- Options should be **condensed to three clear choices** with a single comparison table:

    - Description
    - Pros / Benefits
    - Risks
    - Financial implications
- Need financial clarity (Infosys days burnt vs. budget).
- Review requirements doc (M365 roles marked low priority).
- Await input from Kamal (budget & PO status).
- Likely direction: **Options 1–2 are the real choices; Option 3 adds scope, Option 4 is pause**.

* * *

✅ **In short**:  
The team is deciding between delivering a limited API + attestation pilot (Option 1), full readiness for iRequest integration (Option 2), or expanding into extra Microsoft roles (Option 3). Option 4 (pause) is possible but not preferred. The group leaned toward simplifying the choices and preparing a pros/cons/finance comparison table for stakeholders.