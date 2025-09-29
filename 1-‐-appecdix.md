# Glossary

| Term / Acronym | Definition |
| --- | --- |
| **AD** | Active Directory, Microsoft’s on-premises identity directory service. |
| **ADFS** | Active Directory Federation Services. Provides single sign-on (SSO) by federating on-premises AD with Entra ID and SaaS services. |
| **AZZ Account** | Naming prefix (`AZZ_`) used for AIB privileged administrator accounts (e.g., `azz_12345@aibms.ie`). |
| **B2B (Business-to-Business)** | External identity collaboration model in Entra ID allowing partner organisations to access AIB resources. |
| **Break-Glass Account** | Cloud-only Global Administrator account in Entra ID, excluded from Conditional Access, reserved for emergency use. |
| **CAF** | Microsoft Cloud Adoption Framework. Provides best practices and reference architecture for enterprise-scale cloud adoption. |
| **Conditional Access (CA)** | Entra ID feature enforcing access policies (e.g., MFA, compliant device) before granting access. |
| **CyberArk PSM** | Privileged Session Manager. Provides secure access, monitoring, and recording of privileged admin sessions. |
| **CyberArk Vault** | Secure storage for privileged account passwords with automated rotation and checkout workflows. |
| **Entra ID** | Microsoft Entra ID (formerly Azure Active Directory). Cloud-based identity and access management platform. |
| **JML** | Joiner, Mover, Leaver. Identity lifecycle management process for staff accounts. |
| **Managed Identity** | Entra ID identity assigned to an Azure resource, used for service-to-service authentication without secrets. |
| **PIM (Privileged Identity Management)** | Entra ID service for just-in-time (JIT) activation of privileged roles. |
| **RBAC (Role-Based Access Control)** | Azure access model assigning permissions to roles, then binding roles to groups or identities. |
| **Service Principal (SP)** | Non-human identity created in Entra ID via app registration or enterprise application. Used by apps, pipelines, and services to access Azure resources. |
| **SIEM** | Security Information and Event Management system. In AIB’s case, IBM QRadar is used to correlate identity and security logs. |
| **Tenant Root Group** | The top-level management group in Azure under which all subscriptions are organised. |

* * *

# Appendix

## A. Reference Documents

- **AIB IT WIKI – AD Connect (non-Entra ID)**
- **AIB IT WIKI – Separation of M365 Privileged Accounts (HLD v1.5)**
- **LLD – Coupa Mobile App | TechOps Design – AIB IT WIKI**
- **CyberArk Privileged Access HLD**
- **Terraform Subscription Deployment Code Repository**
- **Jenkins Pipeline – Azure Subscription Deployment**

## B. Diagrams (Maintained Separately in Design Pack)

- **Management Group & Subscription Hierarchy**
- **RBAC Model (Automated vs Service-Level Groups)**
- **External Identities – B2B Access Flow**
- **Identity Synchronisation Overview**
- **AZZ Privileged Accounts & CyberArk Integration**
- **Advanced Identity Services (Service Principals & Managed Identities)**
- **Governance Lifecycle Flow**
- **Monitoring & Logging Flow (Entra ID → Log Analytics → QRadar)**

## C. Assumptions

- ADFS and Ping Identity remain in place for workforce federation and MFA in the short-to-medium term.
- CyberArk continues to provide privileged access management, with PIM layered for JIT role activation.
- No current requirement for Active Directory Domain Services (AD DS) in Azure.
- All secrets and application credentials stored in Azure Key Vault or CyberArk where applicable.