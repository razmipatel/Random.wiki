**No. You do not need Private Endpoints, VNet peering or direct network connectivity between Tenant A and Tenant B simply to deploy Azure resources.**

Your GitLab Runner can deploy resources into Tenant B using **AKS Workload Identity Federation and the Azure Resource Manager (ARM) API**, provided the runner has the necessary outbound HTTPS connectivity.

The important distinction is between **management-plane connectivity** and **data-plane connectivity**.

## 1. How connectivity works

Your proposed architecture would look like this:

     TENANT A ┌─────────────────────────┐ │ AKS Cluster │ │ │ │ GitLab Runner │ │ │ │ │ Kubernetes Pod │ │ │ │ │ Service Account │ └───────────┬─────────────┘ │ │ HTTPS 443 ▼ ┌─────────────────────────┐ │ Microsoft Entra ID │ │ │ │ login.microsoftonline │ │ .com │ │ │ │ Token Exchange │ │ Against Tenant B │ └───────────┬─────────────┘ │ │ Access Token ▼ ┌─────────────────────────┐ │ Azure Resource Manager │ │ │ │ management.azure.com │ └───────────┬─────────────┘ │ │ Azure RBAC ▼ TENANT B ┌─────────────────────────┐ │ Azure Subscription │ │ │ │ Managed Identity │ │ │ │ Azure Resources │ └─────────────────────────┘ NO VNET PEERING REQUIRED NO PRIVATE ENDPOINT REQUIRED

The GitLab Runner does not need a network connection to Tenant B's VNet.

It authenticates against Entra ID and uses the ARM endpoint to deploy infrastructure.

Microsoft explicitly supports cross-tenant AKS workload identity. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/workload-identity-cross-tenant?utm_source=chatgpt.com "Configure cross-tenant workload identity on Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Learn"))

## 2. What network connectivity is required?

Your AKS deployment pods in Tenant A need outbound HTTPS connectivity to the following endpoints.

| Destination | Port | Purpose | Required |
| --- | --- | --- | --- |
| `login.microsoftonline.com` | 443 | Exchange Kubernetes OIDC token for an Entra access token in Tenant B | Yes |
| `management.azure.com` | 443 | Deploy Azure resources through ARM | Yes |
| AKS OIDC issuer URL | 443 | Entra ID must be able to retrieve and validate issuer signing keys | Issuer must be reachable by Entra |
| GitLab Dedicated instance | 443 | Runner communicates with GitLab | Yes |
| Azure resource private endpoints | 443 or service-specific | Access private data-plane services | Only when needed |

The AKS OIDC issuer doesn't require a private network connection between the tenants. Microsoft Entra validates the issuer and its signing keys through the published OIDC endpoint.

Microsoft documents the workload identity outbound requirement for `login.microsoftonline.com`. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/outbound-rules-control-egress?utm_source=chatgpt.com "Outbound Network and FQDN Rules for Azure Kubernetes Service (AKS) Clusters - Azure Kubernetes Service | Microsoft Learn"))

### What if you're using Azure Firewall?

If your AKS cluster routes outbound traffic through Azure Firewall, you need to permit the required destinations.

For example:

- `login.microsoftonline.com`
- `management.azure.com`
- Your GitLab instance and any other deployment dependencies

You can use appropriate Azure service tags or FQDN-based firewall rules, depending on your network architecture.

## 3. When would you need Private Endpoints?

This depends on what you're deploying.

Consider these scenarios:

| Deployment scenario | Private connectivity needed from GitLab Runner? |
| --- | --- |
| Create a resource group | No |
| Deploy a virtual machine using ARM | No |
| Deploy an Azure Storage account | No |
| Deploy an Azure Key Vault | No |
| Deploy an AKS cluster using ARM | No |
| Deploy Azure SQL Database infrastructure | No |
| Upload files into a private Storage account | Yes |
| Read or write secrets in a private Key Vault | Yes |
| Connect directly to an Azure SQL Database using a private endpoint | Yes |
| Deploy Kubernetes workloads to a private AKS API server | Yes, private network access to that API server |

**The distinction:** Creating an Azure resource through ARM doesn't normally require connectivity to the resource's private endpoint.

However, accessing the deployed resource's data plane may require private network connectivity.

For example, deploying a Key Vault through Bicep uses ARM. Subsequently writing secrets into that Key Vault with `az keyvault secret set` uses the Key Vault data plane, which must be reachable under its network restrictions.

## 4. What if Tenant B uses Private Endpoints?

Microsoft supports Private Endpoints across different Microsoft Entra tenants.

You could create a Private Endpoint within Tenant A's VNet pointing directly to an appropriate Azure PaaS resource in Tenant B.

This requires the resource owner in Tenant B to approve the connection and correct private DNS configuration.

Importantly, you would not need a Private Endpoint in both tenants, nor would you necessarily need VNet peering.

Microsoft documents this architecture here:

([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/networking/guide/cross-tenant-secure-access-private-endpoints?utm_source=chatgpt.com "Cross-tenant Secure Access to Apps by Using Private Endpoints - Azure Architecture Center | Microsoft Learn"))

There is also a separate Azure Resource Manager Private Link capability. However, it has specific limitations, including unsupported AKS scenarios and restrictions concerning multi-tenant management. I would not introduce it into your design unless Tenant B explicitly requires private ARM management access. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/create-private-link-access-portal?utm_source=chatgpt.com "Create private link for managing resources - Azure portal - Azure Resource Manager | Microsoft Learn"))

* * *

## 5. My recommendation for your GitLab architecture

For the initial implementation, I would use:

| Component | Recommendation |
| --- | --- |
| GitLab Runner | AKS Kubernetes executor in Tenant A |
| Authentication | AKS Workload Identity Federation |
| Deployment identity | User-assigned managed identity in Tenant B |
| Federated credential | AKS OIDC issuer from Tenant A |
| Authorisation | Azure RBAC scoped to resources in Tenant B |
| Network connectivity | Outbound HTTPS 443 |
| Private Endpoints | Not required for management-plane deployments |
| VNet peering | Not required |
| Service Bus | Not required |

This gives you a relatively simple, credential-free cross-tenant deployment architecture.

### One important consideration

**Are you planning to deploy only Azure infrastructure using Terraform/Bicep, or will the GitLab Runner also deploy applications into AKS clusters in Tenant B?**

This makes a significant architectural difference.

- **Terraform/Bicep provisioning infrastructure:** The ARM API is generally sufficient, without cross-tenant private networking.
- **Deploying applications into private AKS clusters in Tenant B:** The GitLab Runner needs network connectivity to the private Kubernetes API endpoint.

If your objective is to deploy into private AKS clusters in Tenant B, we should look at the networking architecture separately because federation solves authentication, but not private network connectivity.