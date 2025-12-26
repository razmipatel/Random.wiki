As part of our planning for Databricks integration, I’d like to clarify a few points around Entra ID groups, service principals, and console access. Could you please provide guidance on the following?

🔑 Identity & Entra ID Groups

How are Entra ID groups currently synced with Databricks (manual, SCIM, or another method)?

Do nested or dynamic groups in Entra ID sync correctly with Databricks?

What is the recommended approach for mapping Entra ID groups to Databricks workspaces, clusters, and jobs?

Can conditional access policies (e.g., MFA, device compliance) be enforced for console sign-ins?

🤖 Service Principals & Automation

How are service principals provisioned in Databricks — via Entra ID or manually in the console?

Can service principals be assigned to Entra ID groups for simplified access control?

What’s the recommended way to grant service principals least-privilege access?

How are credentials for service principals (secrets, tokens) managed and rotated in Databricks?

Do jobs or clusters support using managed identities from Entra ID?

🖥️ Access & Console Management

Who can manage user accounts and groups within the Databricks console, and how is this restricted?

Can console access be delegated to Entra ID PIM for just-in-time elevation?

Are audit logs available showing which Entra ID users or service principals accessed the console?

Does Databricks support login restrictions (e.g., IP allow/deny lists) via Entra ID conditional access?

What happens to user accounts in Databricks when they are disabled/removed from Entra ID?

📊 Roles & RBAC Alignment

How do Databricks roles map to Azure RBAC roles?

Can Entra ID groups be assigned to Databricks roles directly, or must this be done per workspace?

What’s the recommended governance model — manage access solely in Entra ID, or use a combination with Databricks groups?