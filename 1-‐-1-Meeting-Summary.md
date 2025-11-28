**Databricks Workspace + Storage**

- Managed identity for Databricks Access Connector (per workspace / env)
    - Managed identities already created for each workspace. Databricks Access Connectors.
    - RBAC: Storage Blob Data Contributor
    - Determine if we want to split the ADLS containers into separate storage accounts as they currently share the same one.

**AB Initio (on-prem) → Azure Blob Data Landing Zone (Prod workspace)**

- Entra ID Service Principal for AB Initio data load in AIB tenant
    - Used by the on-prem AB service to authenticate to Azure.
    - RBAC: Storage Blob Data Contributor on the prod landing zone blobstorage account.

**Confluent Cloud (separate tenant) → Azure Blob / Databricks**

- Entra ID Service Principal for Confluent Sync Connector in AIB tenant
    - Only if the sync connector is a distinct deployment that needs its own identity and permissions.
    - RBAC: Storage Blob Data Contributor ideally limited to the specific containers / paths used by the sync connector.
- TBC If Required - Entra ID Service Principal for Confluent in AIB tenant
    - Used by Confluent sink / sync connectors to write to Azure Blob that Databricks reads from.
    - RBAC: Storage Blob Data Contributor (possibly scoped to the Confluent landing containers only.
    - Allows mapping of app roles / groups to Confluent topics where needed.