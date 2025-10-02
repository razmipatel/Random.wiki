# **Call 1: HLD vs LLD, Documentation Approach & Approval Process**

### Key Topics

- **HLD vs LLD**:

    - HLD will capture high-level architecture (IAM, Networking, Compute, etc.).
    - LLD will include technical specifics already partly defined (IP ranges, clusters, etc.).
- **Documentation Method**:

    - Use subpages for each domain (IAM, Networking, etc.) so contributors can work in parallel.
    - Once refined, roll content into the master HLD.
- **Approvals**:

    - HLD → reviewed in **CFDF**.
    - LLD → presented to **TDA, ISDF, ARB** (if architectural changes).
- **Balance**:

    - Capture existing LLD-level details in HLD for now, to avoid rework.
    - No pressure to finalise LLD immediately.

### Summary

- Team agreed on a modular documentation approach with subpages feeding into HLD.
- Approval pathway clarified: HLD lighter governance, LLD stricter governance.
- Decision to record low-level details in HLD temporarily.

* * *

# **Call 2: Databricks WebAuth Workspace, Network, Storage, and Unity Catalog**

### Key Topics

1. **WebAuth Workspace Design**

    - Purpose: Workspace used solely for authentication.
    - Hosted in **Identity Subscription**.
    - Requires VNet, but debate if host/container subnets are really needed (since no compute).
    - Private endpoint initially in **Connectivity Subscription**, moving later to **Prod Integration VNet**.
    - Chris deployed WebAuth workspace using temporary **Test IP range**.
2. **Firewall & Connectivity**

    - Firewall CRQs raised, awaiting approval from Security Architecture & Network teams.
    - Interim: Whitelisting static Tech VDI IPs (manual admin overhead).
3. **Storage Accounts & Naming**

    - Databricks-managed storage accounts not following AIB naming convention.
    - For **Unity Catalog**: strict naming + security controls required.
    - For other managed storage: document as exceptions.
    - Terraform ability to enforce naming still under investigation.
4. **Unity Catalog Placement**

    - Created in first workspace (currently “Dev”), but functions tenant-wide.
    - Risk: misleading naming if treated as Dev only.
    - Action deferred: keep as is for now, revisit placement strategy.
5. **Logging & Security**

    - System tables auto-enabled with Unity Catalog → logging available.
    - Must validate firewall, no-public-access, and integration with Key Vault.
6. **Deployment Status**

    - WebAuth workspace deployed, but one Databricks resource failed (manual deletion needed).
    - Firewall approvals blocking login.
    - IP addressing in Identity subscription needs formal allocation.
    - Frequent checkpoints agreed (Friday mornings).

### Summary

- **WebAuth workspace deployed** in Identity subscription using temporary IPs.
- **Firewall approvals are the critical blocker** for enabling access.
- **Unity Catalog**: placed in Dev for now, but needs long-term placement review.
- **Storage accounts**: strict compliance for Unity Catalog, exceptions documented for auto-generated ones.
- Next steps: firewall approval, IP allocation, Terraform naming check, and progress logging/controls.

* * *

✅ **Overall**:

- **Call 1** = governance, documentation, and approval process.
- **Call 2** = technical deep dive (Databricks WebAuth, networking, firewall, storage, Unity Catalo