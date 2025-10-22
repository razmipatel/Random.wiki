### 🔹 **Overall Summary**

The team made **significant progress** with the data flow, successfully validating data visibility in the workspace and confirming event ingestion from storage to the database. The next key focus areas include finalising the **autoloader configuration**, aligning **Terraform integration**, and completing the **HLD (High-Level Design)** updates for architectural approval.

* * *

### 🔹 **Key Discussion Points**

#### **1. Data Flow and Progress**

- Data ingestion from storage to the workspace and database is **working successfully**.
- Event tracking is visible, confirming integration between the data pipeline and workspace.
- **Manual table creation** by Rajesh’s team is currently used for testing; automation via a notebook job is planned.

#### **2. Autoloader Configuration**

- The **autoloader setup** is the remaining key piece.
- Responsibility likely lies with the **data engineering team (Rajesh’s team)**, with support from the current team.
- **Ownership clarification** is needed to confirm whether autoloader configuration falls within infrastructure or data engineering scope.
- **Action:** Kailas to email Rajesh’s team with a bullet-point list of required details (data schema, folder structure, expected files, etc.).

#### **3. Terraform Integration**

- Databricks **infrastructure components** (clusters, storage, networking, workspaces) were deployed via **Terraform**.
- **Internal Databricks configurations** (Unity Catalog, permissions, external storage) were done **manually**.
- **Next step:** Align these manual configurations with Terraform to ensure consistency and codification.
- Autoloader scripting appears **Python-based** and may not be supported directly by Terraform.

#### **4. Catalog and Storage Configuration**

- Two catalogs exist:

    - A **default test catalog** used for initial validation.
    - The **official landing zone catalog** (non-prod).
- Future data loads should use the **official catalog**.
- Team will verify **naming conventions** and **access permissions** to avoid confusion.

#### **5. Access and Permissions**

- Rajesh currently has **elevated privileges** for troubleshooting; these need to be **reviewed and restricted**.
- Access control will be aligned with **Entra ID groups** and least-privilege principles.
- Razmi and Carlos to validate and adjust permissions post-call.

#### **6. CRQ and Access Issues**

- Razmi to **resubmit the CRQ** cleanly for pending work.
- Team members (George and others) to **check access dependencies** for tools such as Jira, Bitbucket, and Azure networks.
- PMO escalation may be required to accelerate access provisioning.

#### **7. HLD and Architecture Updates**

- HLD requires **final updates and validation** before submission.
- Architecture diagrams being revised (by Mercedes and Kailas).
- Review targeted for **end of day today**, with finalisation **tomorrow** ahead of Thursday’s architecture call.

#### **8. Acknowledgements**

- **Venus** provided critical troubleshooting support in networking and storage, helping resolve key blockers.
- Team acknowledged her contributions as instrumental in achieving progress.

* * *

### 🔹 **Next Steps / Action Items**

| Action | Owner | Status / Notes |
| --- | --- | --- |
| Email Rajesh with detailed requirements for autoloader (data schema, folder structure, etc.) | Kailas | Pending |
| Confirm ownership of autoloader configuration | Carlos | Pending follow-up |
| Review and restrict Rajesh’s elevated access | Razmi & Carlos | Ongoing |
| Align Databricks manual configurations with Terraform code | George | Explore feasibility |
| Finalise and share HLD for review | Kailas | EOD today |
| Conduct HLD review with architecture team | All | Thursday |
| Resubmit CRQ for environment work | Razmi | In progress |
| Validate access dependencies (Jira, Bitbucket, Azure) | Build Team | Pending |
| Review catalog naming and data mapping consistency | Carlos & Rajesh | Pending |