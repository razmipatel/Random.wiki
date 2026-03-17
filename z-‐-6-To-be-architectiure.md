## To-Be Architecture – Solution Overview

The target-state solution introduces an integrated model between **SailPoint IdentityIQ** and **Microsoft Entra ID / Entra ID Governance** to provide a secure, automated, and auditable approach for managing **B2B guest identities** and **Azure RBAC access**.

A custom module developed by **SailPoint Professional Services** provides the additional functionality required to support this integration. The module enables SailPoint to orchestrate the creation, update, and removal of external B2B identities in Entra ID through controlled workflows initiated from SailPoint. This allows AIB to manage the guest identity lifecycle from a central governance platform while also supporting integration use cases that are not fully addressed through the standard out-of-the-box Entra ID connector.

At a high level, the custom module is capable of supporting:

- B2B guest user onboarding in Entra ID
- Updates to B2B user attributes and account details
- B2B user deprovisioning and removal processes
- Invocation of custom REST API services from SailPoint IdentityIQ
- Execution of custom rules and automation to support Entra ID operations
- Management of Entra ID group membership use cases where required
- Support for **PIM-enabled eligible group assignment and removal**
- Integration support for **Access Package-related governance processes** in Entra ID Governance

The module supports additional capabilities beyond the scope of this design; however, those capabilities are intended for other project deliveries. For the purposes of this design, the scope is limited to:

- **B2B user lifecycle management**
- **Governance and aggregation of Access Packages**
- **PIM-eligible Azure RBAC group access management**
- **Associated attestation and compliance processes**

* * *

## Access Packages

**Microsoft Entra ID Entitlement Management** uses **Access Packages** to provide a controlled, request-based method for granting access to defined resources. In this design, each Access Package will contain one or more **AZZ-RBAC Entra ID security groups** that are already used to control Azure RBAC access within the Enterprise Landing Zone.

The key control principle is that the Access Package grants the requester **PIM-eligible membership** in the target group or groups rather than permanent standing access. Once an assignment has been approved and provisioned, the user must still perform a separate **PIM activation** to obtain privileged access. This ensures that eligibility and elevation remain distinct controls:

- **Access Package assignment** determines who is permitted to be eligible for access
- **PIM activation** determines when that user can activate the privilege, typically subject to time limits, MFA, justification, and approval as defined by PIM policy

Access Packages are governed through **assignment policies**, which define:

- Who may request access
- What information must be provided as part of the request
- The approval workflow
- Assignment duration and expiry controls
- Whether the package is available to internal users, external users, or both

For **internal users**, policies typically allow requests from defined internal populations and route approvals through line manager and/or workload owner approval stages. More sensitive packages, such as production or higher-privilege access sets, may require multi-stage approval.

For **external B2B users**, policies are scoped through **Connected Organisations** in Entra ID Governance. This allows AIB to publish specific Access Packages only to approved partner organisations and apply stricter controls, such as:

- Sponsor-based accountability
- Shorter assignment durations
- Additional approval stages
- More restrictive request eligibility

The approval workflow acts as the primary front-door governance control. Users submit requests through **My Access**, including business justification and any required contextual information. Designated approvers validate the request, and only after approval does Entitlement Management assign the user as **eligible** in the target AZZ-RBAC group.

For external users, the same model applies, but requests are constrained to members of the relevant **Connected Organisation** and will typically include a partner sponsor or AIB relationship manager approval stage before the workload owner approval. Additional security approval may also be required for highly privileged access.

This model preserves a clear separation between:

- the **entitlement decision** — who may be eligible for access, and
- the **operational elevation decision** — when that eligible user becomes active through PIM

As a result, the design provides a consistent, auditable, and policy-driven access request model for both internal and B2B users.

* * *

## SailPoint Connector

In the target state, SailPoint will use the new **Entra ID Connector** as the primary integration point for Entra ID users, groups, Access Packages, and built-in roles, using standard out-of-the-box capabilities wherever possible. Custom PowerShell integrations will remain only for those capabilities not yet supported by the standard connector.

### Target connector model

- The legacy **Azure AD Connector** will be decommissioned
- It will be replaced by a new **Entra ID Connector** instance configured against the same Entra tenant
- The Entra ID Connector will:

    - Aggregate all Entra ID users
    - Aggregate Entra ID groups, including **AZZ-RBAC cloud-only groups** used for ELZ access
    - Aggregate **Entra ID Access Packages**
    - Use native connector support for **Entra built-in role aggregation**, allowing Entra tenant roles to appear in SailPoint as entitlements without reliance on the current PowerShell role import process

### Use of PowerShell in the target state

A SailPoint-triggered PowerShell integration will remain in place for scenarios that are not yet supported natively by the Entra ID Connector, specifically:

- **Aggregation of Microsoft 365 compliance and administrative role groups**, including Purview, Defender, Exchange, and related Microsoft 365 roles
- **Add and remove operations for PIM-eligible membership** in Entra ID groups, including AZZ-RBAC groups

Current connector capability does not support direct management of **PIM-eligible group assignments**. For this reason, PowerShell will continue to be used to invoke the necessary Entra ID / PIM APIs and then update SailPoint with the resulting state.

### Platform interaction model

From a platform perspective:

- All standard read and write operations supported by the Entra ID Connector will use **Microsoft Graph API** through the connector
- Only those operations not currently supported out-of-the-box will use **SailPoint-initiated PowerShell scripts**

This approach reduces customisation, improves maintainability, and limits PowerShell dependency to clearly defined exception scenarios.

* * *

## Request and Lifecycle Automation

The target-state solution replaces the current manual operating model with standardised and automated workflows across B2B identity lifecycle management, Azure RBAC access management, and attestation.

### B2B user lifecycle

The current manual B2B onboarding and leaver processes will be replaced by a new **SailPoint QuickLinks B2B form**, integrated with the SailPoint custom API module. This will orchestrate the required approvals and automate the creation, update, and removal of B2B guest identities in Entra ID.

### AZZ-RBAC access requests

For request-based access to Azure RBAC groups:

- **Non-privileged and governed requestable access** will be delivered through **Entra ID Access Packages**
- Access Packages will assign **PIM-eligible membership** to AZZ-RBAC groups following policy-based approval workflows
- This provides a standard self-service access request model for both internal and B2B users

### Privileged access requests

Where access falls under the privileged access model, the updated **Privileged User Request (PUR)** / **iRequest** process will be used to drive automated provisioning of **PIM-eligible AZZ-RBAC access** through the SailPoint custom API.

### Attestation and compliance

The current manual, spreadsheet-based quarterly review process will be replaced by **SailPoint attestation campaigns** covering:

- B2B identities
- Entra ID Access Packages
- AZZ-RBAC groups
- Entra built-in roles
- Microsoft 365 role groups

This will provide a centralised governance model for certification, evidence, and audit history, replacing fragmented manual review processes carried out through spreadsheets, email, and SharePoint.