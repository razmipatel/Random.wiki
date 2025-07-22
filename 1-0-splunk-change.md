Change Title:
Deployment of Azure-Based Splunk Indexing Infrastructure for Federated Search Integration

Change Description:
Purpose of the Change:
To extend the existing on-premises Splunk Enterprise deployment by provisioning critical Splunk components in the AIB Azure landing zone for enhanced log management of Azure-based applications.

Detailed Description:
This change involves provisioning three Azure VMs (rhsplazvt15399, rhsplazvt15650, rhsplazvt15118) across availability zones in subscription sub-spl-tst-neu-001, and configuring a storage account (sasmarstoresplttstneu001) with Storage Blob Data Contributor access. These VMs will host the indexing tier for Azure-generated logs, enabling the on-premises Splunk search head to perform federated queries against the data retained in Azure. This ensures scalability, data locality, and compliance within the Azure cloud environment.

Let me know if you'd like the rest of the Change Request template filled in too.