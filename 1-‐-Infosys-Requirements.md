
•	PowerShell issue: it's not working when passed as variables, to be reviewed today afternoon (3 - 4pm)
•	Ian confirms that Access to the SailPoint DEV environment is enabled
•	AIB team confirms Bhavana’s support is needed regarding migration to PROD environment 
•	New PO should be approved and sign-off soon, as the remaining 46 hours will be consumed in two - three weeks, additional hours will be covered in the new PO (280 hours)
•	MS graph APIs problem, will have to share feedback to MS, when MS fixed this, SailPoint can then deploy in the environments, currently using workaround
•	Requirement confirmation - One user one group, on user one role, one user for one request
•	NERM discussion – meeting with SailPoint sales team this week 
•	IIQ upgrade – plan to upgrade to IIQ 8.5 from 2026 Jan, Feb
•	Ian will be off from Jul 28 to Aug 12 (Have a nice time off!)
•	Navigate event details – Richard Gumbley (our CSM) will be sharing more details regarding the event, stay tuned : )


Please find the meeting notes below, I have some technical issue (audit did not come through), please correct me if something is missing:
 
•	Error on SailPoint dev environment - permission should be granted (Razmi to follow up)
•	ADM account access should be granted (Ian to follow up)
•	NERM - may not be proceed due to: 
o	license concern
o	dependency on BMC /iRequest
o	cloud nature
Razmi will discuss further detail with SailPoint sales team on governance certification part

•	Training: Bhavana to complete the remaining ones

•	Current requirements - Bhavana will share the draft requirement document, one requirement is pending confirmation on whether it is feasible (adding users as eligible members to group)
After gaining the required accesses, Bhavana to test in the system so we would have more clarity on the feasible scope, will share finalized requirement document afterwards.
•	Need access to powershell, Bhavana to create a new user and assign global admin to the user so permission should be granted, then will investigate whether this requirement could be accommodated

•	New PO:
Could you @Komal Jaidka  confirm if you requested for extension for current project in the form of new PO? Hence verifying if the budget would be sufficient for current scope

Updates:
No time to work on HLD due to other priorities
SailPoint SME now onboarded and will be getting access to Dev, currently doing mandatory learning 
She has been working on the custom scripts for eligible membership assignments to Entra ID groups. 


	• Ger/Sean will have lots of requirements for the attestation..
	• SoW's and Pos work in progress
	• Did Nicholas reach out re rates for each of the 3 Infosys resources - yes.. 
	• All existing functionality will be brought into new connector
	• Sean requires a project code.
	• Ger said Need to agree timelines - need to let Simon Toland know..
Sean need project code and confirmation from Simon Toland 




Attendees
Komal, Razmi, Sean & Ian.
 
Key Topics 
	· Agreement to use OAuth for all SailPoint API access, pending iRequest team confirmation.
	· Discussed SailPoint current out of box limitations which cannot read/update Entra ID “eligible” group members — requires custom Graph API scripts for membership assignment.
	· Discussed need for a custom attestation approach aligned with existing quarterly access reviews.
	· Discussed project timelines, resource allocations, and delivery phases — Connector → iRequest → Attestation.
	· PMO requested task/resource breakdown, but the team have concerns about excessive granularity and how this does not fit with AIB Delivery Framework.
	· Noted delivery leadership changes.
 
Infosys SoW & Resourcing 
	· SoW received from Sean.
	· Resource breakdown: Estimated 25 days across 3 Infosys resources + 5 days SailPoint PS.
	· Sean shared existing Azure attestation designs and SailPoint configuration documentation
 
Access Management & Attestation Requirements
	· Script 1: Manages eligible group assignments via iRequest.
	· Script 2: Supports attestation and stale assignment cleanup.
	· Connector Testing: Initial API deployment to use Postman for testing prior to iRequest integration.
	· Attestation: Can proceed in parallel with iRequest integration.
 
Project Delivery & Governance 
Delivery to follow AIB's standard lifecycle:
Agile Transformation DF Ways of Working - Agile Transformation DF Ways of Working - AIB IT WIKI
 
Actions
	· Action: Project team to map tasks to AIB delivery framework terminology.
	· Action: Komal to simplify Excel breakdown and reshare per project expectations.
Action: Razmi/SailPoint SME to review existing Azure attestation designs.