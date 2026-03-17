To-Be Architecture
Solution Overview

 
SailPoint Professional Services has developed a custom module to support the integration between SailPoint IIQ and Microsoft Entra ID. The module provides the functionality required to create, update and remove external B2B identities in Entra ID through controlled workflows initiated from SailPoint, allowing AIB to manage the guest user lifecycle from a central governance platform. It also enables governed integration points for managing Entra ID access-related processes that are not fully addressed through the standard out-of-the-box connector.

At a high level, the module is capable of supporting:
•	B2B guest user onboarding in Entra ID
•	Updates to B2B user attributes and account details
•	B2B user deprovisioning and removal processes
•	Invocation of custom REST API services from SailPoint IIQ
•	Execution of custom rules and automation to support Entra ID operations
•	Management of Entra ID group membership use cases where required
•	Support for PIM-enabled group eligibility assignment and removal workflows
•	Integration support for Access Package-related governance processes in Entra ID Governance
The module supports additional functionality beyond the scope of this design; however, those capabilities are intended for other project deliveries. For the purposes of this design, the focus is limited to B2B user lifecycle management. 

Access Packages 

Entra ID Entitlement Management uses Access Packages to provide a controlled, request-based way for users to gain access to defined resources. In this design, each Access Package contains one or more AZZ-RBAC Entra ID security groups that are already used for Azure RBAC. The key principle is that the package grants users PIM-eligible membership in those groups rather than permanent privilege: once an assignment is approved and provisioned, the user can only exercise privileged access by performing a separate PIM activation (time-bound, with MFA/justification/approval as required by PIM).
Access Packages are governed by assignment policies that define who can request, what information must be provided (e.g., justification and business context), and the approval workflow. For internal users, a typical policy allows requests from defined internal populations and routes approvals through manager and/or resource owner stages, with stricter multi-stage approvals for production or Tier-0 packages. For external users, policies are scoped to Connected Organisations, which represent trusted partner organisations in Entitlement Management; this allows you to publish specific packages to specific partners and apply tighter controls (e.g., sponsor-based accountability, shorter eligibility windows, and stricter approval routing).
The approval (“reviewer”) workflow is therefore the front-door governance control: requestors submit via My Access with justification, designated approvers validate and only after approval—Entitlement Management assigns the user as eligible in the target AZZ-RBAC group. External requests follow the same pattern but are constrained to users from the relevant Connected Organisation and typically include a sponsor/owner approval step before the resource owner (and optional security approver for high privilege). This keeps the entitlement decision (who may be eligible) separate from the operational elevation decision (when they become active via PIM), while maintaining consistent, auditable workflows for both internal and B2B access.
 
SailPoint Connector
In the target state, SailPoint will use the Entra ID Connector as the single integration point for Entra ID user, group, access package and built-in roles using out of the box capabilities. Custom PowerShell scripts will be used for capabilities not yet supported by the standard connector.
•	The legacy “Azure AD Connector” will be decommissioned and replaced with a new “Entra ID Connector” instance configured against the same Entra tenant.
•	The Entra ID connector will: 
o	Aggregate all Entra users, groups and access packages including AZZ-RBAC cloud-only groups used for ELZ access.
o	Use the connector’s native support for Entra built-in role aggregation so that Entra tenant roles appear as entitlements in SailPoint without relying on the existing PowerShell role import script.
•	A PowerShell integration will remain in place, triggered from SailPoint, for the following scenarios: 
o	Aggregation of M365 compliance roles and admin role groups (Purview, Defender, Exchange and related roles), which are still not natively discoverable via the connector.
o	Add/remove PIM-eligible membership of Entra ID groups (AZZ-RBAC groups). Current SailPoint connector functionality does not support managing PIM-eligible group assignments directly, so PowerShell is used to call the appropriate Entra / PIM APIs and then update SailPoint with the resulting state.
From a platform perspective:
•	All standard read/write operations that are supported by the Entra ID connector (user, groups, access packages, built-in role assignments) will use Microsoft Graph API via the connector.
•	Only those operations that are not yet supported out-of-the-box (M365 role aggregation and PIM group eligibility) will use the SailPoint-initiated PowerShell scripts
Request and Lifecycle Automation:
•	B2B user creation and removal processes will be replaced by the new SailPoint QuickLinks B2B form integrated with the SailPoint custom API, which will orchestrate approvals and automate B2B life-cycle management in Entra ID.
•	Non-privileged AZZ-RBAC group updates will be replaced by the use of Entra ID Access Packages driving automated PIM-eligible AZZ-RBAC access with workflow approvals.
•	Privileged AZZ-RBAC group updates will be replaced by the updated Privileged User Request (PUR) iRequest form driving automated PIM-eligible AZZ-RBAC access via SailPoint custom API provisioning.
•	Quarterly manual spreadsheet-based reviews will be replaced by SailPoint attestation campaigns for B2B identities, Access Packages, AZZ-RBAC groups, Entra built-in roles and M365 role groups, providing centralised evidence and audit.
