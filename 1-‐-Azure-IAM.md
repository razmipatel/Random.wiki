1. Role-based Access Control (RBAC)
Q: Does your application use role-based access control?
Azure Response:
Azure uses native Role-Based Access Control (Azure RBAC) to manage access to Azure resources at the subscription, resource group, and individual resource levels. Access is granted through built-in or custom roles, applied to users, groups, service principals, or managed identities from Entra ID. Assignments follow the principle of least privilege. Roles and permissions are clearly documented, and activity is logged in Azure Activity Logs for auditing.

2. Business-friendly Descriptions
Q: Are the roles and permissions in your app described in clear, business-friendly language?
Azure Response:
Azure’s built-in roles (e.g., Owner, Contributor, Reader) and service-specific roles are well-documented with clear functional descriptions in Microsoft’s documentation. Roles can also be customised with business-friendly naming conventions for clarity in enterprise environments. Role descriptions are maintained to support effective access reviews.

3. Authentication Integration
Q: Does your application support integration with authentication systems?
Azure Response:
Azure platform access is authenticated via Entra ID, which supports SSO using SAML, OIDC, WS-Fed, and modern authentication protocols. Access to the Azure portal, CLI, and APIs requires Entra ID authentication, with support for Conditional Access policies, MFA, and certificate-based authentication.

4. Account Types Management
Q: Do you use other accounts than other StaffID accounts for standard access?
Azure Response:
Azure management accounts are provisioned from Entra ID and categorised into standard user accounts, privileged accounts, and service principals/managed identities. Guest accounts (B2B) are also supported with restricted access. Service principals and managed identities are used for application and automation access to Azure resources.

5. Access Provisioning, Deprovisioning… Procedure
Q: Do you have a documented process for granting and removing access via iRequest?
Azure Response:
Azure RBAC assignments are requested through the enterprise provisioning system (e.g., iRequest) and follow defined workflows for creation, modification, disabling, and removal. Requests are validated for least privilege and Separation of Duties (SoD) compliance. All changes are logged in Azure Activity Logs and reviewed periodically.
For non-human identities, User-Assigned Managed Identities (UAMI) and System-Assigned Managed Identities (SAMI) are provisioned and deprovisioned through controlled processes, ensuring they are granted only the minimum RBAC permissions required for their workloads. These identities are lifecycle-managed, monitored for unused role assignments, and removed promptly when no longer in use.

6. IT Privileged Access
Q: Are IT privileged or admin accounts identified and onboarded to CyberArk?
Azure Response:
Privileged Azure accounts (Owner, User Access Administrator, and other high-privilege roles) are synced from Entra ID and managed under PIM for JIT access. Credentials for break-glass and emergency accounts are stored in CyberArk. All privileged accounts are labelled, reviewed regularly, and monitored through Azure AD Sign-In logs and Microsoft Defender for Identity.







1. Fulfilment Process Ownership
Q: Is there a designated owner for the access fulfilment process?
Azure Response:
Roles and teams responsible for Azure RBAC access fulfilment are designated within the enterprise provisioning process (e.g., iRequest). Where possible, workflows are automated and integrated with Entra ID to apply least-privilege role assignments to Azure resources.

2. Leavers Process
Q: Is there a process for removing access when users leave the organisation?
Azure Response:
Leaver events are initiated via HR systems, triggering Entra ID account deactivation, which cascades to removal of Azure RBAC assignments. B2B guest accounts are managed through periodic access reviews in Azure AD and removed via entitlement review workflows.

3. Account Reactivation
Q: Is there a documented process for reactivating dormant or disabled accounts?
Azure Response:
Azure access reactivation follows enterprise processes, initiated through iRequest and approved by resource owners. Once an account is reactivated in Entra ID, RBAC role assignments for Azure resources must be revalidated before access is restored. Reactivation without business justification is prohibited.

4. Multiple Records Management
Q: Can users have multiple accounts/records and is this managed securely?
Azure Response:
Azure enforces a one-user-one-account principle for standard access, with separate privileged accounts for administrative tasks. Privileged accounts are enabled for JIT access via PIM and monitored separately. Service principals and managed identities are used for non-human access and are strictly controlled.

5. Disable Accounts for High-Risk Individuals
Q: Is there a process to disable accounts for high-risk users?
Azure Response:
Azure access for high-risk users is mitigated using Conditional Access policies, requiring MFA and restricting access from risky locations or devices. If a high-risk account is disabled in Entra ID, all associated Azure access is automatically revoked.

