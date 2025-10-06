### **Key Updates**

- **Unity Catalog Module Progress**

    - Chris is building a Terraform submodule for Unity Catalog, including prerequisites and configuration.
    - Testing ongoing in his lab; functionality confirmed but pending clarity on exact configuration needs.
    - Concern raised: Unity Catalog placement and configuration could delay progress if not clarified.
- **Storage Accounts & Containers**

    - Discussion on separating **non-prod** (Dev/Test) and **prod** storage accounts.
    - Agreement that:

        - Non-prod will host **Dev & Test** containers.
        - Prod will have its own storage account with **Prod-only** container(s).
    - Clarified that automatically created storage accounts (Databricks-managed) will exist alongside custom accounts for data segregation.
    - Action: Chris to share storage account names for documentation.
- **Unity Catalog Location**

    - Ongoing debate about whether Unity Catalog should reside in the **Identity subscription** (like WebAuth).
    - Rationale: It’s an IAM component managing permissions, so it should sit in Identity subscription for consistency and resilience.
    - General agreement to proceed with this design, pending expert confirmation.
    - Chris suggested consulting Muhammad or a Databricks SME (e.g., Camille from Avanade) for validation.
- **Networking / IP Addressing**

    - Issue with **WebAuth workspace** subnets:

        - Current setup uses large subnets (e.g., /23, /25), which is wasteful since the workspace doesn’t host clusters.
        - Proposal: request much smaller ranges (e.g., /28) for WebAuth workspace in the Identity subscription.
        - Larger ranges can then be reallocated to the Test workspace, which needs more IPs.
    - Agreement to document and request this change formally.
- **Configuration Requirements**

    - Public network access must be **disabled** for storage accounts.
    - **Private endpoints** required.
    - **GRS-LRS replication** to be enabled.
- **Next Steps**

    - Chris to continue Unity Catalog implementation under current assumptions.
    - Sachin to request revised IP address ranges (/28) for WebAuth workspace.
    - Team to update architecture documentation with:

        - Storage account names (Landing Zone, Data Plane, Unity Catalog).
        - Container structure (Dev, Test, Prod).
        - Networking changes and design assumptions.
    - CRQ already raised and updated for related work.
    - Follow-up catch-up meeting scheduled for 2:30–3:00 PM.

* * *

✅ **Overall Direction**:

- Proceed with Unity Catalog in Identity subscription, private endpoints enforced, and revised IP subnetting for WebAuth.
- Await SME confirmation (Muhammad/Camille) but continue development/testing in parallel.