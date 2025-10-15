### **Title:**

Enable Azure Firewall Connectivity for Databricks Secure Cluster Deployment

### **Description:**

This change enables outbound connectivity required for **Azure Databricks cluster deployment and operation** by updating Azure Firewall rules to allow communication between on-premises environments and Azure Databricks service endpoints.

The configuration allows **outbound TCP traffic on port 443** from the **internal IP range (xx.xx.xx.xx/xx)** to the **AzureDatabricks Service Tag**.  
This is necessary for establishing secure control plane and data plane connections during Databricks cluster creation and management, as outlined in Microsoft’s **Secure Cluster Connectivity (No Public IP)** configuration guidance.

Key Details:

- **Source:** Internal corporate or on-prem IP range (xx.xx.xx.xx/xx)
- **Destination:** `AzureDatabricks` (Azure Service Tag)
- **Protocol/Port:** TCP/443
- **Direction:** Outbound
- **Purpose:** Enable secure HTTPS communication required for Databricks workspace and cluster provisioning, leveraging Microsoft’s backbone network (not the public Internet).
- **Impact/Risk:** Low — rule is scoped to Databricks services and uses encrypted traffic over port 443.
- **Validation:** Databricks team will perform post-deployment connectivity testing.