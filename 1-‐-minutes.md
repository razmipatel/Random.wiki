**Summary of the B2B Progress Call**

**Key points**

- The project is slightly **behind schedule due to resource conflicts and competing priorities**.
- The **B2B SailPoint form approval workflow is considered complete in Dev**, with minor tweaks potentially needed in pre-prod.
- There is an **open architectural decision around lifecycle end-date handling and deprovisioning of B2B users**.
- **Lifecycle testing is not yet complete** and needs validation of how Entra ID behaves when the end date is reached.
- Several **decisions and technical clarifications will be logged for Brian to review** when he returns.
- Razmi will **document the current state of the solution before finishing on the project**, but delivery ownership will need to transition.

* * *

# 1. Project Status and Resourcing

- The team is experiencing **competing priorities**, particularly around:

    - Entitlement mapping
    - End-to-end testing
- Key resources (e.g., Mikael, Sean, Simon) are involved in multiple tasks, creating delays.
- Expectation that **the bottleneck may ease by the end of next week**.
- Brian is currently unavailable and **major decisions will be deferred until he returns**.
- Razmi is scheduled to **finish involvement next Tuesday**, though he may still assist informally through Cloud Foundations.

* * *

# 2. B2B SailPoint Form and Approval Workflow

**Status:** Marked **100% complete in Dev**

Workflow currently implemented:

1. User submits **B2B access request form in SailPoint**
2. **First-level approval:**

    - Based on the **manager entered in the form**
3. **Second-level approval:**

    - Governance group (“Owner Approvers”) via SailPoint workgroup
4. Access provisioning proceeds after approvals.

Discussion point:

- Whether the **manager field should be restricted to a dropdown or AD-derived list**.
- Current decision:

    - **Do not implement dropdown restriction for now** to avoid complexity and additional development work.
    - May be revisited later if governance requires it.

Darren will **document the rationale in an email for the decision log**.

* * *

# 3. B2B Lifecycle Management (Key Technical Issue)

### Original requirement

The design expected that:

- The **B2B request form includes an end date**
- That end date would trigger:

    - **Deprovisioning of the Entra ID guest account**
    - Cleanup of the **SailPoint identity cube**

### Current reality

The SailPoint lifecycle accelerator pack cannot be used for this scenario.

Implications:

- A **custom SailPoint task or workflow** would need to be developed to:

    - Identify B2B users with expired end dates
    - Trigger deprovisioning actions.

This requires:

- Development effort
- Budget confirmation.

Mike will need to **estimate the effort once requirements are clarified**.

* * *

# 4. Existing Behaviour (Important Discovery)

The team realised there is already **partial lifecycle enforcement via Entra ID**:

Current flow:

1. B2B invitation includes **an end date**
2. On the end date:

    - **Entra ID disables the guest account**
3. The account then remains **disabled**.

Open questions:

- Does Entra automatically **delete the account after 30 days**, or does it simply stay disabled?
- If deleted, **SailPoint aggregation might automatically remove the identity cube**.

This behaviour needs to be **tested and confirmed**.

* * *

# 5. Lifecycle Testing Plan

Testing will validate:

1. Create a **test B2B user**
2. Set:

    - Start date = today
    - End date = tomorrow
3. Validate:

    - User receives invitation
    - User can log in initially
4. On the end date:

    - Confirm **user account becomes disabled**
5. Investigate:

    - Whether it is **deleted automatically later**
    - Whether SailPoint **cleans up the identity cube via aggregation**

If Entra deletion + SailPoint aggregation works:

- It may satisfy **most audit requirements without additional SailPoint development**.

* * *

# 6. Email Notifications

- Email notification mechanism exists but currently:

    - Only logs attempts to send notifications.
- Full validation of notification content will occur in **pre-production**.

* * *

# 7. Completion Metrics (Current View)

| Task | Status |
| --- | --- |
| B2B request form workflow | ~100% (Dev complete) |
| Lifecycle validation | ~75% |
| End-date lifecycle automation | Decision pending |
| Email notification validation | Pre-prod task |

* * *

# 8. Governance and Decision Log

A **decision log is being created** to capture design decisions for Brian’s review when he returns.

Key items to confirm:

1. Manager approval method (free-text vs controlled list)
2. Whether **custom SailPoint lifecycle automation** must be implemented
3. Budget implications for additional SailPoint development.

* * *

# 9. Handover and Documentation

Razmi will:

- **Document the current architecture and implementation status**
- Capture **open questions and design gaps**
- Provide inputs to the **HLD and LLD**

However:

- Final delivery and remaining implementation will **require reassignment of ownership**.

* * *

✅ **Overall interpretation**

The project is **functionally progressing**, but three risks remain:

1. **Lifecycle management ambiguity** between SailPoint and Entra ID.
2. **Resource constraints and competing priorities** delaying testing.
3. **Pending governance decisions** affecting design completeness.