Change Request
Change Title:
Add Azure Policy Managed Identity to Tag Contributor Group for MG-AIB

CR Number / Reference ID:
CRQ000000681007

Requestor Name / Team:
Azure Governance Team

Change Owner:
Cloud Security Engineering

Environment:
Production

Change Description
Purpose of the Change:
To grant tagging capabilities across the MG-AIB Management Group to an Azure Policy-managed identity via an RBAC assignment.

Detailed Description:
The managed identity for the Azure Policy initiative AIB-Tagging needs to be added to the Azure AD group AZZ-RBAC-MG-AIB-TagContributor, which holds the "Tag Contributor" RBAC role scoped to the MG-AIB Management Group. This will enable automated tag enforcement and remediation through Azure Policy across all resources within the management group.