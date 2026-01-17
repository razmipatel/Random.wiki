### Call Summary – SailPoint Forms for B2B Guest User Management

**Purpose of the call**

- Align on designing a **SailPoint-native process (using Forms, not iRequest)** to onboard and manage **Entra ID (Azure AD) B2B guest users** for third-party partners.

* * *

### Key Context

- AIB currently allows **B2B access** for one external partner (Globant) and expects more partners in future.
- B2B access is needed to support:

    - Development partners using **their own devices**
    - Potential future SaaS access scenarios
- There is a clear requirement to:

    - **Avoid iRequest** due to backlog and complexity
    - **Use SailPoint out-of-the-box capabilities** to remain supportable and standardised

* * *

### Agreed Direction

- Use **SailPoint Forms** as the user-facing interface instead of iRequest.
- Leverage existing **SailPoint B2B (guest) invite functionality** via Entra ID / Microsoft Graph.
- SailPoint will:

    - Create an **Identity Cube**
    - Trigger the **Entra ID B2B invite**
    - Associate the Identity Cube with the Entra guest object for lifecycle management (groups, disable, delete)

* * *

### High-Level Flow (Target State)

1. **Manager submits SailPoint Form**

    - Inputs required guest details (email, organisation, end date, etc.)
2. **Approval workflow**

    - Approvers based on partner organisation
    - Likely two levels:

        - Relationship owner
        - Application / platform owner
3. **Provisioning**

    - SailPoint invokes B2B invite via Graph API
    - Guest user created in Entra ID
    - Identity Cube created and linked
4. **Entitlements**

    - Guest added to a **base B2B group** (partner-specific)
5. **Notification**

    - Invitation email sent to guest user

* * *

### Requirements & Design Notes

- **End date is mandatory**

    - Driven by Statement of Work (SoW) requirements
    - Supports lifecycle and offboarding
- **Organisation dropdown**

    - Determines approvers and base group assignment
- **Approval and audit requirements**

    - Inputs from Sean O’Higgins and Simon Toland
- Existing **HLD is approved**

    - LLD will be updated to reflect **Forms-based approach** (no iRequest)
- A **KTSL mock-up** exists and can be used as a starting point for the Form design

* * *

### Technical Readiness

- **Dev SailPoint tenant already configured**

    - Entra ID connector is set up and tested
- Two connectors exist:

    - **Azure AD** (legacy)
    - **Entra ID** (new, preferred – name to be confirmed in UI)
- Simon to share:

    - HLD
    - Requirements deck
    - Mock-up PowerPoint
    - Relevant documentation

* * *

### Next Steps

- Simon to share documentation and artefacts post-call
- Simon (Echo team) to:

    - Start building the **SailPoint Form**
    - Align form steps with existing B2B plugin activities
- Ongoing collaboration with:

    - Sean / Jay (compliance & audit alignment)
    - Identity team for workflow and approval validation

* * *

### Overall Outcome

- Clear agreement to move forward with a **clean, standardised, SailPoint-native B2B onboarding solution**, avoiding custom integrations and iRequest, while meeting compliance, audit, and lifecycle management requirements.