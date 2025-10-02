### 🔑 Key Points

1. **CRQ & Firewall Rules for Tech VDIs**

    - Main focus on CRQ related to Tech VDI access to storage accounts.
    - Debate:

        - **Option 1 (preferred by some):** Allow at network level, restrict via authentication (tokens, groups, PIM).
        - **Option 2 (Priyanka’s stance):** Restrict at network level to specific private endpoint IPs.
    - Operational overhead of Option 2 discussed, but agreement reached to proceed with Priyanka’s approach for now.
    - CRQ needs updating/rejection/resubmission with the revised rules.
    - Thomas to be engaged for updates; Sachin will coordinate.
2. **Private Endpoint & Storage Accounts**

    - Chris confirmed use of **static IPs for private endpoints**, mitigating concerns about re-creation overhead.
    - Naming convention issue identified (Dev vs Non-Prod). Will be corrected.
    - Agreement to open firewall for all Tech VDIs at authentication level, and stricter access for limited users.
3. **Jenkins vs Local Script for Data Upload**

    - For now: local script approach for Phase 1/Phase 2.
    - Jenkins pipeline approach remains under discussion for production uploads.
4. **Databricks Queries & System Tables**

    - Query on system tables clarified by Milica: feature is **enabled by default**.
    - Action: Close out this open query and confirm with Milica.
    - Tomorrow’s AIB Ruby call may be unnecessary if no open issues remain.
5. **Progress Updates (Chris)**

    - Renamed Databricks and storage resources to align with naming conventions.
    - Working on deploying WebAuth workspace and private endpoints.
    - Goal: private endpoints and firewall rules in place by **end of day**, enabling Rajesh to access environment by **tomorrow**.

* * *

### 📌 Agreed Actions

- **CRQ Update:** Sachin to align with Thomas, update/reject/resubmit CRQ.
- **Priyanka Engagement:** 15-min call to clarify approach; escalate if required.
- **Firewall Rules:** Add specific static private endpoint IPs (shared in chat).
- **Milica Query:** Close out Databricks system tables query.
- **Chris:** Continue renaming/deployment tasks, create private endpoints, and share IPs.
- **Rajesh:** Expected to gain Databricks access once firewall rules are approved.