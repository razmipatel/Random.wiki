1) Azure RBAC – Assigning roles (human & non-human)
•	Consistent, least-privilege access at MG/sub/RG/resource scopes.
•	Built-in roles only, assignment workflow through Entra Groups
•	Role request (Remedy CRQ), business justification, scope details.
•	Role assignment through group, expiry (if temporary access).
•	No direct assignments
•	Azure RBAC best practices & steps; built-in roles. https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices

2) Azure RBAC – Group model & naming
•	Management using role-assignable groups with PIM for human access.
•	Naming must follow ELZ standards - AZZ-RBAC-<Subscription>-<Environment>-<Region>-<Workload>_<Role>).
AZZ-RBAC-EDB-DEV-NEU-SQl-DBAdmin = SQL DBadmin role assigned to SQL Servers in the EDB value stream, Dev environment, North Europe region. 
•	All human access to Azure uses role-assignable groups; ownership limited to AIB-SP-Deployment-Identity SPN.
•	Access Reviews are performed quarterly.
•	Refs: Use Entra groups to manage role assignments.
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept

3) PIM for Entra roles & Azure RBAC resource groups
•	JIT elevation, approvals, MFA, audit.
•	Entra ID Built-in roles + Entra ID Groups for Azure RBAC resource roles
•	PIM settings (MFA on activation, ticket/justification, notifications)
•	Tier 0 + Tier 1 Production workloads – 2 hours with justification and approval. MFA (Step up with Ping MFA)
•	Tier 1 Non-Production workloads – 10 hours with justification only. MFA (Step up with Ping MFA)
•	PIM overview; PIM for Azure RBAC integration; configure role settings; access reviews. https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure 
4) Workload identities
•	User Assigned Managed Identities (UAMI & System Assigned Managed Identities (SAMI)
•	Federated Identity Credentials for CI/CD & cross-cloud.
•	Scope: UAMI for compute; Federation for GitHub/Azure DevOps/AKS/OIDC.
•	Links to secrets management and AKS/Key Vault Federated Credentials
•	Owner: IDM and Platform Teams. Link to M4ServicePrincipals Excel sheet.
•	Managed Identities for Azure – https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview 
•	Workload identity federation concepts - https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation
•	Flexible Federated Identity Credentials - https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-flexible-federated-identity-credentials

•	

5) Conditional Access – Workload Identities & B2B users
•	Risk-based controls on app/service-principal sign-ins and B2B access.
•	CA policies targeting Workload identities - Entra Group “xxx”, locations, risk level.
•	CA policies targeting B2B users - Entra group for “All <partner> Users”, compliant device, MFA authentication.
•	CA for Workload Identities - https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity

6) Sign-in logs, KQL troubleshooting & alerting
•	Standard guides for permission errors, token issues, and sign-ins.
•	SigninLogs, users, managed identities, service principals. Audit logs; KQL library; LA workspaces; 
•	QRader configuration – RACI for monitoring, alerts, etc
•	Sign-in logs overview; Service principal sign-in logs; KQL table references; analyzing logs in Log Analytics. https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins
•	Entra Audit Logs - https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs

7) B2B/External collaboration & Cross-tenant access
•	Control partner access with Entra ID guest-mapped groups, guest invite process.
•	Cross-tenant access settings (inbound/outbound)
•	External collaboration policies (inviter roles, domain allow/deny, guest restrictions)
•	Access Reviews – B2B lifecycle management. 
•	Business Owners per organisation. 
•	No privileged role assignments to guests; quarterly access reviews.
•	External Identities – B2B Collaboration / Cross Tenant - https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview 
8) AKS identity & RBAC
•	Authorise cluster access using Azure RBAC for K8s; workloads authenticate to Azure using Entra.
•	Cluster created, Azure RBAC, map Entra groups to roles, Workload ID enablement, least-privileged data-plane roles.
•	K8s RBAC mapping to Entra Groups to mitigate custom RBAC roles in Azure.
•	Owner: IDM and AKS Platform Teams
•	AKS Workload ID overview;;. https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview
•	AKS identity concepts - [Identity and access management considerations for AKS - Cloud Adoption Framework | Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/app-platform/aks/identity-and-access-management)
•	Azure RBAC for K8s authorization https://learn.microsoft.com/en-us/azure/aks/manage-azure-rbac
Kubernetes RBAC with Entra ID -  https://learn.microsoft.com/en-us/azure/aks/azure-ad-rbac
9) SQL access with Entra authentication
•	Auth & role-based DB access for Azure SQL/MI.
•	Entra admin at server; DB users from Entra groups; RBAC mapping; token auth for apps/MI; break-glass SQL admin?
•	Configure Entra auth for Azure SQL; Entra auth overview; client app guidance. https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-configure

10) VM access (Linux) 
•	Require MX account
•	iRequest for Centrify access
•	iRequest for password reset
•	Accessed through CyberArk.
•	Links to Wiki…

12) Troubleshooting permissions (RBAC/PIM/CA)
•	Check role at scope, PIM eligibility/activation, effective access, CA results in SigninLogs, KQL, etc..
•	RBAC assignment steps - https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-steps
•	Sign-in Error Codes - https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes 
•