**Summary of the B2B Tasks Call**

**Key points**

- The meeting focused on reviewing the **B2B onboarding task list**, clarifying responsibilities, and resolving confusion around **SailPoint connector development, deployment tasks, and project scope**.
- Several gaps were identified in **visibility, documentation, and branching strategy**, particularly around the new Entra ID connector and custom module.
- The team agreed on a **two-phase delivery approach**: deliver B2B provisioning capability first (by end of March), then address certification/compliance functionality afterwards.
- The task list spreadsheet will be **updated by the SailPoint team** and aligned with a **Jira epic structure** to improve tracking and governance.

* * *

## 1. Review of the B2B Task List

- A shared spreadsheet was created listing tasks across:

    - **Dev/Test work**
    - **Production deployment**
    - **Documentation activities**
- Tasks are assigned to specific individuals (e.g., Simon, Jay, Sean) or teams.
- Example tasks include:

    - Building the **B2B SailPoint form**
    - Deploying the **Entra ID connector**
    - Moving components from **Dev → Pre-Prod → Prod**
- Confusion arose because some tasks were assigned to individuals who had **not been directly involved in earlier development work**.

* * *

## 2. Current Technical Implementation

The B2B solution currently consists of several components:

### SailPoint B2B Form

- Developed by **Simon Morris and Mike Chung**.
- Used to onboard external B2B users.

### Custom Module / Plugin

- Built by **Bhavana**.
- Exposes API endpoints used by the form to:

    - Invite B2B users
    - Provision identities
    - Handle lifecycle management (joiner/leaver).

### New Entra ID Connector

- Deployed in **Dev**.
- Intended to replace the existing Azure AD connector in the long term.

However, the following issues were highlighted:

- **No formal source control branch currently exists** for the development work.
- Limited visibility for some teams regarding:

    - What code changes exist
    - Who is testing
    - How changes will be promoted to higher environments.

* * *

## 3. Connector Strategy Discussion

A key discussion focused on **how the new connector should replace the existing one**.

### Current Azure AD Connector

Used mainly for:

- Access review certification processes
- Custom logic for entitlement tagging
- Identity ownership and governance rules.

### New Entra ID Connector

Initially focused on:

- **Provisioning B2B identities**
- Lifecycle automation through the SailPoint form.

### Problem

The new connector **does not yet include all governance/compliance logic** currently implemented in the existing connector.

* * *

## 4. Agreed Approach – Two Phase Delivery

### Phase 1 – B2B Enablement (March deadline)

Goal:

- Enable B2B onboarding and access using SailPoint forms and Access Packages.

Key characteristics:

- New connector used primarily for **provisioning B2B users**.
- Existing Azure connector remains active for **access reviews and certification**.
- Both connectors will temporarily run **in parallel**.

### Phase 2 – Governance Migration (Post-March)

Later work will include:

- Migrating governance logic from the old connector.
- Adding compliance and certification functionality to the new connector.
- Potentially consolidating to **one connector long-term**.

* * *

## 5. Governance and Delivery Concerns

Several project management issues were raised:

- Lack of **branching strategy and source control visibility**.
- Missing tasks related to:

    - Certification
    - Compliance logic
    - Access review behaviour.
- Limited **cross-team visibility between SailPoint and IDM teams**.
- Need for better **delivery governance and Jira tracking**.

To address this:

- A **Jira epic structure** will be created.
- Tasks from the spreadsheet will be converted into **Jira stories**.
- A **QA/review process** will be added before promotion to higher environments.

* * *

## 6. Immediate Actions

1. **Sean and Gerard**

    - Review and update the task spreadsheet.
    - Add missing technical tasks (especially certification-related).
2. **Project team**

    - Convert tasks into **Jira epics and stories**.
3. **Technical teams**

    - Create proper **branching strategy for SailPoint changes**.
    - Clarify code ownership and testing responsibilities.
4. **Next meeting**

    - Review the updated plan and task list.
    - Align with **Ian and the deployment teams**.

* * *

## 7. Additional Considerations

- A **Pinned Eligible Groups feature** (for access packages) also needs to be implemented.
- There is interest in evaluating **SailPoint Cloud Governance** capabilities in **Q2**, which could influence the future connector strategy.

* * *

✅ **Overall outcome:**  
The meeting clarified misunderstandings about responsibilities and the technical design. The team agreed to **prioritise B2B provisioning delivery by March**, while deferring connector consolidation and governance features to a later phase.