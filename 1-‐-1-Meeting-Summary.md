**Subject:** Remaining IAM Changes Before Production & QRadar Integration Workshop

Hi Rani,

As discussed, below is a summary of the remaining IAM-related component changes/updates we should address before moving to Production.

I also suggest we schedule a workshop next week to walk through these in detail, along with the SIEM integration with IBM QRadar.

* * *

**1. Databricks Workspace + Storage**

- **Managed identities for Databricks Access Connector (per workspace / environment)**

    - Managed identities and Databricks Access Connectors are already created for each workspace.
    - **RBAC:** `Storage Blob Data Contributor`.
- **Storage account / container structure**

    - We need to confirm whether we want to split the ADLS containers into separate storage accounts, as they currently share the same one.

* * *

**2. AB Initio (on-prem) → Azure Blob Data Landing Zone (Prod workspace)**

- **Entra ID Service Principal for AB Initio data load (AIB tenant)**

    - Used by the on-prem AB Initio service to authenticate to Azure.
    - **RBAC:** `Storage Blob Data Contributor` on the prod Data Landing Zone storage account.

* * *

**3. Confluent Cloud (separate tenant) → Azure Blob / Databricks**

- **Entra ID Service Principal for Confluent Sync Connector (AIB tenant)**

    - Required if the sync connector is a distinct deployment that needs its own identity and permissions.
    - **RBAC:** `Storage Blob Data Contributor`, ideally scoped to the specific containers/paths used by the sync connector.
- **TBC (if required) – Entra ID Service Principal for Confluent (AIB tenant)**

    - Used by Confluent sink/sync connectors to write to Azure Blob that Databricks reads from.
    - **RBAC:** `Storage Blob Data Contributor`, scoped to the Confluent landing containers only.
    - This also allows mapping of app roles/groups to Confluent topics where needed.

* * *

Let me know your availability next week, and I’ll send a workshop invite to go through these items and the QRadar integration.

Best regards,