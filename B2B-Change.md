CRQ00000070234
Change Title: Revoke B2B Access for Meniga
Original CRQ: CRQ000000700233
Change Description:
Remove all Meniga B2B configurations originally deployed under CRQ000000700233:

Delete the external identity trust for the Meniga tenant.

Remove the “AZZ-RBAC-B2B-Meniga” cloud-only group.

Delete the “B2B_Meniga_Controls” Conditional Access policy.

Revert GEN_NonTloc_Block to no longer exclude AZZ-RBAC-B2B-Meniga.

Remove the five previously invited Meniga guest accounts from the tenant and any RBAC groups.

CRQ00000070235
Change Title: Remove Service Principal for MGA Resource Deployment
Original CRQ: CRQ000000700233
Change Description:
Decommission the Service Principal created under CRQ000000700233 for MGA WLZ deployments:

Delete the “AIB-SP-Deployment-MGA” SP object in Azure AD.

Remove its Owner role assignment on the mg-mga resource group.

Delete the federated credential configured for GitHub Actions.