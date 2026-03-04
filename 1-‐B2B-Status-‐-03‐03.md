## Key outcomes

- **Decision captured:** The new **B2B request form will have no “who can see/request” filter** (no gating group). Anyone who already has access to SailPoint can see/request it; approvals provide the control.
- **Approval model reaffirmed:** **2-stage approval** = requester’s **line manager** → **governance group**.
- **Open risk/clarification:** Need to confirm **what SailPoint permissions/menus** expose the form, and ensure this doesn’t inadvertently expand access to “Manage Identity / View Identity” capabilities.
- **Plan tightened:** Add explicit tasks for **invitation URL validation** and **B2B lifecycle testing**, and align Dev vs Prod deployment responsibilities (with Jira as the source of truth for scheduling).

* * *

## Summary of discussion

### 1) Visibility of the B2B form (Quick Links)

- The group agreed the form should be **available without a request-visibility gate** (i.e., **no special group** controlling who can access the form).
- Important nuance: they were **not** proposing to grant new SailPoint/IIQ access widely; rather, **if you already have SailPoint access**, you can see the form.
- Action: **Add to decision log**: “No filter on who can access/request the B2B form.”

### 2) Controls are via approvals, not visibility restrictions

- The workflow control remains:

    1. **Line manager approval**
    2. **Governance group approval**
- The group acknowledged that “anyone could request” in theory, but **approvals prevent inappropriate onboarding**.

### 3) Concern: What does “making the form visible” imply in SailPoint?

- A key question was raised: If the form is on **Quick Links**, does that mean users might need/receive access to broader **SailPoint functions** (e.g., “Manage Identity”, “View Identity”, or visibility into other people’s entitlements)?
- Outcome: **Not enough data** in the meeting to answer; Simon to **verify exactly who will see the option and under what permission model/groups**.
- Action: **Clarify permission levels** required for the menu path that exposes the form.

### 4) Testing focus areas (Dev now, Prod later)

The form is “broadly working” in Dev, but the team called out specific tests/tasks:

- **Validate invitation URL behaviour** (logic that selects a partner-specific URL).
- **Validate B2B identity lifecycle** (end-to-end: request → approvals → invite → join).
- **Validate notifications & user experience** (especially since notifications behaviour differs across environments).

### 5) Invitation URL mechanics clarified

- The group aligned on the flow:

    - Form captures user details + partner selection.
    - SailPoint workflow/plugin sends the payload to **Entra** including the **invitation URL**.
    - **Entra sends the invite** using the URL provided in the payload.
- Action: Add a task line for **“Validate invitation URL per partner”** and assign appropriately (owner likely aligned to the form/workflow owner).

### 6) Task list / ownership / scheduling approach

- The spreadsheet/task list was reviewed; owners asked to provide **start/end dates**.
- **Jira is the intended system** (Sam creating tasks; Joe to apply scheduling).
- For production: tasks exist in the sheet, but **dates are dependent on Jira scheduling** once Sam/Joe complete their steps.

### 7) Access package / entitlement items

- You (Razmi) stated **access package catalog + policies work is ~90%** (tested in your environment and now testing in AIB Test), with plan to **show Frank**.
- **Change classification** still pending confirmation (with Raquel / follow-up once she’s back).
- **Ownership for ongoing maintenance** being discussed with Frank’s team; follow-up planned Friday.

### 8) Access package lifecycle decision

- A decision was captured: **no entitlement should persist beyond 180 days without re-approval** (i.e., a hard maximum renewal/approval interval).
- Action: **Add to decision log**: “Max 180 days without approval.”

### 9) PowerShell sync / entitlement surfacing to SailPoint

- There’s a dependency around **syncing groups/entitlements back into SailPoint via PowerShell** to support visibility/certification campaigns.
- Capacity constraint: **Sean (Gallagher)** focused on entitlement mapping/testing; **Mike** to take on implementation work in Dev, but SailPoint SMEs still needed to ensure it’s surfaced correctly for certification.
- Action: ensure a working session is scheduled with the right SailPoint SME(s) + Mike, and include you for alignment.

* * *

## Actions and owners (as captured / implied)

- **Add decision log entries**

    - No gating/filter on form visibility (Simon / team).
    - Access package max validity **180 days** without approval (Brian / you to record).
- **Simon**

    - Confirm **which user populations** can see the form in Quick Links and what underlying **SailPoint permissions/groups** drive this.
    - Meet with **Mike** to finalise workflow updates and confirm dates.
- **Razmi**

    - Continue **testing access package scripts** in AIB Test; walkthrough with **Frank**.
    - Contact **Maurice** re: access package/entitlement mapping for M4 (you noted this was outstanding).
- **Sean/Mike (and SailPoint SMEs)**

    - Work through **PowerShell sync/entitlement surfacing** approach (Dev then plan Prod implementation).
- **Sam/Joe**

    - Ensure the task list is fully represented in **Jira** and apply the deployment schedule (Prod dates depend on this).

* * *

## Open questions to carry forward (good for next week’s call)

1. Exactly **who can see** the new B2B form in Quick Links (standard users vs managers vs a specific role), and does it expose anything else unintentionally?
2. What are the **minimum SailPoint roles/groups** required to request via the form, and do we need a tighter “managed user” audience?
3. Confirm the **production deployment runbook** for the form/workflow/plugin changes (owners, sequencing, change record requirements).
4. Confirm the **group/entitlement matrix** for initial M4 packages (Maurice + Frank + you), and then the **number of access packages** needed for the first tranche of partners.
5. Align on how **certification campaigns** will see these entitlements once the PowerShell sync is implemented.