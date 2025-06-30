# ✅ AIB Cloud IAM Controls & Application Security Survey

This self-assessment is intended for all business applications, including on-prem, SaaS, PaaS, and IaaS services. It supports compliance with **NIST SP 800-53**, **NIST Cybersecurity Framework**, and internal IAM governance aligned to the Irish financial sector.

---

## 🔹 Section 1: Core IAM Control Questions (Traditional & General)

| # | Control Name | Question & Description |
|---|--------------|--------------------------|
| 1 | Access Control (AC) Requirements | Does your application use role-based access control? |
| 2 | Role-Based Access Control (RBAC) | Are roles and permissions in your app clearly defined and stored in LeanIX? |
| 3 | Business-Friendly Descriptions | Are roles in your application described in business-friendly language? |
| 4 | Authentication Integration | Does your application integrate with enterprise authentication (e.g. LDAP, SSO)? |
| 5 | Account Types Management | Are employee, service, and admin accounts managed distinctly? |
| 6 | Access Provisioning, Deprovisioning | Is there a documented joiner/mover/leaver process? |
| 7 | IT Privileged Access | Are privileged accounts onboarded to CyberArk and reviewed? |
| 8 | Fulfilment Process Ownership | Is there a designated access fulfilment owner/team? |
| 9 | Leavers Process | Is access automatically removed when staff leave? |
| 10 | Account Reactivation | Is there a controlled process to re-enable accounts? |
| 11 | Multiple Records Management | Are multiple user records per identity managed securely? |
| 12 | Disable Accounts for High-Risk Individuals | Can high-risk individuals have access disabled quickly? |
| 13 | 3rd Party Access Not in SAP | Are 3rd-party access requests reviewed and managed? |
| 14 | Automate Temp & Emergency Access | Are temporary accounts provisioned with automated expiry? |
| 15 | Access Review Process | Are user entitlements reviewed quarterly or annually? |
| 16 | User Attestation Reviews | Is a formal user attestation process implemented (e.g. SailPoint)? |
| 17 | Manual Review Process | If no tooling, is manual access review performed yearly? |
| 18 | Review Frequency | How frequently are access reviews conducted? |
| 19 | Review Documentation | Is access review documentation maintained for audit? |
| 20 | HLD Yearly Reviews | Are HLDs (High-Level Designs) reviewed annually? |
| 21 | Privileged Account Review | Are privileged accounts reviewed and logged regularly? |
| 22 | Segregation of Duties Requirements | Are SoD principles applied across roles and accounts? |
| 23 | SOD Risk Assessment | Are SOD risks and permissions reviewed for toxic combinations? |
| 24 | SOD Documentation | Is there SOD documentation stored in LeanIX? |
| 25 | SOD Conflict Matrix | Is a matrix of conflicting roles maintained and updated annually? |
| 26 | SOD Monitoring Process | Are SOD conflicts continuously monitored or flagged? |
| 27 | SOD Review Frequency | Are SOD controls reviewed quarterly (auto) or annually (manual)? |
| 28 | SOD Remediation Plans | Are there defined remediation plans for toxic combinations? |
| 29 | Identifier Management | Are unique identifiers reused after deprovisioning? |
| 30 | Password-Based Authentication | Is password-based authentication enforced securely? |

---

## 🔹 Section 2: Cloud-Specific IAM Controls

| # | Control Name | Question & Description |
|----|-------------------------------|-----------------------------|
| 31 | SSO & Federation Integration | Is SSO configured using SAML, OIDC, or OAuth with an enterprise IdP? |
| 32 | Multi-Factor Authentication (MFA) | Is MFA enforced for all users, including privileged users? |
| 33 | Just-in-Time (JIT) Access | Are admin privileges granted only when needed (e.g. via PIM)? |
| 34 | Conditional Access Policies | Are risk-based access rules applied (e.g. location, device)? |
| 35 | Cloud Identity Lifecycle Automation | Is provisioning/deprovisioning automated (e.g. via SCIM)? |
| 36 | Non-Human Identity Management | Are API keys, service principals, and workloads tracked and governed? |
| 37 | Cloud Role Assignments | Are cloud IAM roles defined, least privilege enforced, and reviewed? |
| 38 | Cloud Role Access Review | Are cloud role permissions reviewed regularly and revoked when stale? |
| 39 | Admin Account Isolation | Are admin accounts separate from user accounts and monitored? |
| 40 | Credential Vaulting | Are secrets (e.g. API keys, passwords) stored in secure vaults (e.g. Key Vault)? |
| 41 | SIEM Integration | Are cloud identity and access logs forwarded to the SIEM/SOC platform? |
| 42 | Federation Trust Management | Are IdP/SAML/OIDC federation trusts reviewed for security? |
| 43 | Workload Identity Governance | Are workload identities governed by lifecycle, monitoring, and policy? |
| 44 | Tenant & Environment Segregation | Is access segmented across environments (e.g. Dev, Test, Prod)? |
| 45 | IAM Exception Management | Are IAM exceptions (e.g. SSO bypass, legacy auth) documented and reviewed? |

---

## 🔹 Section 3: Application Metadata & SSO Attributes

| # | Control Name | Question & Description |
|----|----------------------------|-------------------------------|
| 46 | CMDB Registration | Has a CMDB entry been created and classified (SaaS, PaaS, etc.)? |
| 47 | Internet-Facing Classification | Is the application internet-facing or internal only? |
| 48 | Private Endpoint Support | Can the application support Private Link or private endpoints? |
| 49 | SIEM Data Connector Type | What logging integrations exist (e.g. Graph API, Syslog, REST API)? |
| 50 | Sample Logging | Can you provide sample logs or evidence of authentication events? |
| 51 | Security Use Cases | Does the app log events for data exfiltration, misuse, etc.? |
| 52 | Secrets & Certificates | Does the app use certs, API keys, or secrets, and how are they managed? |
| 53 | SSO Claims Mapping | Are SSO attributes/claims documented (e.g. roles, UPN, email)? |
| 54 | SSO Scope – Users & Devices | What types of users and devices use SSO (AIB staff, BYOD, B2B)? |
| 55 | Authentication & Provisioning Method | What method is used? (e.g. SAML with AD groups, app-based RBAC) |
| 56 | Enterprise App Type | Is the app a Gallery App (published) or Non-Gallery (custom)? |
| 57 | Parallel Sign-In Support | Can SSO run alongside existing sign-in method temporarily? |
| 58 | Access Matrix Availability | Has an access matrix been created and reviewed for this app? |
| 59 | Business / Technical Owners | Are business and technical owners recorded in CMDB/LeanIX? |
| 60 | Incident Response Workflow | Is there an IR escalation process and assigned team for the app? |
| 61 | Route to Live | Is there a defined path (Dev → Test → UAT → Prod)? |
| 62 | Data Volume & Classification | What is the estimated volume and sensitivity of processed data? |
| 63 | Data Residency & Redundancy | Where is data stored and how is availability/redundancy handled? |
