 2. Change Description
Purpose of the Change:
Enable Azure Kubernetes Service (AKS) workloads to securely access Azure Key Vault within the same subscription using federated identity authentication.

Detailed Description:
This change will create federated credentials in Azure to link Kubernetes service accounts in each AKS cluster to pre-existing Managed Identities. This allows secure workload authentication to Azure Key Vaults.