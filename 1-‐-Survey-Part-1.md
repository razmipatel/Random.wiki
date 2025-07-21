Microsoft Entra ID IAM Survey Completion

Access Control (AC) Requirements

Role-based Access Control (RBAC)?

Answer: Yes

Comment: Azure AD (Entra ID) uses built-in roles and group-based assignments to enforce access controls at the directory and application level. Access is granted using security groups, Microsoft 365 groups, and dynamic groups, which are linked to roles or app permissions. Built-in roles like Global Administrator, User Administrator, and Application Administrator are used for directory-level governance. Evidence: [Azure AD built-in roles](https://learn.microsoft.com/en-us/azure/active-directory/roles/permissions-reference).

Business-friendly Descriptions

Answer: Yes

Comment: Built-in roles in Azure AD (such as Global Administrator, Security Reader, etc.) come with clear and well-documented descriptions. Additionally, group names can be customized to reflect business context, enabling easier understanding during access reviews and audits.Roles and access rights can be assigned with custom role names and business-relevant descriptions using Entra ID Governance, Microsoft PIM, and integrated with LeanIX.

Authentication Integration

Answer: Yes

Comment: Entra ID integrates with LDAP, SSO (SAML, OIDC, WS-Fed), and Azure AD authentication protocols. Evidence: [Azure AD authentication methods](https://learn.microsoft.com/en-us/azure/active-directory/authentication/overview-authentication).

Account Types Management

Answer: Yes

Comment: We use staff IDs which are synced from the PRD Active Directory domain on-premises. Additionally, AZZ accounts are synced from the AD Active Directory domain on-premises and are designated solely for privileged access. These accounts are governed separately and managed in compliance with internal access policies and Entra ID governance frameworks.Azure AD distinguishes user accounts, service principals, and managed identities. Each type has distinct governance and lifecycle management controls.

Access Provisioning, deprovisioning... Procedure

Answer: Yes

Comment: Standard accounts (StaffID) are provisioned through SAP and follow a standard Joiners-Movers-Leavers (JML) process. AZZ accounts, used for privileged access, are requested via the iRequest PUR form. Currently, there is no automated lifecycle management for AZZ accounts. The PUR form is also used to request the removal of AZZ accounts.Managed via Microsoft Identity Governance, Azure AD Join/Leave automation, and integrated with iRequest or SailPoint for provisioning.

IT Privileged Access

Answer: Yes

Comment: Privileged accounts are onboarded and controlled via PIM and/or CyberArk. They are labeled and reviewed separately with access policies.

Fulfilment Process Ownership

Answer: Yes

Comment: Roles/teams are designated for fulfilment in LeanIX or via automated workflows in SailPoint.

Leavers Process

Answer: Yes

Comment: Integrated with HR systems (e.g., SAP) to automate deprovisioning using Microsoft Identity Lifecycle workflows.

Account Reactivation

Answer: Yes

Comment: Controlled reactivation is possible through manual workflow approval via iRequest or automated logic using Lifecycle Workflows.

Multiple Records Management

Answer: Yes

Comment: Only two types of records exist per user: a Staff ID and a separately associated AZZ account used for privileged access. These are managed distinctly and reconciled manually or via identity governance tooling to ensure no duplication or orphaning occurs.Entra ID supports identity unification and detection of duplicates; systems like SailPoint enforce reconciliation.

Disable Accounts for High-Risk Individuals

Answer: Yes

Comment: We cannot disable accounts directly because they are synced from on-premises Active Directory. However, we do have Conditional Access policies in place that block access to resources when a user is detected as presenting with a risk level of low or above, as determined by Azure AD Identity Protection.High-risk accounts (risky users or sign-ins) are auto-disabled via Conditional Access + Identity Protection.

Access for 3rd Party Users not in SAP

Answer: Yes

Comment: "B" users from Globant have been onboarded to grant access to Azure resources. These accounts are not managed through SAP. While they are required to use PIM for privileged access, they operate outside of CyberArk controls. Access is governed through Entra ID External Identities and managed using entitlement policies and Conditional Access.Managed through External Identities + access packages (Entitlement Management) with review policies.

Automate Temporary and Emergency Account Management

Answer: Yes

Comment: Break glass accounts exist for emergency access scenarios. The credentials for these accounts are securely stored in CyberArk, and access to them is governed through workflow-based approval processes. These accounts are not subject to standard automation but are tightly controlled and monitored for audit and compliance purposes.Entra ID PIM supports JIT elevation for emergency access, including access expiration, approval, and justification workflows.


Access Review Process

Access Review Process

Answer: Yes

Comment: Access reviews are performed quarterly and are automated through SailPoint. Responsibility for certification lies with different teams, depending on the application or access type. The review process covers privileged access (AZZ accounts) and admin-level access to key services including Exchange Online, SharePoint, and Microsoft Defender.

User Attestation Reviews

Answer: Yes

Comment: Regular User Attestation Reviews (UAR) are performed for the full user population via automated workflows in SailPoint.

Manual Review Process

Answer: No

Comment: Not applicable. All reviews are automated through SailPoint.

Review Frequency

Answer: Quarterly

Comment: Access reviews are conducted quarterly as per internal policy.

Review Documentation

Answer: Yes

Comment: Evidence of all access reviews performed is stored in LeanIX and available for audit purposes.

HLD Yearly Reviews

Answer: Yes

Comment: HLDs created as part of the onboarding process are reviewed and updated annually, including role mappings and access definitions.

Privileged Account Review

Answer: Yes

Comment: Enhanced reviews of privileged accounts are performed quarterly, including continuous monitoring, logging, policy review, and remediation of exceptions.Access reviews are performed quarterly and are automated through SailPoint. Responsibility for certification lies with different teams, depending on the application or access type. The review process covers privileged access (AZZ accounts) and admin-level access to key services including Exchange Online, SharePoint, and Microsoft Defender.


Segregation of Duties (SOD) Requirements

SOD Risk Assessment

Answer: NA

Comment: SOD risk assessment is not applicable to Azure AD. SOD is enforced at the application layer where fine-grained entitlements and role conflicts exist.

SOD Documentation

Answer: NA

Comment: Azure AD does not manage application-level entitlements. Documentation of SOD conflicts is handled by downstream applications such as SAP or ServiceNow.

SOD Conflict Matrix

Answer: NA

Comment: Azure AD does not require a conflict matrix for built-in or directory roles. SOD conflict matrices are managed within business applications.

SOD Monitoring Process

Answer: NA

Comment: No continuous SOD monitoring is performed within Azure AD. Monitoring is enforced through PIM and activity logging for privileged access, but this is not considered formal SOD monitoring.

SOD Review Frequency

Answer: NA

Comment: SOD reviews are not performed within Azure AD. Application owners are responsible for implementing and reviewing SOD at the business application level.

SOD Remediation Plans for Toxic Combinations

Answer: NA

Comment: Remediation plans are not applicable within Azure AD, as toxic combinations of access are governed within application-level RBAC or IAM systems.


Identification and Authentication (IA) Requirements

Identifier Management

Answer: Yes

Comment: Unique identifiers are not reused when accounts are deprovisioned. StaffID and AZZ accounts are preserved, and even in cases where users return (e.g., from maternity leave), the original identifiers are retained to maintain identity integrity.

Password-based Authentication

Answer: Yes

Comment: Password-based authentication is implemented and aligned with AIB password policies, as Azure AD uses the same credentials as the on-premises DAD environment. Password strength and complexity requirements are enforced through Group Policy. In addition, all sign-ins are protected with MFA, and Windows Hello for Business is used for laptop logins. Service and resource accounts are the exception and may not be subject to MFA.

Audit and Accountability

Audit Logging Enabled

Answer: Yes

Comment: All Azure AD sign-in logs and audit logs are exported to Azure Log Analytics and IBM QRadar, the organization's chosen SIEM platform. This ensures centralized logging, correlation, and long-term storage for compliance and security monitoring.

Access to Audit Logs

Answer: Yes

Comment: Access to audit logs is restricted to privileged users, primarily members of the security team. Permissions are managed via PIM and are subject to regular access reviews.

Log Retention

Answer: Yes

Comment: Logs are retained in both Azure Log Analytics and IBM QRadar according to AIB’s log retention and compliance policies.

Audit Log Review

Answer: Yes

Comment: Audit logs are reviewed daily, and automated alerts are configured to notify the security team of suspicious or anomalous activity. Integration with Microsoft Defender services (e.g., Exchange Online, Defender for Identity) enhances visibility and detection capabilities.

