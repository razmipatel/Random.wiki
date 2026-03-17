Solution Overview
This High-Level Design outlines the integration of SailPoint and Microsoft Entra ID Governance to establish a secure, automated, and auditable pattern for onboarding external (B2B) partners and governing access to Azure resources within the AIB Azure Enterprise Landing Zone (ELZ) for both internal and external (B2B) users. 
The goal is to automate the provisioning and lifecycle management of B2B identities through the use of a QuickLink launched workflow form through SailPoint IIQ, and separately, enable the Entra ID Governance feature Entitlement Management to provide a self-service request mechanism of cloud-only Azure RBAC groups for both internal and B2B internal users—through the use of Access Packages.
As part of the overall solution:
•	B2B user compliance management will be delivered, including the centralised lifecycle management of these third-party identities.
•	Self-service requestable Access Packages to grant PIM eligible group membership to Azure RBAC Entra ID Security Groups.
•	A quarterly attestation process will be implemented to periodically review, validate and remove outdated access for B2B accounts and Azure RBAC cloud-only groups, ensuring alignment with AIB governance and regulatory expectations.
