## Solution Overview

This High-Level Design describes the integration of **SailPoint IdentityIQ** with **Microsoft Entra ID Governance** to establish a secure, automated, and auditable approach for onboarding external **B2B partner users** and governing access to Azure resources within the **AIB Azure Enterprise Landing Zone (ELZ)** for both internal and external users.

The solution has two complementary objectives. First, it will automate the provisioning and lifecycle management of B2B identities through a **SailPoint QuickLink-launched workflow form**, providing a controlled process for the creation, update, and removal of third-party identities. Second, it will use **Microsoft Entra ID Governance Entitlement Management** to provide a self-service, request-based access model for **cloud-only Azure RBAC security groups** through **Access Packages**, supporting both internal users and B2B users.

As part of the overall solution, the following capabilities will be delivered:

- **Centralised B2B identity lifecycle management and compliance oversight** for third-party identities
- **Self-service Access Packages** to grant **PIM-eligible membership** to Azure RBAC Entra ID security groups
- A **quarterly attestation process** to review, validate, and remove outdated access for:

    - B2B accounts
    - Entra ID Access Packages
    - Azure RBAC cloud-only groups

Together, these capabilities will strengthen access governance across the ELZ by improving control over external identity onboarding, standardising request-based access to Azure resources, and supporting AIB’s security, audit, and regulatory requirements.