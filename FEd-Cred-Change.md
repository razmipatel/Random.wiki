1. Overview
Change Title: Configure Federated Credentials for AKS Workloads to Access Azure Key Vault

CR Number / Reference ID: [To be filled by Change Manager]

Requestor Name / Team: [Your Team]

Change Owner: [Your Name]

Environment: EDB-DEV, EDB-TST, PES-DEV, PES-TST

2. Change Description
Purpose of the Change:
To securely enable AKS workloads to access Azure Key Vaults using managed identities and federated identity credentials within the same subscription.

Detailed Description:
Federated credentials will be created for specific Kubernetes Service Accounts in each environment's AKS cluster. Each credential will allow the workload to authenticate as a managed identity and perform Key Vault operations.

3. Federated Credential Details Per Environment
🔹 EDB-DEV
AKS Cluster: aks-edb-lz-dev-neu-001

Managed Identity: azurekeyvaultsecretsprovider-aks-edb-lz-dev-neu-001

Key Vault: kvedblzdevneu001

Federated Credential:

Scenario: Kubernetes Service Account

Cluster Issuer URL: https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/aks-edb-lz-dev-neu-001

Namespace: edb-dev

Service Account: kv-access

Audience: api://AzureADTokenExchange

Name: kv-fedcred-edb-dev

🔹 EDB-TST
AKS Cluster: aks-edb-lz-tst-neu-001

Managed Identity: azurekeyvaultsecretsprovider-aks-edb-lz-tst-neu-001

Key Vault: kvedblztstneu001

Federated Credential:

Scenario: Kubernetes Service Account

Cluster Issuer URL: https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/aks-edb-lz-tst-neu-001

Namespace: edb-tst

Service Account: kv-access

Audience: api://AzureADTokenExchange

Name: kv-fedcred-edb-tst

🔹 PES-DEV
AKS Cluster: aks-pes-lz-dev-neu-001

Managed Identity: azurekeyvaultsecretsprovider-aks-pes-lz-dev-neu-001

Key Vault: kvpeslzdevneu001

Federated Credential:

Scenario: Kubernetes Service Account

Cluster Issuer URL: https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/aks-pes-lz-dev-neu-001

Namespace: pes-dev

Service Account: kv-access

Audience: api://AzureADTokenExchange

Name: kv-fedcred-pes-dev

🔹 PES-TST
AKS Cluster: aks-pes-lz-tst-neu-001

Managed Identity: azurekeyvaultsecretsprovider-aks-pes-lz-tst-neu-001

Key Vault: kvpeslzstneu001

Federated Credential:

Scenario: Kubernetes Service Account

Cluster Issuer URL: https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/aks-pes-lz-tst-neu-001

Namespace: pes-tst

Service Account: kv-access

Audience: api://AzureADTokenExchange

Name: kv-fedcred-pes-tst

