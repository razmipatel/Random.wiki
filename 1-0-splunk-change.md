Deployment of Azure-Based Splunk Indexers with Managed Identity for SmartStore Blob Access

Change Description:
Purpose of the Change:
To enhance the on-premises Splunk Enterprise architecture by integrating Azure-hosted indexers that leverage secure blob storage via managed identities.

Detailed Description:
This change provisions a three-node indexer tier in Azure using VMs (rhsplazvt15399, rhsplazvt15650, and rhsplazvt15118) within subscription sub-spl-tst-neu-001. The indexers will use Azure Blob Storage (sasmarstoresplttstneu001) for SmartStore, with access controlled via Azure Active Directory-managed identities.

Two identity-based authentication methods are supported:

System-assigned managed identity bound to each VM.

User-assigned managed identity associated with the registered application and its client secret.

This approach aligns with Microsoft's recommended best practice for securing remote storage access and ensures centralized control and compliance within the Azure environment. Logs ingested from Azure-based applications will be retained in Azure, with on-premises search heads querying indexed data via federated search.


