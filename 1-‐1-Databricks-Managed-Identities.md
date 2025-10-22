The distinction between the **Databricks Managed Identity (DBMI)** and the **Azure Databricks Access Connector (ADAC)** is subtle but **strategically important** for security and architecture design. Let’s break it down clearly.

* * *

## 🔹 Summary (Key Difference)

| Feature | **Databricks Managed Identity (DBMI)** | **Azure Databricks Access Connector (ADAC)** |
| --- | --- | --- |
| **Purpose** | Used by the *Databricks control plane* to access resources in your Azure subscription (e.g., to provision VMs, read/write to storage accounts, etc.) | Used by *Databricks users or workloads* (within the workspace) to securely access data in external Azure resources (e.g., ADLS Gen2, Key Vault) |
| **Scope** | Workspace-level system identity (infrastructure operations) | User/workload-level identity (data access operations) |
| **Configured in** | Managed by Azure Databricks internally, visible under “Managed identity” in the Databricks workspace resource in Azure Portal | Created manually by you as a standalone resource (`Microsoft.Databricks/accessConnectors`) and assigned to the workspace |
| **Used by** | Azure Databricks backend and jobs that interact with Azure APIs | Unity Catalog, Databricks clusters, SQL Warehouses, or notebooks using identity passthrough |
| **Typical RBAC Role Assignments** | Contributor/Reader roles to required Azure resources for provisioning or monitoring | Storage Blob Data Contributor, Key Vault Secrets User, etc. on data resources |
| **Authentication Flow** | System-to-Azure-resource | User/workload-to-Azure-resource (via Entra ID) |

* * *

## 🔹 Detailed Explanation

### 1. **Databricks Managed Identity (DBMI)**

- **What it is:**  
When you deploy an Azure Databricks workspace, Azure automatically creates a **managed identity** for that workspace.  
This identity is used by the **Databricks control plane** (operated by Microsoft) to perform Azure Resource Manager (ARM) operations within your subscription.
- **Typical use cases:**

    - Accessing or writing to storage during workspace creation.
    - Writing diagnostic logs to Azure Log Analytics.
    - Managing network interfaces or private endpoints if configured in a VNet.
    - Reading from Key Vault for workspace-level secrets.
- **Key takeaway:**  
Think of the DBMI as **“the identity of the workspace itself”**, used by Azure Databricks *infrastructure* — not by your data workloads.

* * *

### 2. **Azure Databricks Access Connector (ADAC)**

- **What it is:**  
A separate Azure resource that represents a **system-assigned managed identity** dedicated to **data access** from Databricks.

    Resource type:

        Microsoft.Databricks/accessConnectors
- **Primary function:**  
Enables **secure Entra ID–based authentication** from Databricks to Azure resources such as:

    - Azure Data Lake Storage (ADLS Gen2)
    - Azure Synapse
    - Azure SQL
    - Key Vault
    - Other data sources that support Entra ID auth
- **Why it exists:**  
Historically, Databricks accessed Azure data using **service principals** and secrets (less secure).  
With the Access Connector, Databricks can use **Managed Identity + OAuth 2.0 token exchange** to obtain short-lived tokens automatically — **no secrets or credentials needed**.
- **Key takeaway:**  
The ADAC bridges Databricks **user or job identities** to **Azure data plane resources**, ensuring secure, least-privilege access.

* * *

## 🔹 Analogy to Help Visualize

Think of an **airline analogy**:

| Role | Analogy |
| --- | --- |
| **DBMI** | The airline company’s operational pass – allows the company to fuel planes, move luggage, and manage gates (infrastructure-level) |
| **ADAC** | The pilot or crew’s access card – allows them to open cockpit doors or use airport services (data-level access for specific workloads) |

* * *

## 🔹 When to Use Each

| Scenario | Use DBMI | Use ADAC |
| --- | --- | --- |
| Databricks needs to provision or manage Azure infrastructure | ✅ | ❌ |
| Databricks users need to read/write to ADLS or Key Vault | ❌ | ✅ |
| Unity Catalog configured with Entra ID passthrough | ❌ | ✅ |
| Deploying the workspace or configuring monitoring | ✅ | ❌ |

* * *

## 🔹 Best Practices

1. **Enable both properly:**

    - The DBMI should have minimal roles (e.g., Contributor for provisioning only).
    - The ADAC should have data access roles aligned to your governance model (e.g., “Storage Blob Data Contributor” on required containers only).
2. **Use PIM or RBAC delegation** for access connector permissions if operating in regulated environments.
3. **Avoid using Service Principals** for data access — migrate to Access Connector for passwordless Entra ID authentication.
4. **Monitor usage**: Audit Azure Activity Logs for DBMI and ADAC separately to ensure they are used correctly.

* * *

## 🔹 Reference Documentation

- Microsoft Docs:

    - Use managed identities in Azure Databricks<svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg>
    - Configure the Azure Databricks Access Connector<svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg>