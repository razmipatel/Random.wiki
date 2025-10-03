### **Key Updates & Progress**

- **Connectivity:** Confirmed working; now moving focus to configuration.
- **Unity Catalog:**

    - Ongoing discussion about where the **metastore should reside** (shared workspace vs. dedicated workspace).
    - Chris is building the **Terraform submodules** for Unity Catalog, clusters, compute, permissions, groups, schemas, and volumes.
    - Current approach: build the code framework first; final design decision will determine exact placement.
    - Need clarity from Mohammed and Sachin (both absent today) — decision to be finalized Monday.
- **Workspace & Storage Accounts:**

    - Storage accounts may need **recreation** (due to geo-location and dependencies).
    - Destroy/recreate cycle may impact **private endpoints**.
    - CRQ status for workspace deployment needs confirmation (possibly needs a new CRQ if window expired).
- **Cluster Configuration:**

    - Still pending; unlikely to be completed today.
    - Priority is **storage accounts** (most disruptive), then framework for Unity Catalog.
- **Diagnostic Logging:**

    - Raised as missing by Anthony.
    - Chris clarified **logging to Log Analytics** is already built into deployment templates.
    - May need further validation on **granular settings**.
    - Tagging not critical for logging, more relevant for billing/cost monitoring.

* * *

### **Design Considerations**

- Unity Catalog should not be tied to dev workspaces — it’s a **shared regional component**.
- Possible location: **shared “web auth” workspace in identity subscription**.
- Subscription boundaries mostly matter for billing/RBAC, not environment isolation.
- Team aligned on avoiding shared services in dev/prod-specific workspaces.

* * *

### **Next Steps**

1. **Chris**

    - Continue Terraform development: focus on storage accounts, then Unity Catalog framework.
    - Validate diagnostic logging settings.
    - Confirm CRQ status with Ops.
2. **Team**

    - Revisit Unity Catalog **design decision** on Monday with Mohammed & Sachin present.
    - Validate best practice docs on Unity Catalog placement (Razmi saved reference to SharePoint).
    - End-of-day sync between Chris and Lorenzo to check progress.
3. **Future Work**

    - Configure Unity Catalog (once placement confirmed).
    - Deploy clusters and compute.
    - Review logging/monitoring strategy once base infra stabilizes.

* * *

✅ **Overall:** Progressing well with Terraform modules. Design decision on Unity Catalog placement is the key blocker until Monday. Focus today and over the weekend will be on storage accounts and framework completion.