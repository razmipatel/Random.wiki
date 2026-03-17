## In Scope

The following capabilities are in scope for this delivery:

- **B2B guest identity lifecycle management** in Entra ID, including create, update, delete, and lifecycle operations
- **Entra ID Access Package management**, including the associated components required to support request-based access
- **PIM-based access control** for Azure RBAC Entra ID security groups for both standard users and B2B users
- **Direct membership management** of Entra ID groups where required by the design
- **Integration of the SailPoint QuickLinks form workflow** with SailPoint IdentityIQ custom REST APIs
- **Development and maintenance of the B2B management form**
- **Quarterly attestation automation** for:

    - B2B users
    - Azure RBAC Entra ID group entitlements
    - Entra ID Access Packages

## Out of Scope

The following items are explicitly out of scope for this delivery:

- Provisioning and management of **Entra ID built-in roles**
- Provisioning and management of **Microsoft 365 compliance role groups**
- Provisioning of **standard staff identities**
- Provisioning of **privileged AZZ identities**
- **CyberArk account vaulting and access management**

* * *

## Assumptions

The solution is based on the following assumptions:

- **SailPoint IdentityIQ** will act as the system of fulfilment for B2B identities in scope of this design
- Privileged access to Azure-related groups and roles will use **PIM-based enforcement** in line with AIB’s least-privilege model
- Guest invitations will be restricted to **approved and whitelisted partner domains** defined and maintained by AIB Security and partner management teams
- Requestable groups and Access Packages will be **created and managed in Entra ID** and then synchronised to SailPoint for governance purposes
- Quarterly attestation campaigns will be implemented in alignment with **AIB governance, audit, and regulatory requirements**
- Provisioning and governance of **Entra ID built-in roles** and **Microsoft 365 privileged roles** will be addressed through the updated **PUR form**, once available

* * *

## Dependencies and Risks

The successful delivery of the solution depends on the following dependencies and is subject to the following risks:

- Availability of the required **Microsoft Entra ID Governance licensing** to support Access Packages and associated entitlement management capabilities, including support for PIM-enabled access scenarios
- Delivery by **SailPoint Professional Services** of the required custom Entra ID connector enhancements and API-based plugin components
- Availability of stable **non-production and production Entra ID tenants** aligned to SailPoint **Development, Pre-Production, and Production** environments
- Definition, creation, and ongoing maintenance by AIB Identity and Security teams of:

    - Partner baseline groups
    - Access Packages and associated components
    - Role lists for Entra ID built-in roles and Microsoft 365 roles
- The B2B request, approval, and access review process depends on a clearly identified **AIB Relationship Manager or sponsor** for each third-party user
- The request and access review process for Azure RBAC access depends on a clearly identified **Workload Owner / Access Package Owner** for each governed access set

## Suggested refinement for the “Dependencies and Risks” heading

You may want to split this into two separate sections in the HLD:

### Dependencies

- Entra ID Governance licensing
- SailPoint Professional Services delivery
- Availability of aligned non-prod and prod environments
- AIB ownership of groups, Access Packages, and role catalogues

### Risks

- Delays in licensing or connector delivery may impact implementation timelines
- Undefined ownership for B2B users may prevent approval and certification workflows from operating effectively
- Undefined ownership for Azure RBAC groups or Access Packages may weaken governance and attestation controls
- Delays in creation of required Entra ID groups and Access Packages may block testing and onboarding activities