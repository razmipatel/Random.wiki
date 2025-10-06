## **Slide Title: Terminology**

| **Term** | **Definition** |
| --- | --- |
| 📦 **SailPoint Custom Plug-in** | Custom-built for AIB. Manages B2B onboarding, lifecycle, Entra ID groups/roles. Future scope: M365 role management. |
| 🔑 **M365 Roles** | Roles used in Microsoft 365 services (Purview, Defender, Exchange Online). Linked to Entra ID but live outside Azure/Entra. |
| 🔌 **SailPoint Connector** | Standard IIQ connector between on-prem SailPoint and Entra ID. Pulls users, groups, roles for lifecycle and attestation. |
| 📝 **iRequest** | Workflow orchestrator with forms and approvals. Currently creates Remedy tickets and manual work items. |
| 🛡 **IT PAM** | Project to integrate iRequest with SailPoint. Approved requests trigger API calls instead of manual task creation. |
| 👥 **Entitlements** | Groups or roles a user is a member of or entitled to. |
| 📊 **Aggregation** | Process of reading Entra ID/M365 entitlements. Manual for Azure RBAC groups, automated for M365 & Entra ID roles. |
| ✅ **Attestation** | Quarterly review where managers/owners certify that entitlements remain valid. |