1 – Azure Event monitoring and alerting. 
The following Wiki link outlines the current status of logging and event collection from the Azure Landing Zone
[Azure Security Logging Requirements - CISO - AIB IT WIKI](https://wiki.app.aib.ie/display/CISO/Azure+Security+Logging+Requirements)

2 – B2B / External Users
The Landing Zone in Azure is configured into separate subscriptions as per the Microsoft best practices:
https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/
They are configured in a hierarchy per the above doc and documented here [LLD - Azure Enterprise Landing Zone 2024 - Cloud Foundations - AIB IT WIKI](https://wiki.app.aib.ie/display/CLF/LLD+-+Azure+Enterprise+Landing+Zone+2024)
 
Access to Azure Portal requires a user to perform MFA as per a general requirement from Microsoft:
Announcing mandatory multi-factor authentication for Azure sign-in | Microsoft Azure Blog
https://azure.microsoft.com/en-us/blog/announcing-mandatory-multi-factor-authentication-for-azure-sign-in/
 
users requiring access to Azure Portal or Azure hosted resources requires both MFA and a device marked as compliant against pre-agreed device state thru Intune.
B2B users also need to be explicitly invited by Admins either with the User Administrator or Global Administrator role and added to an RBAC group specific to a partner company.
Failure of being a member of that RBAC group or failing MFA or device compliance results in a blocked sign-in.
 
Access to each Azure subscription is granted to users thru Cloud-only RBAC groups.
Only users with the User Administrator or Global Administrator roles can add/remove users to these RBAC groups.
Only users with the Owner privilege on the subscriptions can assign groups or identities to roles within those subscriptions.
 
The Production workloads are segregated into their own subscriptions.
For a B2B or local user to gain access to these subscriptions, they need to be added to either the assigned RBAC groups or assigned directly to the subscription by someone with Owner privilege.
Access to Production subscriptions must only be assigned to privileged AZZ accounts (must have AIB Staff ID onboarded through SAP).
These group member assignments are provided in a Just-In-Time model using Entra PIM.
 
Group management and PIM activations are fully logged and auditable.
 
Accounts with Owner privilege, User Administrator or Global Administrator are vaulted in CyberArk (AZZ accounts) as per:
https://wiki.app.aib.ie/display/CISO/PAM+Controls+-+Azure+Landing+Zone
https://wiki.app.aib.ie/pages/viewpage.action?pageId=199380251
So only users who have these roles can grant access and they must use their AZZ accounts thru CyberArk and enable the roles.
 
Owner roles within the Landing Zone are also configured to require MFA step up and Approval from another member assigned to that role.
 
3 - On your threat actor query,
On your threat actor query, which was “is it possible for a threat actor to obtain a B2B user’s credential and elevate to a role within the Enterprise Landing Zone”.  Should a B2B users’ credentials be compromised, in order to access AIB systems, they would still need to 1) - access from an Intune compliant device, 2) - will still be challenged by the B2B user’s home tenant MFA and 3) – will only be eligible to access non-production workloads that have previously been granted. In addition, Entra PIM will also need to be used to activate the eligible RBAC groups granting access to the workloads. These groups will have been granted to the user already. The threat actor cannot request any new groups as this is requested through Remedy and the requestor needs to be a dedicated AIB.