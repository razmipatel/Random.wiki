### Summary

- **One Unity Catalog metastore per region** (shared by all workspaces in that region).
- The **metastore** hosts governance objects (catalogs/schemas/tables, external locations, credentials) and ties to a **managed storage account** via an **Access Connector (managed identity)**.
- Workspaces **attach** to the regional metastore to gain **centralized permissions, lineage, and data governance**.

* * *

### Policy: Single Unity Catalog per region

- **Standard**: Operate **exactly one** UC metastore in each Azure region we use.
- **Why**: Simplifies governance and lineage, avoids cross-metastore duplication, centralizes admin, and makes environment separation (PRD/TST/DEV) a **logical** concern inside UC (catalogs/schemas), not a physical one.
- **Exceptions**: Only for regulatory segregation or hard tenancy boundaries; must be approved by Security & Data Governance.

* * *

### Metastore (what it is & where it lives)

- **Function**: UC’s control plane for governance—stores the definitions of **catalogs, schemas, tables/views/functions**, **external locations**, **storage credentials**, **data masks/row filters**, and **grants**.
- **Placement**: In the **Identity subscription** (see prior section), with:

    - **Access Connector** (system-assigned MI) for storage access.
    - **Managed storage** in ADLS Gen2 (`uc-managed/`), private endpoints enabled.
- **Administration**: `AZZ-RBAC-Databricks-MetastoreAdmins` (PIM, 2-hour activation, MFA + justification). Workspace Admins are **not** Metastore Admins by default.

* * *

### Workspace attachment model

- Each Databricks **workspace in the region** is **attached** to the regional metastore.
- Attachment grants the workspace:

    - Visibility of UC objects (catalogs/schemas/tables) per permissions.
    - Ability for jobs/compute to read/write data governed by UC.
- Detaching/reattaching is controlled by Platform Admins; prod workspaces attach to **PRD** catalogs, non-prod to **TST/DEV** catalogs, enforced by group grants.

* * *

### What Unity Catalog provides to workspaces

- **Centralized authorization**: fine-grained grants (catalog/schema/table/view/function) to **Entra ID groups** only.
- **Consistent identities**: Uses Entra users, groups, and service principals (via AIM/SCIM) across all workspaces.
- **Storage abstraction**: External locations & storage credentials hide ADLS paths/keys and prefer **managed identities** over secrets.
- **Data governance**: row/column-level security (row filters, data masking), ownership & stewardship roles, default grants.
- **Lineage & audit**: end-to-end lineage across notebooks/jobs/SQL; auditable changes and access events routed to central logging.
- **Environment separation**: Logical separation by **catalogs** (e.g., `prd_*`, `tst_*`, `dev_*`) with controlled cross-catalog access.

* * *

### Regional template (fill where needed)

- **Region**: North Europe (NEU)
- **Metastore**: `uc-ms-neu-001`
- **Subscription**: `sub-identity`
- **Resource Group**: `rg-identity-uc-neu-001`
- **Access Connector (MI)**: `ac-uc-neu-001` (system-assigned)
- **Managed Storage Account**: `stiducneu001` (ADLS Gen2) → container/path `uc-managed/`
- **Attached Workspaces**: `dbw-id-dbr-neu-001`, *(add others as created)*



## TL;DR

- **Level 1 = Catalogs + Governance objects** (top-level container & access to external data).
- **Level 2 = Schemas** (folders inside a catalog that group related objects).
- **Level 3 = Data & code objects** (tables, views, volumes, functions, models).

* * *

### Unity Catalog object model — simplified

**Level 1: Catalogs (plus non-data securables)**

- **Catalogs**: Top-level containers (e.g., `prd_analytics`, `dev_sandbox`) that mirror org or lifecycle boundaries. Permissions are usually set here.
- **Non-data securables**:

    - **Storage credentials** (how UC authenticates to storage).
    - **External locations** (named pointers to storage paths).

> 
> Think: “Which big area of the lake is this, and how do we reach external data?”

**Level 2: Schemas**

- Sub-containers **inside a catalog** that group objects by project/domain (e.g., `curated`, `staging`, `ml`).

> 
> Think: “Folders within the catalog.”

**Level 3: Data & code objects**

- **Tables**: Managed (lifecycle controlled by UC) or External (data lives elsewhere; UC governs access).
- **Views**: Saved queries over tables.
- **Volumes**: Paths in object storage for files (structured or unstructured), managed or external.
- **Functions**: Reusable logic (e.g., UDFs).
- **Models**: MLflow models registered as functions for governed serving.

> 
> Think: “Actual datasets and executable artifacts your jobs use.”


# Summary (Databricks IAM – Data Landing Zone)

