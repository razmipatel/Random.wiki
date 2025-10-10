### **Weekly Design Call – Summary**

- **Identity HLD** reviewed by Frank; only minor updates needed.
- **Purview Subscription**:

    - New subscription planned (West Europe due to policy restrictions).
    - Managed by Cloud Ops; will sit under MG landing zones.
    - Funding from Microsoft for OneDrive scans.
- General discussion on Azure outage (Front Door downtime).
- Other streams: SailPoint has limited progress; Splunk on hold; AIB LLD approved.
- Connectivity and DNS changes under review; awaiting updates.

* * *

### **Databricks Deployment Call – Summary**

- **Deployment approach**: Fast-track → building directly in DNA Prod subscription (dev/test inside prod).
- **WebAuth Workspace & Unity Catalog**:

    - Needed for SSO and metadata management.
    - Proposal to place them in **Identity subscription** for reuse across regions/subscriptions.
    - Debate: Andy Duggan questioned whether these should sit in workload vs. platform subs.
    - Security review requested; Databricks SMEs (Camille, consultants) support Identity placement.
- Decision to document **Option A (Identity subscription)** vs **Option B (Workload subscription)** with pros/cons.
- Outstanding issues: Terraform/Jenkins pipeline fixes; deployment dependencies still being resolved.