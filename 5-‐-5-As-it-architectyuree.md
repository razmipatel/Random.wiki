Current Processes – B2B and AZZ-RBAC Access
Current B2B User Creation Process
Today, B2B user onboarding is performed manually by the Identity Management team after a change request (CRQ) has been raised and approved.
1.	A change request is submitted to the Identity Management team, typically based on an email or service request from the sponsoring AIB team.
2.	The Identity team validates the request details (partner company, user list, business justification, required access, duration).
3.	B2B guest accounts are created in Entra ID using one of two approaches:
o	One-off invites created directly in the Entra portal for individual users, or
o	Mass invites using a Microsoft Graph PowerShell script against a CSV list of external users.
4.	Where required, the Identity team manually assigns the initial Azure RBAC or application groups to the new B2B users.
5.	Status of completion is communicated back to the requester by email and/or CRQ closure notes.
This process is heavily manual, dependent on scripts and portal access by the Identity team, and does not provide a standardised self-service request experience for business users.
Current B2B User Removal / Leaver Process
B2B leaver processing is also manual and initiated via change requests or ad-hoc communication:
1.	The sponsoring AIB team raises a change request (or sends an email) requesting removal of B2B access for one or more external users.
2.	The Identity team locates the guest accounts in Entra ID and manually:
o	Removes the users from any assigned Azure RBAC or application groups.
o	Disables and subsequently deletes the B2B guest accounts after a defined retention period.
3.	Completion is recorded in the CRQ and, where applicable, confirmed back to the requester.
There is no centralised, automated life-cycle trigger from SailPoint for B2B leavers; the process relies on manual CRQs and Identity team intervention.
Current AZZ-RBAC Group Access Management
Access to AZZ-RBAC groups (cloud-only Azure RBAC groups used for subscription and workload access) is also managed manually:
1.	A change request is submitted to the Identity Management team, identifying:
o	The user or group of users.
o	The target AZZ-RBAC group(s).
o	The access justification and required duration.
2.	After approvals, the Identity team uses the Entra portal to manually add the user(s) to the appropriate AZZ-RBAC group(s).
3.	Users are granted PIM-eligible access only; they must activate the role via PIM to obtain just-in-time access.
4.	When access is no longer required, a further change request is raised and the Identity team manually removes the user(s) from the AZZ-RBAC group(s).
The process is consistent with least-privilege (PIM-eligible access only) but is time-consuming, error-prone and lacks full end-to-end traceability between the original request and the Entra configuration.
Current SailPoint Azure AD Connector
SailPoint IdentityIQ currently integrates with Entra ID using a legacy “Azure AD Connector”. This connector:
•	Aggregates all Entra users and groups into SailPoint, providing visibility of staff and privileged user and Entra ID groups.
•	Is used to pull Defender AZZ-RBAC Entra ID cloud-only groups into SailPoint. These groups are currently configured for direct membership only; PIM is not used for these groups in the existing implementation.
•	Executes a PowerShell script as part of its aggregation process to query Entra ID and: 
o	Import all Entra ID built-in roles (e.g. Global Administrator, Security Administrator, etc.) into SailPoint as entitlements.
o	Import Microsoft 365 compliance and admin roles (Purview, Defender, Exchange and other M365 roles) into SailPoint as role groups.
This pattern was implemented before SailPoint provided out-of-the-box support for aggregating Entra ID built-in roles through the connector itself. As a result, the bank relies on a mixture of standard connector behaviour and custom PowerShell to build the entitlements in SailPoint.
Provisioning of Entra ID built-in roles and Microsoft 365 administrative roles via the Privileged User Request (PUR) form is currently a manual process executed by the Identity Management Team through Remedy work items following approval workflows.
Current Quarterly Attestation / Access Review Process
Quarterly access reviews for Azure RBAC group access are currently carried out outside SailPoint:
1.	AZZ-RBAC group membership including eligible memberships is exported from Entra ID using a MS Graph script into a spreadsheet.
2.	Users are grouped by Line Manager or business owner, and the spreadsheet is emailed to each reviewer.
3.	Line Managers manually review each user’s access and reply (or annotate the spreadsheet) to confirm whether access should be retained or removed.
4.	The Identity team collates responses, raises the required change request and manually removes access in Entra ID based on the reviewed spreadsheets.
5.	Tracking of completion, evidence and audit history is maintained in SharePoint.
Further details of the existing manual attestation process are documented in the AIB internal wiki: [Azure Cloud SOP - Infrastructure - Manual Attestation](https://github.com/spaces/CLF/pages/765102720/Azure+Cloud+SOP+-+Infrastructure+-+Manual+Attestation)Current Processes – B2B and AZZ-RBAC Access
Current B2B User Creation Process
Today, B2B user onboarding is performed manually by the Identity Management team after a change request (CRQ) has been raised and approved.
1.	A change request is submitted to the Identity Management team, typically based on an email or service request from the sponsoring AIB team.
2.	The Identity team validates the request details (partner company, user list, business justification, required access, duration).
3.	B2B guest accounts are created in Entra ID using one of two approaches:
o	One-off invites created directly in the Entra portal for individual users, or
o	Mass invites using a Microsoft Graph PowerShell script against a CSV list of external users.
4.	Where required, the Identity team manually assigns the initial Azure RBAC or application groups to the new B2B users.
5.	Status of completion is communicated back to the requester by email and/or CRQ closure notes.
This process is heavily manual, dependent on scripts and portal access by the Identity team, and does not provide a standardised self-service request experience for business users.
Current B2B User Removal / Leaver Process
B2B leaver processing is also manual and initiated via change requests or ad-hoc communication:
1.	The sponsoring AIB team raises a change request (or sends an email) requesting removal of B2B access for one or more external users.
2.	The Identity team locates the guest accounts in Entra ID and manually:
o	Removes the users from any assigned Azure RBAC or application groups.
o	Disables and subsequently deletes the B2B guest accounts after a defined retention period.
3.	Completion is recorded in the CRQ and, where applicable, confirmed back to the requester.
There is no centralised, automated life-cycle trigger from SailPoint for B2B leavers; the process relies on manual CRQs and Identity team intervention.
Current AZZ-RBAC Group Access Management
Access to AZZ-RBAC groups (cloud-only Azure RBAC groups used for subscription and workload access) is also managed manually:
1.	A change request is submitted to the Identity Management team, identifying:
o	The user or group of users.
o	The target AZZ-RBAC group(s).
o	The access justification and required duration.
2.	After approvals, the Identity team uses the Entra portal to manually add the user(s) to the appropriate AZZ-RBAC group(s).
3.	Users are granted PIM-eligible access only; they must activate the role via PIM to obtain just-in-time access.
4.	When access is no longer required, a further change request is raised and the Identity team manually removes the user(s) from the AZZ-RBAC group(s).
The process is consistent with least-privilege (PIM-eligible access only) but is time-consuming, error-prone and lacks full end-to-end traceability between the original request and the Entra configuration.
Current SailPoint Azure AD Connector
SailPoint IdentityIQ currently integrates with Entra ID using a legacy “Azure AD Connector”. This connector:
•	Aggregates all Entra users and groups into SailPoint, providing visibility of staff and privileged user and Entra ID groups.
•	Is used to pull Defender AZZ-RBAC Entra ID cloud-only groups into SailPoint. These groups are currently configured for direct membership only; PIM is not used for these groups in the existing implementation.
•	Executes a PowerShell script as part of its aggregation process to query Entra ID and: 
o	Import all Entra ID built-in roles (e.g. Global Administrator, Security Administrator, etc.) into SailPoint as entitlements.
o	Import Microsoft 365 compliance and admin roles (Purview, Defender, Exchange and other M365 roles) into SailPoint as role groups.
This pattern was implemented before SailPoint provided out-of-the-box support for aggregating Entra ID built-in roles through the connector itself. As a result, the bank relies on a mixture of standard connector behaviour and custom PowerShell to build the entitlements in SailPoint.
Provisioning of Entra ID built-in roles and Microsoft 365 administrative roles via the Privileged User Request (PUR) form is currently a manual process executed by the Identity Management Team through Remedy work items following approval workflows.
Current Quarterly Attestation / Access Review Process
Quarterly access reviews for Azure RBAC group access are currently carried out outside SailPoint:
1.	AZZ-RBAC group membership including eligible memberships is exported from Entra ID using a MS Graph script into a spreadsheet.
2.	Users are grouped by Line Manager or business owner, and the spreadsheet is emailed to each reviewer.
3.	Line Managers manually review each user’s access and reply (or annotate the spreadsheet) to confirm whether access should be retained or removed.
4.	The Identity team collates responses, raises the required change request and manually removes access in Entra ID based on the reviewed spreadsheets.
5.	Tracking of completion, evidence and audit history is maintained in SharePoint.
Further details of the existing manual attestation process are documented in the AIB internal wiki: [Azure Cloud SOP - Infrastructure - Manual Attestation](https://github.com/spaces/CLF/pages/765102720/Azure+Cloud+SOP+-+Infrastructure+-+Manual+Attestation)