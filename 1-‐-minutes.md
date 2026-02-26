## Key outcomes (what you can action)

- **Agreed approval model (2-stage):** *Hiring/Line Manager* → *B2B Sponsor / Partner Relationship Manager group*.
- **Approver groups:** SailPoint approvals must use **SailPoint Work Groups**, but you can **drive membership from AD groups** (AD group ↔ SailPoint role/workgroup mapping via aggregation), so ownership and change control can stay “in AD”.
- **Who can submit the form:** still open, but direction is to **restrict form visibility to a controlled “B2B Submitters” population** (likely AD-driven), rather than exposing it to everyone who can log into SailPoint.
- **Scaling beyond Globant:** form will start with **Globant**, but design assumes a **partner dropdown** that will route to **partner-specific sponsor groups** as more partners are onboarded.
- **Delivery governance:** Sam will create the **Jira Epic + initial story structure**, then Sean/Ian will deep-dive and help with **Git/branching/promotion across SailPoint environments**.

* * *

## Summary of the call (B2B workflow approvals)

### 1) Why the call happened

- Simon/Sean have built the **B2B request form in SailPoint**.
- The missing piece is the **approval workflow** and the **operating model** for who can submit/approve, and how the approver groups are managed.

### 2) Decision: approval flow to implement

- The call converged on reusing the earlier iRequest-style approach:

    1. **Line Manager (Hiring Manager) approval** — manager of the AIB requester/submitter (capturable in SailPoint).
    2. **B2B Sponsor approval** — a **group** of AIB staff who own the partner relationship (partner mgmt / programme owner / relationship managers).
- A possible “third approver” (Identity/Security) was discussed early on, but **no decision** was made to add it now; focus is on the **two-level control** as the workable baseline.

### 3) How approvals will be implemented technically (SailPoint groups vs AD groups)

- Concern raised: SailPoint forms support approvals via **SailPoint Work Groups** (not directly “AD group approvals”).
- Resolution: you can still manage membership in **AD**, and have SailPoint **aggregate** that into the right **Work Group**:

    - Users are placed into **AD groups**.
    - SailPoint aggregation/roles map those users into **Work Groups**.
    - Those Work Groups are then used for **form approvals**.
- This matches how people already get SailPoint access (auditor/admin/etc.) today: **AD group → aggregation → SailPoint work group/roles**.

### 4) Who should be allowed to submit the form (form visibility / access control)

- This was flagged as a key control point and not fully settled.
- Options discussed:

    - **Loose control**: leave form accessible to anyone with SailPoint access and rely on approvals to reject bad requests.
    - **Preferred direction**: restrict form access to a controlled population (e.g., “**B2B Submitters**” work group), likely driven by **AD group membership**.
- Rationale: this is the **first SailPoint form use case**, so establishing a repeatable pattern for **permissioning forms per use case** matters.

### 5) Partner model and how it grows

- Current delivery scope: **B2B for Globant** (first partner).
- Forward-looking: introduce a **Partner dropdown** on the form so approvals can route to the correct **partner sponsor group** (per partner).
- Assumption: sponsors are **AIB staff** (not external).

### 6) Operational onboarding / change process for new partners

- It was implied that onboarding a new partner will require a **bundle of tasks**, likely managed under a **change record/template**, including:

    - Identity tasks (e.g., Frank/Identity Mgmt actions)
    - Update the form to add partner option(s)
    - Create/maintain **AD groups** for submitters and sponsor approvers (and their mapped SailPoint work groups)
    - Ensure approvers have the right SailPoint access to action approvals

### 7) Delivery tracking / Jira + engineering workflow

- Sam will:

    - Create the **Epic** and initial **story structure** in Jira.
    - Review with Razmi on Tuesday.
- Sean/Ian will then support:

    - **Branching/repo setup** (Git), PR workflow
    - Moving the workflow through **SailPoint environments** (Dev/Test/Prod promotion approach)

* * *

## Open questions / follow-ups captured

- **Form access control:** exact rule for who can submit (AD group? employee-type filter? grade/people-leader policy?) needs to be decided.
- **Partner sponsor definition:** confirm whether sponsor is **programme owner** vs **partner management** vs **relationship manager** per partner, and how many sponsors per partner.
- **Access for approvers:** confirm if approvers need additional SailPoint access/roles (and whether iRequest is used to grant that access).
- **New partner onboarding “template”:** agree the standard set of tasks and owners when adding a new partner (groups, dropdown update, identity steps, etc.).

* * *

## Suggested “one-liner” outcome statement (for your notes/Jira)

“Implement SailPoint B2B onboarding approvals using a 2-stage workflow (Line Manager → Partner Sponsor work group), with SailPoint work groups mapped from AD groups via aggregation; restrict form submission to a controlled submitter population and scale via partner dropdown + partner-specific sponsor groups.”