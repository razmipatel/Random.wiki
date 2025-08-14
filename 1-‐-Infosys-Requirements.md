1. Access & Environment Readiness
•	SailPoint DEV Environment
o	Confirm all required permissions for SailPoint DEV are granted.
o	Security Requiremets
o	Infosys Testing required?
•	PowerShell Access
o	What access is current used for PowerShell Scripts to entra?
o	Confirm creation of a new user with rights for PowerShell testing.
•	Graph API Access
o	Agreement to use OAuth for all SailPoint API calls (pending iRequest confirmation).
o	Track Microsoft fix for the Graph API “eligible group membership” limitation.
________________________________________
2. Functional Requirements
•	Group & Role Assignment
o	Confirm “one user – one group – one role – one request” model is acceptable.
o	Confirm feasibility of adding users as eligible members to Entra ID groups.
o	Discuss limitation of max 1 year and no permanent assignments.
o	Finalize handling of eligible vs active assignments (custom scripts needed).
•	Custom Script Development
o	Script 1: Manage eligible group assignments via iRequest.
o	Script 2: Support attestation and stale assignment cleanup.
•	Attestation
o	Align custom attestation process with AIB’s quarterly access reviews.
o	Review existing Azure attestation designs for integration with SailPoint.
•	Connector Functionality
o	Bring all existing connector capabilities into the new solution.
o	Test API integration via Postman before iRequest integration.
________________________________________
3. Project Scope & Delivery
•	Delivery Phases
1.	Connector build and deployment
2.	iRequest integration
3.	Attestation implementation
•	Project Timelines
o	Agree on delivery dates and communicate to Simon Toland.
o	Ensure dependencies ( BMC/iRequest) are resolved or removed from scope.
________________________________________
________________________________________
5. Known Issues & Dependencies
•	Microsoft Graph API bug for “eligible” group membership — using workaround until fixed.
•	NERM initiative possibly not proceeding due to licensing and dependency concerns.
•	IIQ upgrade planned for Jan–Feb 2026 — ensure current work aligns with future compatibility.
