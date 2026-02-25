### Key takeaways

- The team aligned that **B2B onboarding/lifecycle stays SailPoint-driven** via a **SailPoint request form** (not Entra “self-request”), to keep **controls, approvals, audit, and ownership** centralized.
- The **SailPoint workflow + plug-in** creates the B2B user in Entra and assigns access (groups/roles), but it needs **enhancements**: **2-stage approvals**, **end-date logic (max 6 months)**, and an **“extend”** capability.
- A major blocker in Dev/Test: **email notifications are switched off**, so approvals must currently be tested via **manual approval inside SailPoint**.
- A decision point emerged: **approver group management** should be clarified—SailPoint groups vs AD groups—with an action for Simon/Razmi to investigate process/governance.

* * *

## What was discussed

### 1) End-to-end “inside AIB” B2B form flow (target process)

- An AIB internal requester completes the **SailPoint B2B form**.
- Details are verified, then workflow triggers:

    1. **Line manager approval** (as specified in the form).
    2. **Governance group approval** (any one member can approve).
- After approvals, the workflow invokes the **plug-in**:

    - Creates the external identity (IdentityCube logic referenced),
    - Connects to Entra,
    - Initiates the **B2B invitation**,
    - On acceptance, status/attributes flow back so SailPoint reflects the user has access.

### 2) Separate “outside” flow exists in Entra, but the team prefers one controlled route

- There’s an alternative pattern where external users request access directly in **Entra**, with Entra-native approvals.
- The group leaned toward **not supporting multiple parallel onboarding paths**.
- Decision stated: **SailPoint remains the single entry point** for B2B onboarding and lifecycle (control/audit reasons).

### 3) Lifecycle rules: start/end dates, max duration, and extension

- Agreement: the SailPoint form should create B2B users with a **maximum duration of 6 months** initially.
- Important nuance: **not always 6 months**—requesters must be able to set shorter periods (e.g., 1 week).
- Needed enhancements:

    - Enforce **max end date = 6 months**
    - Add an **Extend** operation (e.g., at month 5, extend the end date)
    - Confirm **offboarding behavior** when end date hits (disable/remove downstream access). Assumption: SailPoint IdentityCube is the source of truth and should drive downstream disablement—but **must be tested**.

### 4) Approvals: handling “requester = manager” and governance safeguards

- There was discussion about whether the **line manager approval** should auto-approve if the line manager is also the requester (common for relationship managers).
- They did **not** lock this in; expectation is to test SailPoint’s native logic and rely on the **governance approval** as the security backstop.

### 5) Notifications and how approvals will work in practice

- In the current environment, **notifications are disabled**, which makes it harder to validate the approval flow.
- They need to confirm:

    - Where approvers go in SailPoint to approve manually today (Approvals queue/navigation),
    - Longer-term: whether approval emails will be branded and deep-link directly to the approval action vs requiring users to log in and navigate.

### 6) SailPoint access model for requesters/approvers

- “Normal users don’t sign into SailPoint” was raised.
- Proposed approach:

    - Create an **AD group** (or equivalent) to grant basic SailPoint portal access to a limited set of requesters/testers initially.
    - Roll out in phases (Dev/Pre-Prod/Prod), starting small, then widening access if needed.

### 7) Governance/operations question: SailPoint groups vs AD groups for approvers

- A key debate:

    - Approver membership as a **SailPoint group** (needed for workflow notifications/approvals, according to the team),
    - But operationally, AIB already has a mature **iRequest process for AD group membership changes**.
- Concern: if approvers must be maintained in SailPoint groups, **what’s the change process**? Who owns it? How is it audited?
- Action: Simon to **note and investigate**; Razmi to look into it and come back with options/process.

* * *

## Decisions / alignments captured

- **Single controlled onboarding route:** SailPoint form remains the authoritative entry point for B2B onboarding and lifecycle.
- **Two-stage approvals:** line manager + governance group approval required (workflow updated accordingly).
- **Six-month maximum** duration policy, but requesters can set shorter end dates.
- **Need to add “extend”** capability in the unified script/workflow.

* * *

## Actions and next steps

1. **Workflow update/testing**

    - Razmi has copied the existing workflow and **added the two approval steps**; will paste into the environment for testing (rollback possible).
    - Test plan:

        - Run **delete** first to ensure nothing broke.
        - Run **create/invite** flow to validate two-step approvals.
2. **Approval mechanics (while notifications are off)**

    - Razmi to talk to **Sean** to confirm **how approvers locate and action approvals** inside SailPoint without email prompts.
3. **Lifecycle testing**

    - Validate what happens at end date:

        - SailPoint status changes
        - Entra user state/access changes
        - Downstream deprovision behavior
4. **Approvals working session**

    - Keep the scheduled call with **Ian, Sean O’Higgins, and Jay** to review/close requirements and capture feedback.
5. **Operational readiness / future scale**

    - Consider a more formal conversation with **Frank (+ Shea)** on who will own ongoing partner onboarding (catalog/access package creation, scripts reuse).
    - Razmi is building reusable scripts (catalog, resources, access packages) intended for handover/testing by Frank.

* * *

## Open questions / risks

- **Group ownership model:** If approvals require SailPoint groups, what’s the formal change request path and owner?
- **Notification strategy:** When enabled, will approvers get deep links and a clean approval experience?
- **Dual-path risk:** Ensure Entra-native request paths don’t become an uncontrolled alternative that bypasses SailPoint governance.
- **End-date enforcement & extension logic:** Where is authoritative enforcement implemented (SailPoint workflow vs Entra rules), and how is “max 6 months” guaranteed?