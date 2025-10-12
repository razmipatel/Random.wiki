https://learn.microsoft.com/en-us/azure/governance/service-groups/create-service-group-portal

https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-optimization

https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-copilot-ai-security

- **PingID** — Workforce multi-factor authentication (MFA) service from Ping Identity used for strong user verification and step-up for privileged actions (e.g., PIM activation).
- **PingFederate** — Federation server from Ping Identity that provides SSO via SAML, OAuth 2.0 and OIDC; used to federate AIB identities (incl. AZZ accounts) to Microsoft 365/Azure and selected SaaS.
- **Cross-Tenant Access (Entra ID)** — Inbound/outbound trust settings governing B2B collaboration, default/partner-specific policies, and enforcement of Conditional Access for external users.
- **B2B Guest** — External identity invited into AIB’s tenant; governed by Cross-Tenant Access, Conditional Access and RBAC; not eligible for Tier-0 or Prod Tier-1 roles.
- **Workload Identities (Entra)** — Identities for apps and services (Service Principals and Managed Identities) with policy controls (e.g., Conditional Access for workloads) and risk signals.
- **Conditional Access (CA)** — Policy engine in Entra ID enforcing controls (e.g., MFA, compliant device, location) before issuing tokens; supports user and workload identities.
- **Continuous Access Evaluation (CAE)** — Entra capability that reevaluates access in near real-time on critical events (e.g., password reset, account disablement, network change).
- **Password Hash Synchronisation (PHS)** — Syncs password hash from on-prem AD to Entra ID; enables cloud authentication and Seamless SSO without ADFS.
- **Pass-through Authentication (PTA)** — Validates user passwords against on-prem AD through lightweight agents; passwords are not stored in the cloud.
- **Seamless SSO (SSO)** — Signs users in automatically on corporate devices connected to the network when using PHS/PTA; reduces credential prompts.
- **Privileged Access (AZZ Accounts)** — Distinct, synced admin identities (AZZ\_) used for elevated operations; sessions brokered via CyberArk and elevation controlled by PIM.
- **Break-glass Account** — Cloud-only Global Administrator excluded from CA; used solely for tenant recovery; stored and rotated in CyberArk.
- **Key Vault (Azure)** — Managed secret, key and certificate store; default location for application secrets with RBAC-based access.
- **Event Hub (Azure)** — Streaming service used to export logs (e.g., Sign-in/Audit) from Log Analytics to SIEM (QRadar) for long-term retention and correlation.
- **Management Group (MG)** — Hierarchical container above subscriptions to apply RBAC and Policy at scale; aligns with CAF enterprise-scale design.