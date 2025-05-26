hange Request: Grant ACR Access + Private Endpoint for SQL MI (Meniga Dev)
Change Title:
ACR Access + Private Endpoint/DNS for SQL MI – Meniga Dev Deployment

CR Number / Reference ID:
TBD

Requestor Name / Team:
Hari Balachandran / Engineering

Change Owner:
Razmi

Environment:
Development (Meniga Project)

🔧 Change Description
Purpose of the Change:
Enable Meniga deployment activities by allowing image operations in ACR and SQL MI access to blob storage for database restore operations.

Detailed Description:
This change includes two main actions:

Grant ACR Permissions

Assign ACRPull and ACRPush roles to Hari Balachandran on the Azure Container Registry: acraibdev8a3c5d30.

Enable SQL MI to Access Storage via Private DNS

Create a Private Endpoint for the Meniga Storage Account.

Add a Private DNS Zone entry for blob.core.windows.net to allow SQL Managed Instance to resolve the storage endpoint for restore operations.

Technologies Involved:

Azure Container Registry (ACR)

Azure SQL Managed Instance

Azure Private DNS Zones

Azure Storage Account

Azure Private Endpoints

💡 Justification & Business Impact
Business Justification:
Essential for Meniga development deployment — enables image upload and database restore for environment setup.

Security/Compliance Impact:
Access is limited and scoped to specific roles (ACR Pull/Push). DNS and network access is controlled via private endpoints to ensure secure communication.

Risk of Not Implementing:
Deployment blockage. SQL MI will fail to resolve storage blob endpoint; Meniga containers won’t be pulled/pushed to ACR.

⚠️ Risk Assessment
Change Risk Level:
Medium

Potential Impacts:

Access control misconfiguration could expose the registry.

DNS misconfiguration could prevent SQL MI restore.

Security Considerations:

Ensure Hari has only the required ACR permissions.

DNS zone is scoped correctly to prevent resolution leaks.

🔄 Rollback Plan
Rollback Strategy:

Remove Hari’s ACR role assignments.

Delete the Private Endpoint and DNS record.

Rollback Time Estimate:
15–30 minutes

Tested?:
Yes – manual rollback validation of role assignment and endpoint removal is feasible.

✅ Pre-Change Validation
Validation Activities:

Confirm Hari's user object in Entra ID.

Validate ACR access scope.

Ensure no existing conflicting DNS entries.

Stakeholder Approvals:

Hari (Engineering)

Security Team (if required for DNS/endpoint)

🚀 Implementation Plan
Change Window:
Monday, 27 May 2025, 11:00–12:00 BST

Steps:

Assign AcrPull and AcrPush to Hari on ACR acraibdev8a3c5d30.

Create Private Endpoint to Meniga Storage Account in same VNet as SQL MI.

Link Private DNS Zone privatelink.blob.core.windows.net to correct VNet.

Create A record for storage endpoint in Private DNS Zone.

Test SQL MI resolution and connectivity to the storage blob.

Resources Involved:

Razmi (Change Owner)

Hari (Testing Support)

Azure Admin Portal

✅ Post-Change Validation
Success Criteria:

Hari can push/pull images from ACR.

SQL MI can resolve and connect to storage blob for restore.

Testing Conducted:

Confirm DNS resolution from SQL MI.

Test blob access using SQL MI restore command.

Validate image operations in ACR.

Monitoring Plan:

Azure Monitor logs for ACR access

DNS resolution logs

SQL MI restore activity logs

📣 Communication Plan
Notification Channels:
Teams, CR System

Contact Points During Change:

Razmi (Primary)

Hari (User/Tester)

End-User Communication:
Not required (no user impact)