6. Access for 3rd Party Users (not in SAP)
Q: Do any 3rd party users (not in SAP) have access and is their access managed?
Azure Response:
Azure B2B guest access is provisioned through Entra ID, with access controlled via RBAC role assignments at the resource level. All guest accounts are subject to periodic access reviews in Azure AD, and accounts without a current business need are removed.

7. Automate Temporary and Emergency Account Management
Q: Are automated processes implemented for temporary and emergency accounts?
Azure Response:
Azure uses PIM for temporary privileged access, providing JIT role elevation with time-bound assignments. Emergency “break-glass” accounts are stored in CyberArk and granted access only under approved workflows. All temporary and emergency access events are logged and reviewed.






1. User Attestation Reviews
Q: Are user access reviews performed regularly?
Azure Response:
Azure RBAC role assignments are reviewed quarterly through automated processes integrated with SailPoint, covering both standard and privileged (AZZ) accounts. Review responsibility is assigned to resource owners and application teams. Access reviews extend to Azure services such as Exchange Online, SharePoint Online, and Microsoft Defender, ensuring compliance with least-privilege principles.

2. Manual Review Process
Q: If not in SailPoint, is there a manual process for reviewing users’ access?
Azure Response:
Where automation is not available, manual access reviews for Azure RBAC are conducted annually, with approvals documented in the enterprise request system. Reviews include validation of role necessity, appropriateness of privileged access, and compliance with SoD requirements.

3. Review Frequency
Q: How often are review access conducted?
Azure Response:
Azure RBAC access reviews are conducted quarterly for privileged and sensitive resources and annually for non-privileged assignments when automated review is not available.

4. Review Documentation
Q: Is documentation of access review maintained?
Azure Response:
Evidence of Azure access reviews is retained within SailPoint and the enterprise documentation repository. All manual reviews are logged with outcomes, reviewer details, and approvals to support audit requirements.

5. HLD Yearly Reviews
Q: If in SailPoint, are HLDs reviewed every year?
Azure Response:
Azure High-Level Designs (HLDs) are reviewed annually as part of the governance cycle, ensuring that access models, role assignments, and Conditional Access configurations remain aligned with security and compliance requirements.

6. Privileged Account Review
Q: Are privileged accounts reviewed regularly?
Azure Response:
Privileged Azure accounts are reviewed quarterly using automated attestation processes in SailPoint. This includes continuous monitoring of account activity, MFA enforcement, PIM usage patterns, password policy compliance, and remediation of exceptions.

1. Identifier Management
Q: Are Unique identifiers reused when accounts are deprovisioned?
Azure Response:
Unique identifiers for Azure accounts are not reused once deprovisioned. Even when display names change, the underlying Entra ID object ID and Azure RBAC assignments remain unique to each account. Historical identifiers are preserved for audit and compliance purposes.

2. Password-based Authentication
Q: Is password-based authentication implemented for accessing the application?
Azure Response:
Password-based authentication to Azure resources is permitted only through Entra ID and must comply with enterprise password policies. MFA is enforced for all privileged roles and sensitive operations, while Conditional Access rules restrict legacy authentication. Service principals and managed identities authenticate without passwords, using certificates or secrets stored in Azure Key Vault.

3. Access Audit Logs
Q: Are audit logs retained for a defined period in compliance with enterprise retention policy?
Azure Response:
All Azure RBAC role assignment changes, sign-ins, and activity logs are exported to Azure Monitor, Log Analytics, and the enterprise SIEM for retention according to policy. Logs include user access changes, privileged role activations, and service principal activity.

4. Log Review
Q: Are the audit logs reviewed regularly for suspicious activity?
Azure Response:
Azure activity and sign-in logs are continuously monitored by the Security Operations Centre (SOC) for anomalous or suspicious activity. Alerts from Microsoft Defender for Cloud and Sentinel feed into SOC workflows for triage and investigation.

5. Log Retention
Q: Are log retention policies defined and enforced for IAM-related logs?
Azure Response:
Azure retains audit logs in accordance with enterprise and regulatory requirements, with configurable retention in Log Analytics. Critical IAM logs are archived to long-term storage for compliance, in line with legal and security mandates.

6. Exceptions Management
Q: Are the exceptions to IAM policies documented and managed, including justification and mitigation?
Azure Response:
Exceptions to Azure IAM policies are documented in the enterprise exception management system, with clear business justification, risk assessment, and mitigation controls. Each exception is reviewed periodically to ensure it remains valid and risk levels are acceptable.

