Scope and Assumptions
________________________________________
In Scope
•	B2B guest identity management in Entra ID (create, update, delete, lifecycle).
•	Access Package and associated component management. 
•	PIM-based Azure RBAC group access for standard and B2B users. 
•	Entra ID group direct membership management.
•	QuickLinks form workflow integration with SailPoint via custom REST APIs.
•	B2B Form development and maintenance.
•	Quarterly attestation automation for the following:
o	B2B Users
o	Azure RBAC Entra ID group entitlements.
o	Entra ID Access Packages
Out of Scope
•	Entra ID Built in Role provisioning and management.
•	M365 Compliance role group provisioning and management.
•	Standard (StaffID) account provisioning.
•	Privileged AZZ account provisioning.
•	CyberArk account vaulting and access.

Assumptions
•	SailPoint is the system of fulfilment for B2B users.
•	All access management uses PIM-based enforcement for privileged groups and roles.
•	Guest invites are restricted to whitelisted partner domains defined and maintained by AIB Security and partner management teams.
•	Group and access packages for request-able entitlements are created in Entra ID and synchronised to SailPoint.
•	Quarterly attestations are aligned to AIB governance and regulatory requirements.
•	Privileged Entra ID Role and M365 role management will be handled through the updated PUR form once available. 

Dependencies and Risks
•	Entra ID Governance License to support Access Packages with PIM eligible groups assignments.
•	SailPoint Professional Services delivery of custom Entra ID connector and API plugins.
•	Availability of stable non-prod and prod Entra tenant(s) aligned to SailPoint Dev/PP/Prod environments.
•	AIB IDM/Security teams defining and maintaining: 
o	Partner base groups.
o	Access Package and associated components. 
o	Role lists for Entra built-in and M365 roles.
•	The request and user access review process for B2B identities depends on having an established AIB Relationship Manager for each third-party user.
•	The request and user access review process for Entra ID AZZ RBAC groups depends on having an established Workload Manager for each group of Access Packages.
