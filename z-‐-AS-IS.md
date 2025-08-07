As Is Architecture
The current state (as is) involves manual processes for B2B invitations and RBAC group management:
•	User Onboarding – External partners request access via email or service desk. Azure administrators manually create guest users and assign them to RBAC groups.
•	RBAC Management – Business owners maintain spreadsheets of group assignments. Group membership changes are actioned by IT support teams, leading to delays and inconsistent approvals.
•	Attestation – There is no systematic attestation; ad hoc reviews happen manually. This exposes risk of stale access.
•	Tools Landscape – Identity warehouse receives periodic extracts but does not track guest accounts. iRequest is used for some service requests but not integrated with identity management.
To Be Architecture
Application Architecture
1.	iRequest – User interface for access requests. Users (staff or partner requestors) complete forms for B2B invitations or RBAC group access. iRequest orchestrates approval workflows and obtains OAuth tokens to call SailPoint.
2.	SailPoint IdentityIQ/IdentityNow – Identity governance platform implementing provisioning, policy checks, approvals and attestation. Custom connector interacts with Entra ID via Microsoft Graph. SailPoint updates the identity warehouse with B2B accounts, attributes and group memberships.
3.	Microsoft Entra ID – Provides authentication and authorization for Azure resources. Graph API endpoints expose operations for guest invitation (/invitations), user management (/users), group management (/groups), role management (/roleManagement), and PIM activation. Service Principals created by SailPoint facilitate access.
4.	Azure Monitor/Log Analytics – Centralised logging for API calls, provisioning events, and attestation results. Logs are retained for at least 12 months.
Data Architecture
Data flows between the systems as follows:
1.	Request Data – iRequest collects user identifiers (UPN or Staff ID), justification, target group(s), and B2B metadata. Data is transmitted to SailPoint via secure REST API.
2.	Identity Data – SailPoint stores user profiles in its identity warehouse, including B2B guests with Staff and Manager attributes. Onboarded guest accounts are created in Entra ID and synchronised back to the warehouse.
3.	Group Memberships – PIM eligibility assignments are stored in Entra ID; SailPoint tracks entitlements and ensures they align with governance policies.
4.	Audit Logs – All operations (request, approval, provisioning, attestation) generate logs in both SailPoint and Azure Monitor. These logs are used for compliance and forensic analysis.
