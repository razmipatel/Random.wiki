# Databricks HLD — IAM (Identity & Access Management)

## Executive summary

- **Identity source**: Microsoft Entra ID with **Automatic Identity Management (AIM)** as the authoritative sync to Databricks; SCIM only if AIM isn’t available. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- **Authentication**: Entra ID SSO (OIDC) for web; API automation via Entra ID tokens or PATs as appropriate. [Microsoft Learn+2Microsoft Learn+2](https://learn.microsoft.com/en-us/azure/databricks/security/auth/?utm_source=chatgpt.com)
- **Private SSO**: Front-end Private Link with a **shared `browser_authentication` private endpoint** and a **private web-auth workspace** per region/DNS zone. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)
- **Authorization**: Access granted **to groups only**; prod & tenant-wide groups are **PIM-eligible with 2-hour activations**.
- **Limits**: Per-account and per-workspace identity limits (10k users+SPNs; 5k groups). Plan group design accordingly. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/?utm_source=chatgpt.com)
- **Data-plane access**: Unity Catalog uses **Access Connector (managed identity)** for metastore and external storage. Secrets via Azure Key Vault. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities?utm_source=chatgpt.com)

* * *

## 1) Scope & assumptions

- Covers identity topics only: Entra integration, groups & RBAC, PIM, authentication flows, Private Link browser auth, Unity Catalog identities.
- Non-identity items (cluster configs, networking back ends, data lineage, etc.) are out of scope here.
- **Placeholders** are provided for subscriptions/resource groups used by the **private web-auth workspace** and related DNS.

* * *

## 2) Identity architecture

### 2.1 Identity source, sync & lifecycle

- **Authoritative IdP**: Microsoft Entra ID.
- **Directory sync**: Enable **AIM** to automatically surface **users, groups (incl. nested), and service principals** in Databricks; changes in Entra flow through without separate provisioning. If AIM is not enabled for this tenant, use **account-level SCIM**; do **not** run workspace-level SCIM in parallel. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- **Identity limits & design guardrails**: 10,000 users+SPNs and 5,000 groups per **account** and per **workspace**; max 10 layers nested groups. Prefer coarse, reusable groups to avoid limit pressure. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/?utm_source=chatgpt.com)

### 2.2 Administrative roles (Databricks)

- **Account Admins**: manage identities at account level and grant workspace access (with identity federation).
- **Workspace Admins**: add users/SPNs and manage workspace access & permissions.
- **Group Managers / SPN Managers**: manage memberships and SPN roles respectively. (Summarized from Databricks admin docs.) [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/?utm_source=chatgpt.com)

* * *

## 3) Authentication

### 3.1 User interactive sign-in (web UI)

- **Protocol**: Entra SSO (OIDC; SAML supported); MFA enforced by tenant policy. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/security/auth/?utm_source=chatgpt.com)

### 3.2 Programmatic access (automation, CI/CD)

- **Preferred**: Entra **service principal** obtains **AAD token** for Databricks (OAuth2 client credentials) and calls APIs; use PATs only when required by tooling or for workspace-scoped automation. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-prin-aad-token?utm_source=chatgpt.com)
- **Secret management**: store client secrets/credentials in **Azure Key Vault**; reference from Databricks. (Best-practice pattern; aligns with Azure guidance.)

* * *

## 4) Private SSO with Front-end Private Link

### 4.1 Browser authentication private endpoint

- Deploy **one `browser_authentication` private endpoint per region per Private DNS zone**. It services SSO callbacks for all workspaces sharing that zone; DNS creates **`.pl-auth` A records** automatically. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)

### 4.2 Private web-auth workspace (per region)

- Create a **dedicated workspace** in the region to host the browser-auth PE only (no jobs/users).
- Lock it against deletion after creation.
- **Placeholders** below capture its subscription/RG details.

**Placeholders (to be completed):**

- Subscription: `_____`
- Resource Group: `_____`
- Workspace Name: `_____`
- VNet/Subnet: `_____`
- Private DNS Zone link(s): `_____`

* * *

## 5) Authorization model (groups-first)

### 5.1 Principles

- **Grant to groups only** (not individuals).
- Separate **tenant-wide** roles from **environment** (PRD/TST/DEV) roles.
- **Prod & tenant-wide groups** are PIM-eligible with **2-hour activation**; non-prod may have longer windows if required.

### 5.2 Group catalog (from your email)

> 
> *Purpose-aligned Entra groups; Databricks permissions & UC policies will be bound to these groups. Add Object-Level ACL/UC mappings in the detailed LLD.*

