## Current Processes – B2B and AZZ-RBAC Access

This section describes the current-state processes for managing B2B guest identities, AZZ-RBAC group access, Entra ID integration with SailPoint, and quarterly attestation activities. The current operating model is largely manual, reliant on change requests, email-based approvals, portal administration, and PowerShell scripting.

### Current B2B User Creation Process

Today, B2B user onboarding is performed manually by the Identity Management team following submission and approval of a change request (CRQ).

The current process operates as follows:

- A change request is raised with the Identity Management team, typically based on an email or service request from the sponsoring AIB business team.
- The Identity team validates the request details, including:

    - Partner company
    - User list
    - Business justification
    - Required access
    - Access duration
- B2B guest accounts are then created in Entra ID using one of two methods:

    - **Individual onboarding** through direct invitation in the Entra admin portal
    - **Bulk onboarding** through a Microsoft Graph PowerShell script using a CSV file of external users
- Where required, the Identity team manually assigns the newly created B2B users to the relevant Azure RBAC or application groups.
- Once provisioning is complete, the Identity team communicates status back to the requester through email and/or CRQ closure notes.

This process is heavily manual, dependent on portal access and scripting, and does not provide a standardised self-service request experience for business users.

### Current B2B User Removal / Leaver Process

B2B leaver processing is also managed manually and is initiated through change requests or ad hoc communication from the sponsoring business team.

The current process operates as follows:

- The sponsoring AIB team raises a change request, or sends an email, requesting removal of access for one or more B2B users.
- The Identity Management team locates the guest accounts in Entra ID and manually:

    - Removes the users from any assigned Azure RBAC groups or application groups
    - Disables the guest accounts
    - Deletes the guest accounts following the applicable retention period
- Completion is recorded in the CRQ and, where applicable, confirmed back to the requester.

There is currently no centralised or automated lifecycle trigger from SailPoint for B2B leavers. The process is dependent on manual notification, manual administration, and Identity team intervention.

### Current AZZ-RBAC Group Access Management

Access to AZZ-RBAC groups, which are cloud-only Entra ID security groups used for Azure subscription and workload access, is also managed manually.

The current process operates as follows:

- A change request is submitted to the Identity Management team identifying:

    - The user, or group of users, requiring access
    - The target AZZ-RBAC group or groups
    - The business justification
    - The required access duration
- Following approval, the Identity team uses the Entra admin portal to manually add the user or users to the relevant AZZ-RBAC group.
- Access is granted as **PIM-eligible membership only**, requiring the user to activate the role through Privileged Identity Management (PIM) to obtain just-in-time access.
- When access is no longer required, a further change request is raised and the Identity team manually removes the user or users from the AZZ-RBAC groups.

Although this model aligns with least-privilege principles by using PIM-eligible access, the end-to-end process remains manual, time-consuming, and prone to operational error. It also lacks strong traceability between the original request, approval, and final configuration state in Entra ID.

### Current SailPoint Azure AD Connector

SailPoint IdentityIQ currently integrates with Entra ID through a legacy **Azure AD Connector**.

At present, this connector performs the following functions:

- Aggregates all Entra ID users and groups into SailPoint, providing visibility of staff identities, privileged identities, and Entra ID group objects
- Aggregates selected Defender-related AZZ-RBAC Entra ID cloud-only groups into SailPoint
- Supports an existing implementation in which these groups are configured for **direct membership only**; PIM is not currently used for these groups in the existing Defender use case
- Executes a PowerShell script during aggregation to query Entra ID and import:

    - Entra ID built-in roles, such as Global Administrator and Security Administrator, into SailPoint as entitlements
    - Microsoft 365 compliance and administrative roles, including Purview, Defender, Exchange, and other M365 roles, into SailPoint as role groups

This implementation was introduced before SailPoint provided native support for aggregating Entra ID built-in roles through the connector itself. As a result, the current model depends on a combination of standard connector functionality and custom PowerShell scripting to construct the required entitlement data in SailPoint.

Provisioning of Entra ID built-in roles and Microsoft 365 administrative roles through the **Privileged User Request (PUR)** form is also currently a manual process, executed by the Identity Management team through Remedy work items after approval.

### Current Quarterly Attestation / Access Review Process

Quarterly attestation of Azure RBAC group access is currently performed outside SailPoint through a manual review process.

The current process operates as follows:

- AZZ-RBAC group membership, including eligible PIM memberships, is exported from Entra ID using a Microsoft Graph script into a spreadsheet
- Users are grouped by line manager or business owner
- The spreadsheet is circulated to each reviewer by email
- Reviewers manually assess each user’s access and either:

    - Reply by email, or
    - Annotate the spreadsheet to confirm whether access should be retained or removed
- The Identity Management team collates all responses, raises the required change requests, and manually removes access in Entra ID based on the review outcomes
- Evidence of completion, review status, and audit history is maintained in SharePoint

This process is operationally intensive and relies on spreadsheets, email exchanges, and manual remediation activity. Further detail on the current approach is documented in the AIB internal wiki under: **Azure Cloud SOP – Infrastructure – Manual Attestation**.