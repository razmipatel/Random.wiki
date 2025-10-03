# **Subscription naming convention **

&lt;Short Company Name&gt;-&lt;Environment&gt;-&lt;Region&gt;-sub-&lt;Business Unit&gt;-&lt;Unique Number XXX&gt; 

- Example: Connectivity subscription in the Platform MG:

leo-prd-gbl-sub-connectivity-pf-001 

- Example: UK South Production Landing Zone in the Official Sensitive MG:

leo-prd-uks-sub-landingzone-os-001 

RBAC Security Group Naming Conventions:  

&lt;Resource Name&gt;-&lt;Azure Role&gt; 

- Example: Owner group for Connectivity subscription in UK South region:

leo-prd-gbl-sub-connectivity-pf-001-owner

# **Subscription Model**

The subscription and management group model follows Microsoft’s Cloud Adoption Framework (CAF) Enterprise Landing Zone (ELZ) architecture. It ensures clear separation of platform, shared services, and value stream workloads.

The structure is organised under the Tenant Root Group, with independent layers for platform services and value stream landing zones. This provides cost management, policy enforcement, and least-privilege Role Based Access Control (RBAC) aligned to environment.

### Management Group Hierarchy

- **Tenant Root Group (AIB Tenant)**

    - **mg-platform (Platform Management)**

        - mg-connectivity → sub-connectivity
        - mg-identity → sub-identity
        - mg-management → sub-management
    - **mg-landingzones (Value Stream Landing Zones)**

        - Each value stream contains six subscriptions:

            - Sandbox (sub-xxx-sbx-neu-001)
            - Development (sub-xxx-dev-neu-001)
            - Test (sub-xxx-tst-neu-001)
            - QA (sub-xxx-qat-neu-001)
            - Pre-Production (sub-xxx-pre-neu-001)
            - Production (sub-xxx-prd-neu-001)
        - Value stream management groups (e.g., mg-crd, mg-dna, mg-edb, etc.)
    - **mg-aib (ELZ root group)**

### Platform Subscriptions

- **Connectivity Subscription**

    - Central hub networking (VNets, Azure Firewall, VPN/ExpressRoute).
    - DNS Private Zones for name/service resolution.
- **Identity Subscription**

    - Core identity infrastructure (e.g., AD DS if required, Azure Key Vault for platform secrets).
- **Management Subscription**

    - Centralised monitoring and automation (Azure Monitor, Log Analytics).

### Landing Zone Subscriptions

Each value stream has a dedicated set of six environment subscriptions, pre-configured with governance, policy, and security controls:

- Sandbox → Sandbox environment.
- Development → Development environment.
- Test → Testing environment.
- QA → Validation environment.
- Pre-Production → Staging aligned to production.
- Production → Business-critical workloads.

* * *

# **IAM and RBAC Model**

Authorization within AIB’s Azure environment is structured to ensure secure and controlled access to resources, following the principle of least privilege. RBAC roles are consistently applied at management group, subscription, and resource group levels.

## Subscription-Level Groups (Automated)

- Automatically created during subscription deployment via Terraform pipelines.
- Standardised across all subscriptions to enforce a consistent IAM baseline.
- Groups created:

    - AZZ-RBAC-&lt;subscription&gt;-Owner
    - AZZ-RBAC-&lt;subscription&gt;-Contributor
    - AZZ-RBAC-&lt;subscription&gt;-Reader
- Assigned to Azure built-in roles (Owner, Contributor, Reader) at subscription scope.

**Automation Reference**

- Terraform subscription deployment code: *[link to repo]*
- Jenkins pipeline → Azure subscription deployment

* * *

## Service-Level Groups (Manual Process)

- Not part of the subscription deployment pipeline.
- Created separately through change request by the Identity Management Team.
- Provide workload-specific access aligned to Azure built-in or custom roles.

* * *

## Administrative RBAC

There are two levels of administrative users within this RBAC design:

- **ELZ Admins** → Administrative users with broad control across the entire landing zone.
- **Platform Admins** → Administrators with specific access to platform services (e.g., networking, identity, management).

* * *

## Management Entitlements

Tier 0 entitlements are restricted to critical roles:

- Granted only to AIB-governed privileged accounts protected by **CyberArk**.
- Governed by **SailPoint** for certification and lifecycle management.
- Managed through **PIM** for just-in-time (JIT) elevation.

Only privileged accounts (e.g., `AZZ_12345@aibms.ie`) can be assigned these entitlements.

* * *

## Defined Role Areas

AIB recognises three main role areas:

- **Admin** → Elevated rights to manage the ELZ platform, LZs, or workloads.
- **User** → Access for day-to-day workload operation.
- **Billing** → Access to cost management tooling for financial operations.

* * *

## Custom Roles

- Custom roles are **not used** unless strictly unavoidable.
- This avoids complexity and ensures compliance with CIS benchmarks and regulatory requirements.

* * *

## Examples of Service-Level RBAC Groups

| **RBAC Group** | **Role Assignment** | **Scope** | **Service** | **Purpose** |
| --- | --- | --- | --- | --- |
| AZZ-RBAC-CRD-DEV-NEU-SQL-Admin | SQL Server Admin | Development subscription in CRD value stream | Azure SQL | Full administrative control of SQL server instance. |
| AZZ-RBAC-EDB-PRD-NEU-SQLMI-DBContributor | SQL DB Contributor | Production subscription in EDB value stream | Azure SQL Database | Provision/manage SQL DBs without full admin rights. |
| AZZ-RBAC-PAY-PRE-NEU-SQL-DBReader | SQL DB Reader | Pre-production subscription in PAY value stream | Azure SQL Database | Read-only access for auditing/reporting. |
| AZZ-RBAC-CRD-DEV-NEU-AKS-Admin | AKS Cluster Admin | Development subscription in CRD value stream | AKS Cluster | Full administrative rights for AKS clusters. |
| AZZ-RBAC-TST-NEU-KEYVAULT-Admin | Key Vault Admin | Test subscription in EDB value stream | Key Vault | Manage vaults, secrets, certificates, and keys. |
| AZZ-RBAC-CRD-DEV-NEU-KV-SecretsOfficer | Key Vault Secrets Officer | Development subscription in CRD value stream | Key Vault | Restricted to secrets management only. |
| AZZ-RBAC-CRD-DEV-NEU-KV-CertificatesOfficer | Key Vault Certificates Officer | Development subscription in CRD value stream | Key Vault | Restricted to certificates management only. |
| AZZ-RBAC-CRD-DEV-NEU-KV-Reader | Key Vault Reader | Development subscription in CRD value stream | Key Vault | Read-only access. |