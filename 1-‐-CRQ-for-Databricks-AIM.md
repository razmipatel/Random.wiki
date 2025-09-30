“Change Request: Enable Automatic Identity Management in Azure Databricks Console”

**Summary:**  
This change request proposes enabling the **Automatic Identity Management (AIM)** feature in our Azure Databricks account. Once enabled, it will allow seamless synchronization of Microsoft Entra ID users, groups (including nested groups), and service principals into Databricks—eliminating the need for manual provisioning or SCIM connector setup. [Microsoft Learn+2Databricks+2](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)

Key benefits include:

- Just-in-time provisioning: identities are auto-provisioned upon first login. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- Real-time sync of group membership changes from Entra ID to Databricks. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
- Simplified dashboard sharing: dashboards can be shared with any Entra ID identity (even non-Databricks users) with auto-provisioned view access. [Databricks+2Microsoft Learn+2](https://www.databricks.com/blog/announcing-automatic-identity-management-azure-databricks?utm_source=chatgpt.com)
- Reduced administrative overhead from managing SCIM connectors, scripts, or manual imports. [Databricks+2Microsoft Learn+2](https://www.databricks.com/blog/automatic-identity-management-entra-id-now-generally-available-azure-databricks?utm_source=chatgpt.com)

**Next Steps (for request approval):**

1. Confirm that our Databricks workspaces are enabled for *identity federation* (a precondition for AIM). [Microsoft Learn+2Microsoft Learn+2](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices?utm_source=chatgpt.com)
2. Enable AIM via the Account Console’s “User provisioning / Automatic identity management” toggle. [Microsoft Learn+1](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management?utm_source=chatgpt.com)
3. Validate end-to-end provisioning, permissions propagation, and dashboard sharing functionality.
4. Update governance, documentation, and processes to retire legacy SCIM and manual user management workflows.