| Scope | Group (Entra) | Purpose | PIM Setting | Assignment | Notes |
| --- | --- | --- | --- | --- | --- |
| **Tenant-wide** | `AZZ-RBAC-Databricks-AccountAdmins` | Databricks **Account Admins** | **2h** eligible | Assigned to small admin set | Break-glass excluded from PIM |
|  | `AZZ-RBAC-Databricks-MetastoreAdmins` | **Unity Catalog Metastore Admins** | **2h** eligible | Data platform SREs | Metastore scoped |
| **Production (PRD)** | `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminPRD` | Workspace Admins (PRD) | **2h** eligible | Platform team | No direct data-write in prod for interactive users |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerPRD` | Data Engineering role (PRD) | **2h** eligible | Data Eng | UC grants control writes |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistPRD` | Data Science role (PRD) | **2h** eligible | DS | Read/compute as per UC |
| **Test (TST)** | `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminTST` | Workspace Admins (TST) | *Recommend 4–8h* | Platform team | Placeholder—confirm |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerTST` | Data Engineering (TST) | *Recommend 8h* | Data Eng |  |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistTST` | Data Science (TST) | *Recommend 8h* | DS |  |
| **Development (DEV)** | `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminDEV` | Workspace Admins (DEV) | *Recommend 8–12h* | Platform team |  |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerDEV` | Data Engineering (DEV) | *Recommend 8–12h* | Data Eng |  |
|  | `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistDEV` | Data Science (DEV) | *Recommend 8–12h* | DS |  |

> 
> If you’d like, I can drop the exact GUIDs from the email into this table.

### 5.3 PIM configuration profile (Entra ID)

- **Scope**: Assign PIM to the Entra groups above.
- **Eligibility**: All **tenant-wide** and **PRD** groups are **eligible** (not permanent).
- **Activation duration**: **2 hours** (hard cap) for tenant-wide and PRD; justification & ticket ID required; require MFA on activation; require Azure AD conditional access compliant device.
- **Approval**: At least one approver from platform security for tenant-wide groups; workload owners for PRD.
- **Notifications & audit**: Activation/deactivation alerts to Security Ops and Platform mailbox; quarterly access reviews for all privileged groups.
- **Break-glass**: Two cloud-only accounts, excluded from CA & PIM, stored in CyberArk; quarterly tested.

* * *

## 6) Databricks workspace authorization bindings (summary)

- **Workspace Admin**: mapped to `*-WorkspaceAdmin*` groups.
- **Persona/compute permissions**: cluster & SQL persona rights bound to `DataEngineer*` / `DataScientist*` groups as per LLD.
- **Unity Catalog**: Metastore Admins via `*-MetastoreAdmins`; storage access via **Access Connector** (managed identity). [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities?utm_source=chatgpt.com)

* * *

## 7) Unity Catalog identities & storage access

- **Access Connector for Azure Databricks** (system-assigned MI by default; can attach user-assigned MI).
- **Use cases**:

    1. Identity to the **metastore managed storage**;
    2. Identity to **external storage accounts** (external locations / external tables).
- **RBAC**: Grant MI roles (`Storage Blob Data Contributor`, plus queue contributor if using file events) on storage; manage data permissions in UC. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities?utm_source=chatgpt.com)

* * *

## 8) Secrets & credentials

- **Azure Key Vault** as the central store; Databricks secrets scope integrated with AKV. Rotate client secrets regularly; prefer MI over secrets where possible.

* * *

## 9) Compliance, monitoring & reviews

- **Access reviews**: Quarterly for all privileged groups; monthly for inactive identities surfaced via AIM status. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- **Token governance**: Enforce PAT policies (expiry, revocation, reporting). Prefer Entra tokens for service-to-service. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens?utm_source=chatgpt.com)
- **Audit**: Centralize Databricks admin audit logs and Entra audit logs in your SIEM.

* * *

## 10) Placeholders — subscriptions & resource groups (to fill)

- **Private Web-Auth Workspace (Region: \_\_\_\_ )**

    - Subscription: `_____`
    - Resource Group: `_____`
    - Workspace: `_____`
    - VNet/Subnet: `_____`
    - Private DNS Zone(s): `_____`
- **Production Workspace(s)**

    - Subscription(s): `_____`
    - Resource Group(s): `_____`
- **Test / Development Workspaces**

    - Subscription(s): `_____`
    - Resource Group(s): `_____`

* * *

## 11) Decisions & justifications

- **AIM over SCIM**: reduces admin overhead, supports nested groups, keeps Databricks directory in lock-step with Entra. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- **Group-only permissions**: scales within identity limits and simplifies audits. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices?utm_source=chatgpt.com)
- **2-hour PIM for PRD & tenant-wide**: enforces least privilege and minimizes risk in high-impact scopes.
- **Front-end Private Link with shared browser-auth PE**: enables private SSO across multiple workspaces/regions with a single endpoint per region/DNS zone. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)
- **Access Connector (MI) for UC storage**: eliminates long-lived secrets and centralizes authorization in Azure RBAC. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities?utm_source=chatgpt.com)

* * *

## 12) Open items / next steps

1. Confirm PIM approvers, activation justification text, and ticketing integration.
2. Validate whether non-prod PIM windows should be &gt;2h (defaults above are recommendations).
3. Populate the **subscriptions/RGs** for the private web-auth workspace(s) and each Databricks workspace.
4. Map each group to concrete **Workspace** and **Unity Catalog** permissions (LLD matrix).
5. Decide on PAT policy (allowed/denied) and monitoring thresholds.

* * *

### Sources

- Automatic identity management (AIM) & identity best practices. [Microsoft Learn+2Microsoft Learn+2](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- Identity limits. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/?utm_source=chatgpt.com)
- Front-end Private Link, `browser_authentication` PE, and `.pl-auth` DNS. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)
- Unity Catalog with Access Connector (managed identities). [Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities?utm_source=chatgpt.com)
- API auth patterns (AAD tokens vs PATs). [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/service-prin-aad-token?utm_source=chatgpt.com)

* * *

## Quick strategic prompts (for you/steering committee)

- Do we want **no-public-access** for all workspaces immediately, or stage by environment? (Impacts browser-auth rollout & DNS).
- Should PAT creation be **disabled by default** with exceptions via PIM workflow?
- Will UC **metastore admins** be separated from **workspace admins** to reduce blast radius?
- What’s the **break-glass** operational test cadence and where are recovery steps documented?