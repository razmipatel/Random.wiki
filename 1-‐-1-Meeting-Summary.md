### **Key Points**

1. **Unity Catalog & Metastore**

    - Confirmed that the **Metastore is per region** and linked to workspaces.
    - Unity Catalog can operate in **shared** (default) or **isolation mode**, bound to a specific workspace ID.
    - Discussion on whether to **separate Unity Catalog deployment** into its own repository for cleaner management, as it’s a central component.
2. **Permissions & Roles**

    - Grants in Unity Catalog map to Entra ID groups for granular access control.
    - Existing role mappings from another project will be reused as a starting point.
    - Need to confirm **which permissions apply to which roles**; a spreadsheet exists in SharePoint with prior mappings (worked on by Rajesh & Protiques).
3. **Storage Accounts**

    - Agreement to create a **separate storage account in the Identity subscription** for Unity Catalog.
    - Storage accounts exist per environment (Dev, Test, Non-Prod, Prod), with some automatically provisioned by Databricks in managed resource groups.
    - Need **consistent naming conventions and clear labelling** (workspace vs. landing zone vs. Unity Catalog).
    - Non-Prod will likely have a single shared storage account across Dev/Test.
4. **Networking / Private Endpoints**

    - Currently all private endpoints are in a **single /27 subnet** across environments.
    - Security concern: this setup mixes resources (workspaces, key vaults, storage accounts) and may create messy firewall rules.
    - Action: security team to review subnet design for **blast radius & compliance** before proceeding further.
5. **Development Progress**

    - Code pushed to Bitbucket; not fully tested yet.
    - Progress made on understanding deployment structure (clusters, workspaces, Unity Catalog).
    - Cluster creation is tied to workspace creation and will be added to the Terraform codebase.
    - Storage accounts to be rebuilt with **ZRS instead of GRS** replication; private endpoints recreated accordingly.
6. **Work Planning**

    - **Today’s plan:**

        - Add cluster creation to workspace module.
        - Prepare storage account in Identity subscription.
        - Rebuild storage accounts with ZRS + private endpoints.
    - Remaining major task: **Unity Catalog deployment and permissions testing**.
    - Target: functional build by **Thursday/Friday**, but timeline is **uncertain due to discovery and troubleshooting**.
7. **Team Dynamics & Meetings**

    - Agreement to **reduce unnecessary daily calls**; one stand-up per day is sufficient.
    - Additional short syncs can be ad-hoc if blockers arise.
    - Rajesh’s 10:30 call postponed to Friday—nothing new to demo yet.

* * *

### **Next Steps / Actions**

- **Chris**:

    - Implement cluster deployment with workspaces.
    - Rebuild storage accounts with ZRS + private endpoints.
    - Continue Unity Catalog module development.
- **Team**:

    - Validate subnet/security design (Sashi + Security team).
    - Confirm permission mappings (using spreadsheet in SharePoint).
    - Align on naming conventions and storage account design.
- **Lorenzo**:

    - Reschedule Rajesh’s review call to Friday.
    - Coordinate short afternoon syncs only when needed.