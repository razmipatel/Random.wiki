**Summary of the Delivery Call**

**Key points (quick overview):**

- Razmi will produce the **High-Level Design (HLD)** and **Low-Level Design (LLD)** for the solution.
- The design focuses mainly on **Entra ID access packages and B2B access**, while **SailPoint components are being developed by Simon**.
- Documentation will primarily show the **end-to-end process flow between SailPoint and Entra ID** rather than creating a completely separate SailPoint design.
- A shared **document repository and templates for HLD/LLD** will be created for storing the deliverables.
- Razmi will **roll off the project next Tuesday**, so the focus is on completing the core design documentation before then.

* * *

# Delivery Call – Detailed Summary

## 1. Documentation Scope

The discussion focused on clarifying **which documents need to be produced and how the solution should be documented**.

- Razmi will create the **High-Level Design (HLD)** and **Low-Level Design (LLD)**.
- These documents will cover:

    - **Entra ID accounts and groups**
    - **Azure RBAC groups used for access control**
    - **Entra ID Access Packages**
    - **B2B user onboarding and access flow**
- The documentation should explain **how the solution works end-to-end**, particularly how identities and access move between SailPoint and Entra ID.

## 2. SailPoint vs Entra ID Documentation

There was discussion about whether **SailPoint components should be documented separately**.

Conclusion:

- SailPoint already exists in AIB and is not a new platform.
- The current project **adds new capabilities (forms and B2B onboarding)** rather than introducing SailPoint itself.
- Therefore:

    - The **primary design document will describe the overall flow**.
    - Any deeper SailPoint-specific design may be handled later or by the SailPoint team.

### Solution Components Discussed

The architecture includes:

- **SailPoint**

    - Identity cube creation
    - New SailPoint form replacing the previous iRequest form
    - B2B user onboarding workflow
- **Microsoft Entra ID**

    - B2B guest identities
    - RBAC groups controlling Azure access
    - **Access Packages** for controlled entitlement management

Two main processes exist:

1. **SailPoint-driven B2B onboarding**

    - Form submission
    - Identity cube creation
    - Invitation to Entra ID
    - Access assignment
2. **Access Package request flow**

    - Request-based access to AZZ-RBAC groups
    - Managed through Entra ID Governance

## 3. Documentation Structure

A shared location will be created with two main areas:

**Delivery framework documents**

- High-Level Design (HLD)
- Low-Level Design (LLD)

**Supporting documentation**

- Additional technical notes
- Supporting design details
- Process documentation

Razmi will also include the **Access Package Runbook**, which explains how the identity management team operates the scripts used to manage access packages.

## 4. Testing and Deployment Phases

The team discussed upcoming implementation steps.

Current phase:

- Development and documentation

Next phases:

1. **Pre-Production Deployment**

    - Full process testing
    - Validation of the end-to-end workflow
2. **Testing and QA**

    - Formal test plan
    - Process validation
3. **Production Release**

A formal **QA or testing plan will likely be required later**, but it is **not an immediate deliverable**.

## 5. Resource and Timeline Considerations

Razmi confirmed that:

- He will **roll off the project next Tuesday** and move to another Cloud Foundations engagement.
- The goal is to complete **around 90% of the HLD before leaving**.
- Remaining refinements may be handled by others after his departure.
- Razmi will still be available for **questions or clarifications**.

## 6. Administrative Notes

- A shared document space and templates will be created and shared.
- Tuesday is **St. Patrick’s Day (Irish public holiday)**, which may affect availability for Ireland-based team members.
- Razmi plans to **work that day to complete documentation** before transitioning to the new project.

* * *

✅ **Overall outcome of the call:**  
Agreement on the **documentation approach, scope, and structure**, with Razmi focusing on producing the **HLD/LLD covering the end-to-end identity flow between SailPoint and Entra ID**, while SailPoint-specific details may be expanded later if required.