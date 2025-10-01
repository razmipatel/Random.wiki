### Solution Overview (excerpt with tenant details added)

In AIB’s Enterprise Landing Zone (ELZ) design, identity is the foundation for securing access to workloads, data, and services. A dedicated subscription is used for all services related to identity, supporting clear separation of platform services and alignment to Microsoft’s Cloud Adoption Framework (CAF).

- **Entra ID provides the central identity platform**, supporting users, groups, applications, and workload identities.
- **AIB operates two Entra ID tenants**:

    - **Production Tenant** – Licensed with Entra ID P2, hosts Microsoft 365, Azure Subscriptions, and all production workloads. (Tenant ID: `303eb4ae-b8cc-4179-a39c-cb4c266dd28e`, Primary Domain: `aibonline.onmicrosoft.com`).
    - **Test Tenant** – Licensed with Entra ID P2, used for infrastructure testing and validation of code changes. It is also available to IaC development teams. (Tenant ID: `deb39c3c-ad9e-4aee-aa34-a4f57dcee771`, Primary Domain: `aibonlinedev.onmicrosoft.com`).
- ADFS and Ping Identity deliver federation and multi-factor authentication (MFA) for synchronised accounts.
- CyberArk provides privileged access management (PAM), including password vaulting and session monitoring for AZZ privileged accounts.
- SailPoint governs identity lifecycle and access certifications, including joiners, movers, and leavers (JML).
- Entra ID Privileged Identity Management (PIM) enforces just-in-time (JIT) elevation for Azure administrative roles.

The design also accounts for external collaboration via B2B guest access, non-human identities such as Service Principals and Managed Identities, and cloud-only break-glass accounts for resilience.