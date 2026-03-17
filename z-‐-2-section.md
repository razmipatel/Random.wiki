Security & Identity / Access Model
Identity Types
The solution recognises and governs multiple identity types:
•	Standard AIB staff identity 
o	Source: SAP HR/On-prem AD → SailPoint → Entra ID.
o	Correlated via 5-digit staff ID.
•	B2B Guest identities 
o	New SailPoint Identity Type: “B2B User”.
o	Attributes include: Username, Email, First Name, Last Name, Partner Company, Manager, Staff ID (when present), Start/End Dates, Department.
Relationships:
•	A single human can own multiple identities (standard staff + B2B + AZZ).
•	Links between identities are maintained via staff ID and other correlation rules.

Authorisation Objects
The following objects are governed:
•	Azure RBAC cloud-only groups (ELZ groups)
o	Used for subscription and workload access.
o	Enforced via PIM (eligible access) for both staff (including privileged) and B2B users.
•	B2B base groups
o	Pattern: AZZ-RBAC-B2B-<Partner> (e.g. AZZ-RBAC-B2B-Globant).
o	Applied as birth-right group for all B2B users from that partner.
o	Used for Conditional Access policies and scoping of B2B access.
•	Entra ID Access Packages
o	Pattern: AP-<Partner>-AZZ-RBAC-Access (e.g. AP-Globant-AZZ-RBAC-Access).
o	Grant PIM Eligible group membership to one or more Entra ID security groups.  
o	Used for access to Azure Enterprise Landing Zone.

Access Control & PIM
•	Least privilege:
o	All Entra ID Azure related RBAC groups are managed as PIM eligible groups.
o	Direct, permanent assignment for human identities is discouraged and allowed only under controlled exception processes.
•	Approval routing:
o	Partner relationship manager for B2B users.
o	Workload owners for Access Packages.

Service Principals & Credentials
A new Service Principal will be created to support delegated permissions for API-based operations in Entra ID. 
•	SailPoint Entra ID connector app registration:
o	Uses application permissions to Microsoft Graph:
	B2B invite & user management.
	Entra ID Group management.
	Entra ID Access Package management.
	Entra ID Role management.
	PIM eligible role/group configuration (where supported).
o	Permissions are scoped to the minimum required for the defined operations.
•	Credential storage:
o	Connector credentials are stored in CyberArk (SailPoint safe) and retrieved at runtime via SailPoint configuration.
o	No secrets are stored in SailPoint code/XML or clear-text configuration.
•	SPAdmin service identity:
o	All SailPoint object/workflow creation and administration is performed using SPAdmin, not human user accounts.
o	SPAdmin is restricted to the Identity platform and is not used for application-level access.

Network Security
The same Service Principal discussed above will support delegated permissions for Graph API operations in Entra ID. 
•	SailPoint → Entra ID: outbound HTTPS via AIB managed proxy to Microsoft Graph endpoints.
•	All traffic is encrypted (TLS 1.2+); Graph endpoints are accessed via Microsoft-published URLs.


