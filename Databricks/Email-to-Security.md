Hi Security Team,

**TL;DR**

- Two **tenant-level** PIM groups (internet via account console): **AZZ-RBAC-Databricks-AccountAdmins**, **AZZ-RBAC-Databricks-MetastoreAdmins**.
- **Workspace-level** groups are PE-only via **Tech VDIs** (three per env: Admin, Engineer, Scientist).
- Prod admin activations will be **2h with approval** at go-live; DS/DE are **10h in non-prod**—do we keep that?
- We currently need **proxy bypass entries per workspace** (e.g., for DEV/TST); Tech VDI **restarts wipe the bypass list**—is this the expected model for DS/DE?

* * *

**Groups & PIM**

- **Tenant (internet via account console):**

    - **AZZ-RBAC-Databricks-AccountAdmins** — PIM, 2h cap in prod with approval.
    - **AZZ-RBAC-Databricks-MetastoreAdmins** — PIM, 2h cap in prod with approval.
- **Workspace (private endpoints; Tech VDIs only):**

    - **PRD:** AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminPRD / DataEngineerPRD / DataScientistPRD
    - **TST:** AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminTST / DataEngineerTST / DataScientistTST
    - **DEV:** AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminDEV / DataEngineerDEV / DataScientistDEV
- **Durations:** Admin roles PIM-enabled (2h in prod with approval). DS/DE PIM-enabled for 10h (non-prod, once per day). Looking for your steer on keeping vs tightening.

**Network posture**

- Only the **Databricks account console** (tenant level) is reachable over the internet.
- **Workspaces** are reachable only over **Private Endpoints** from **Tech VDIs**.

**Prod human access**

- Default path is **CloudBees CI/CD** (no routine human access).
- For rare cases, we’ll need either a **jump host** or to permit **CyberArk** servers through on-prem/Azure firewalls to the PE-secured workspaces.

**Proxy bypass (current pain point)**

- We’re adding each workspace URL to the **proxy bypass** list so DS/DE can reach the PE-fronted workspaces from Tech VDIs.

    - Example (DEV/TST highlighted in the screenshot):

        - `adb-1248664120956306.6.azuredatabricks.net` (DEV)
        - `adb-1645109896547958.18.azuredatabricks.net` (TST)
- When a **Tech VDI restarts, it loses the bypass list**, so users need it re-applied each time.

**Questions for Security**

1. Is the **proxy bypass per-workspace** the intended operating model for **Data Scientists/Engineers**, or should we aim for a managed, persistent approach (e.g., PAC/GPO/policy)?
2. Do you want DS/DE **10h** PIM in non-prod left as is, or reduced (e.g., **4–8h**) to tighten exposure?
3. For **ad-hoc prod** access, do you prefer a hardened **jump host** or a **CyberArk** path opened through the firewalls?
4. Looking ahead: if **FinOps** need workspace access for cost dashboards, are you comfortable enabling controlled access from **on-prem devices** (shared VDI/Edge) via **on-prem AD groups/iRequest (LG-APP)**?

Happy to jump on a quick call to align.