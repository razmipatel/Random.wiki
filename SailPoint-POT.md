POT Closure and POT Outcome

Created new Entra ID Connector App registration. 


Testing B2B invites - successfully created Identity cube in SailPoint and issued guest invitation with Sail Point

Testing group assignment - successfully tested updating cloud only groups using SailPoint Entitlement management

Development Connector Testing: Razmi and Ian are currently testing the connector in the development environment and are facing issues with its operation. They are troubleshooting these issues and will continue working on it. 


Development Connector Testing: Razmi and Ian are currently testing the connector in the development environment and are facing issues with its operation. They are troubleshooting these issues and will continue working on it. 

Identity Creation & Invitation Workflow
	· Users are created in SailPoint via “iRequest”.
	· Identity cube creation is a prerequisite before invitations.
	· Provision EntraID account and assign default group based on company name. Group name made available through iRequest form..
2. Privileged Access Management
	· Azure groups used in the Cloud Foundations project (prefixed with “azz”) are managed via Privileged Identity Management (PIM).
	· Users are added as eligible members through Microsoft Graph API rather than as direct members.
	· API will need to manage eligible assignments for both: 
			o Entra ID groups
			o Built-in roles in Entra ID (e.g., Directory Readers)
3. Additional Role Access Management
	· Request to manage Entra ID built-in roles and Microsoft 365 compliance roles
	· Eligibility to assign users to these roles via API is required.
	· SailPoint needs to explore connector capabilities for non-Entra roles 




I’d like to continue testing the following:
•	Assign and remove both B2B and member user account from PIM-enabled groups (eligible)
•	Assign and remove both B2B and member user account to Entra ID Built-in Role.
•	Assign and remove both B2B and member user account to M365 Compliance Role.

