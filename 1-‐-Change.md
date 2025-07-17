Change Title:
Manual Assignment of Microsoft Entra ID Admin for SQL Managed Instances due to Automation Failure

CR Number / Reference ID:
CLFD-1480

Requestor Name / Team:
Vaibhav / [Your Team]

Change Owner:
[Your Name or Team]

Environment:
Production and Pre-Production

Change Description
Purpose of the Change:
To manually set Microsoft Entra ID (Azure AD) Admins for SQL Managed Instances while a known issue with the automated configuration process is under investigation with Microsoft Support.

Detailed Description:
Due to a failure in the automated process to configure Microsoft Entra ID admin roles for SQL Managed Instances, this change will apply the settings manually via the Azure Portal. This is a temporary workaround while awaiting resolution from Microsoft under support case 2506100050002951.

The following instances will have their Entra ID admin manually assigned:

mssql-mi-edb-prd-neu-001 → Assign group AZZ-RBAC-EDB-PRD-NEU-SQLMI-DBADMIN-MGA

mssql-mi-edb-pre-neu-001 → Assign group AZZ-RBAC-EDB-PRE-NEU-SQLMI-DBADMIN-MGA

Technologies and Services Involved:

Azure SQL Managed Instance

Microsoft Entra ID (Azure Active Directory)

Azure Role-Based Access Control (RBAC)

Reference:

MS Support Case: 2506100050002951

Current status: Waiting for Microsoft response

Manual change being done as an interim fix