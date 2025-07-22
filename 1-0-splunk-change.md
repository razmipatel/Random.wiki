The AIB Platform team is extending Splunk Enterprise to ingest logs from Azure-based applications by deploying Splunk Indexers in Azure. These indexers leverage Azure Blob Storage via SmartStore and authenticate using System Assigned Managed Identities.

To support this architecture, each Azure VM hosting a Splunk Indexer will use its system-assigned managed identity to access the Blob storage account (sasmarstoresplttstneu001). The required Storage Blob Data Contributor role will be assigned to enable read/write access.

Purpose of the Change:
Grant appropriate Azure RBAC permissions to the indexer VMs so they can interact with the SmartStore-enabled blob storage securely and seamlessly.

Scope Details:

Subscription: sub-spl-tst-neu-001

Azure VMs:

rhsplazvt15399 (Zone 1)

rhsplazvt15650 (Zone 2)

rhsplazvt15118 (Zone 3)

Storage Account: sasmarstoresplttstneu001

Assigned Role: Storage Blob Data Contributor