### **RBAC Group Naming Convention**

Service-level RBAC groups follow a standardized naming pattern to ensure consistency, traceability, and alignment with Azure subscription structures and value streams.

**Naming Pattern:**

    AZZ-RBAC-<VALUESTREAM>-<ENV>-<REGION>-<SERVICE>-<ROLE>

**Components:**

| Segment | Description | Example |
| --- | --- | --- |
| **AZZ** | Prefix identifying Azure-related security groups | `AZZ` |
| **RBAC** | Indicates the group is used for Role-Based Access Control | `RBAC` |
| **&lt;VALUESTREAM&gt;** | Three-letter abbreviation for the value stream or business area | `CRD`, `EDB`, `PAY` |
| **&lt;ENV&gt;** | Environment indicator | `DEV`, `TST`, `PRE`, `PRD` |
| **&lt;REGION&gt;** | Azure region code (optional if single region) | `NEU` |
| **&lt;SERVICE&gt;** | Target Azure service | `SQL`, `AKS`, `KV` |
| **&lt;ROLE&gt;** | Assigned role name reflecting access scope | `Admin`, `Contributor`, `Reader`, `SecretsOfficer`, `CertificatesOfficer` |