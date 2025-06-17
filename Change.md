Change Title:
Temporary Assignment of Microsoft Graph API Permissions to Deployment Service Principal

Change Description:
Temporarily grant the necessary Microsoft Graph API permissions (GroupMember.Read.All and Application.Read.All) to the service principal (AIB-SP-Deployment-Root) used by the Terraform pipeline for SQL Managed Instance deployment. This update addresses missing permissions currently causing group-level assignments to fail, even though single-user assignments succeed.