- **Interim model:** Grant access to **Azure Blob Storage containers** via **Entra ID (Azure AD) groups** enabled with **PIM (eligible → activate when needed)**.
- **Current resources:**

    - **Non-Prod:** `sadnalznpdneu001` (container `dna-landing-zone`) *(note: DR/secondary listed as `sadbrdnalznpdneu001`)*
    - **Prod:** `sadnalzprdneu001` (container `dna-landing-zone`)
    - Required role at data path: **Storage Blob Data Contributor**.
- **Future state:** Jenkins-driven, policy-as-code RBAC provisioning (no manual assignments), with approvals and drift detection.

* * *

## 1) Scope

Covers Databricks access to the **Data Landing Zone** Blob containers for **Dev/Test (Non-Prod)** and **Prod**, using Entra ID groups + PIM now, and CI/CD (Jenkins) later.

* * *

## 2) Resource Inventory (to be completed)

| Env | Subscription | Resource Group | Storage Account | Container | Notes |
| --- | --- | --- | --- | --- | --- |
| Non-Prod | **&lt;SUB-NP-NAME or ID&gt;** | **&lt;RG-NP-NAME&gt;** | `sadnalznpdneu001` *(plus `sadbrdnalznpdneu001` if applicable)* | `dna-landing-zone` | Assign at **container** scope |
| Prod | **&lt;SUB-PROD-NAME or ID&gt;** | **&lt;RG-PROD-NAME&gt;** | `sadnalzprdneu001` | `dna-landing-zone` | Assign at **container** scope |

> 
> **Action:** Fill in subscription and resource group names/IDs.

* * *

## 3) Entra ID Groups (with PIM)

**Naming (proposed):** `GRP-{Platform}-DLZ-{Env}-{Access}`

- *Platform:* `DBX` (Databricks)
- *Env:* `NP` (Non-Prod), `PRD` (Prod)
- *Access:* `RW` (read/write to landing container), `RO` (optional, read-only)

| Group Name | Scope (Assignment Target) | Role | PIM Settings |
| --- | --- | --- | --- |
| `GRP-DBX-DLZ-NP-RW` | `sadnalznpdneu001` → container `dna-landing-zone` | **Storage Blob Data Contributor** | **Eligible**, MFA + justification, 4–8h activation, 1 approver (Data Platform Lead) |
| `GRP-DBX-DLZ-PRD-RW` | `sadnalzprdneu001` → container `dna-landing-zone` | **Storage Blob Data Contributor** | **Eligible**, MFA + justification, 2–4h activation, 2 approvers (Data Owner + Security) |
| *(optional)* `GRP-DBX-DLZ-NP-RO` | Same as above (NP) | **Storage Blob Data Reader** | Eligible, MFA, 4–8h |
| *(optional)* `GRP-DBX-DLZ-PRD-RO` | Same as above (PRD) | **Storage Blob Data Reader** | Eligible, MFA, 2–4h |

**Membership model (now):**

- Add **Databricks service principals / workspace managed identity** and **data-engineering user groups** into the Entra ID groups above (memberships can also be PIM-eligible if desired).

* * *

## 4) Databricks Access Pattern (interim)

- **Mounts / ABFS access:** Use **workspace managed identity** *or* **service principal** as the identity that accesses storage.
- That identity becomes a **member** of the appropriate `GRP-DBX-DLZ-*-RW` group → inherits **Storage Blob Data Contributor** at **container** scope.
- For admin separation, keep **Owner** off storage accounts; restrict to platform team.

> 
> If using **Unity Catalog** and **External Locations**, prefer granting storage permissions to the **Azure Databricks Access Connector managed identity**; still manage its rights **only** via the Entra ID groups above.

* * *

## 5) PIM Policy (baseline)

- **Assignment type:** *Eligible* (not permanent active).
- **Activation controls:** MFA + business justification; require ticket ID in reason.
- **Approval:** NP (single approver), PRD (dual approver).
- **Duration:** NP ≤ 8h; PRD ≤ 4h.
- **Access reviews:** Quarterly (NP), Monthly (PRD).
- **Alerts:** Notify Security if activation &gt; 3 times/week or after-hours in PRD.

* * *

## 6) Jenkins Pipeline – Future State

**Goal:** No click-ops. All RBAC and group memberships are **code-driven**.

- **Source of truth:** IaC repo (e.g., Terraform/Bicep for Azure; directory-as-code for Entra ID groups & memberships).
- **Pipeline stages:**

    1. **Plan** – validate desired state (subscriptions, RGs, storage, role assignments).
    2. **Change Advisory** – approval gates (different approvers NP vs PRD).
    3. **Apply** – create/update **role assignments at container scope** and **group membership**.
    4. **Post-Apply** – drift check, export evidence (who/what/when) to audit store.
- **Secrets:** Stored in **Key Vault**, accessed via Jenkins credentials binding.
- **Guardrails:** Policy checks (e.g., no `Owner` on storage, role scope must be **container** not **account**, PRD requires dual approval).