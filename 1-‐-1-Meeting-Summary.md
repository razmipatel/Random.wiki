### 🔑 Key Points Discussed

1. **Unity Catalog & Metastore**

    - A single **Unity Catalog metastore** is required **per region**.
    - The **metastore storage account** will be hosted in the **identity subscription**.
    - Only **metadata** will be stored in the metastore; **actual data** will remain in separate **data plane storage accounts** (Dev, Test, Prod).
    - Workspaces link to the Unity Catalog via the **Databricks control plane** – no need for additional private endpoints.
2. **Networking & Subnet Design**

    - Current design:

        - **Host subnet** = `/25` (≈121 IPs).
        - **Container subnet** = `/23` (larger, more IPs).
    - Concern raised:

        - Each cluster may consume **two subnets**; risk of IP exhaustion if too many clusters scale up.
        - Best practice often suggests **keeping host and container subnet sizes consistent** (both `/25` or `/23`) to avoid constraints.
    - Team’s rationale for different sizes: **containers require more IPs than VMs**, so container subnet was kept larger.
3. **Cluster & IP Consumption**

    - Estimate: up to **27–30 clusters** max, even in production.
    - Whether this design holds depends on **cluster size (small/medium/large)** and IP demand.
    - Agreement to review official Databricks documentation to confirm sizing guidance.
4. **Connectivity & Security**

    - **On-prem traffic** flows via **ExpressRoute → Azure Firewall → target services**.
    - **Secure Cluster Connectivity (SCC)** with **Private Link** is the only required path between Databricks workspaces and control plane.
    - **WebAuth Private Link Service** is used for **SSO authentication**.
    - No direct workspace-to-control-plane connections beyond SCC.
5. **Data Access via Unity Catalog**

    - **External locations** are used to link schemas in Unity Catalog to actual data in separate storage accounts.
    - Access control depends on what data is stored where:

        - Shared data → placed in shared metastore storage account.
        - Environment-specific data → placed in respective environment storage (Dev/Test/Prod).
    - Unity Catalog handles **metadata permissions**, not bulk data storage.

* * *

### ✅ Outcomes / Agreements

- The architecture generally **follows best practices**.
- Need to **validate subnet sizing strategy** with Databricks documentation.
- Confirmed:

    - **Only metadata** in Unity Catalog metastore.
    - **Actual data** remains in separate storage accounts.
    - **Connectivity to Unity Catalog is via control plane**, so no explicit endpoints needed.
- Team to **share documentation** for subnet and cluster IP allocation best practices.