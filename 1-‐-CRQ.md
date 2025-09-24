## Change Description

This change introduces the creation and PIM enablement of **Entra ID groups** to support **role-based access control (RBAC)** for the Databricks deployment in the DNA value stream.

The groups are structured across two levels:

1. **Account-Level Groups**

    - Provide administration at the Databricks account and Unity Catalog levels.
    - Ensure clear separation of duties between account-wide administration and metastore management.
2. **Workspace-Level Groups**

    - Segregated by environment (**Production, Test, Development**) to enforce least privilege, environment isolation, and compliance with RBAC best practices.
    - Dedicated groups for Workspace Administrators, Data Engineers, and Data Scientists.

### **Entra ID Groups to be Created and PIM Enabled**

**Account-Level**

- `AZZ-RBAC-DNA-PRD-NEU-Databricks-AccountAdmin`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-MSAdmin`

**Production (PRD)**

- `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminPRD`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerPRD`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistPRD`

**Test (TST)**

- `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminTST`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerTST`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistTST`

**Development (DEV)**

- `AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminDEV`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataEngineerDEV`
- `AZZ-RBAC-DNA-PRD-NEU-Databricks-DataScientistDEV`