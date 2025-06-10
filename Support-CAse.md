Subject: Assistance Required: "PrincipalNotFoundInTenant" Error in Production Tenant when Using UMI with Specific Graph API Permissions

Hello Microsoft Support Team,

We are reaching out for assistance with an issue we’re encountering in our production tenant related to Azure SQL Managed Instance (SQL MI) and the configuration of the Azure AD (Entra ID) user-assigned managed identity (UMI).

Summary of the Issue:

Objective:
We are implementing the Microsoft-recommended approach for granting UMI permissions to read Microsoft Entra ID user and group information, following the guidance from [this Microsoft documentation](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity?view=azuresql#permissions).

Implementation:
Instead of assigning the Directory Readers role to the UMI, we have assigned the following Graph API permissions as described in the documentation:

User.Read.All

GroupMember.Read.All

Application.Read.All

Status in Test Tenant:
In our test tenant, this setup works as expected, and the UMI is successfully able to read Entra ID user and group information.

Issue in Production Tenant:
However, when applying the same approach in our production tenant, the UMI fails to read Entra ID group information, resulting in the following error:

json
Copy
Edit
"PrincipalNotFoundInTenant": "The requested principal could not be found in Azure Active Directory or this principal type is not supported."
The error occurs during the AAD Administrator creation step in the SQL Managed Instance provisioning process.

The same Terraform script and implementation have been tested and work successfully in the test tenant.

Additional Context:

We have verified that:

The UMI is created correctly in the production tenant and has the specified Graph API permissions assigned.

The required privileged role (Privileged Role Administrator) was used to grant these permissions in the production tenant.

Request for Support:

We would like your guidance on:
✅ Why this Graph API permissions-based approach, which works in our test tenant, is failing in our production tenant?
✅ Whether there are any additional permissions, configurations, or tenant-level settings that we may need to adjust to ensure this approach works as intended in production.
✅ Any diagnostic steps or logs we can capture to help resolve this issue.

We have attached screenshots of the errors and supporting configuration details for your review.

Appreciate your prompt assistance in resolving this critical issue for our production environment.

Best regards,
Razmi
Cloud Security and Identity Architect
[Your Company Name]
[Contact Details]