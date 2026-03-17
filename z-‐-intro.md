### 1. Onboarding of the new Entra ID application into SailPoint IdentityIQ

- The existing **Azure AD Connector** in SailPoint, which currently aggregates Entra ID users, groups, and role information, will be supplemented by a new **Entra ID Connector**.
- The new connector will support the **provisioning and lifecycle management of B2B users** in SailPoint IdentityIQ.
- The new connector will support the **aggregation of Entra ID Access Packages as entitlements** in SailPoint IdentityIQ, enabling them to be governed through SailPoint certification and attestation processes.
- The new Entra ID Connector will use its native capabilities to aggregate **Entra ID users, groups, and built-in roles**, removing the current dependency on PowerShell for Entra ID built-in role aggregation.
- PowerShell will remain in use only for the following scenarios:

    - Aggregation of **Microsoft 365 compliance role groups**, which are not available through standard connector aggregation.
    - Management of **PIM-eligible membership** for Entra ID groups, as current out-of-the-box connector functionality does not support the addition or removal of eligible group members.

### 2. Creation of a new QuickLinks form for B2B user lifecycle management

- A new **QuickLinks form** will be developed in SailPoint to support the end-to-end management of B2B guest identities.
- The QuickLinks form will consume **REST APIs exposed by the SailPoint custom plugin** to provide the required lifecycle actions.
- Supported functions will include:

    - **Creation** of new B2B identities in Entra ID.
    - **Update** of existing B2B identity attributes and related metadata.
    - **Deletion or decommissioning** of B2B identities when access is no longer required.
    - Assignment of **baseline group membership** required to support cross-tenant authentication and initial access posture.
- This component will provide a controlled and auditable mechanism for managing external identities, reducing manual administration and improving consistency across the B2B onboarding process.
- The QuickLinks-based process will align with AIB governance requirements by ensuring that B2B identity creation and maintenance activities are performed through an approved workflow within SailPoint rather than through ad hoc administration in Entra ID.

### 3. Introduction of Entra ID Access Packages into the governance model

- Entra ID **Access Packages** will be introduced as a governed entitlement construct for request-based access to approved Entra ID resources, primarily **Azure RBAC security groups**.
- Access Packages will be aggregated into SailPoint IdentityIQ via the new Entra ID Connector and represented as entitlements for governance, certification, and reporting purposes.
- This will allow SailPoint to extend governance over access that is granted through **Entra ID Entitlement Management**, while preserving Entra ID as the execution point for access request workflows and policy enforcement.
- Access Packages are expected to contain approved Entra ID groups, including **PIM-enabled Azure RBAC groups**, so that users can request access through a controlled business process while privileged access remains subject to eligible assignment and activation controls.
- The design supports improved separation of duties:

    - **Entra ID** manages access request workflows, assignment policies, approvals, and fulfillment.
    - **SailPoint** governs visibility, certification, and compliance reporting of the resulting entitlements.
- This component also establishes a scalable model for governing both **internal and B2B external user access** through a standardised entitlement framework.

### 4. Identity governance and compliance

- SailPoint will become the **authoritative source for B2B identities** and the primary governance engine for Entra entitlements within scope of this delivery.
- Quarterly attestation campaigns will be implemented for:

    - **B2B partner accounts**
    - **Entra ID Access Packages**
    - **Azure RBAC cloud-only Entra ID security groups**
- This will provide periodic validation that external identities and associated access remain appropriate, justified, and aligned with business need.
- The solution will integrate with AIB’s existing **logical application and attestation model** in SailPoint IdentityIQ to ensure consistency with established governance and compliance processes.
- By incorporating Access Packages and B2B identities into SailPoint governance, the design strengthens auditability, improves entitlement visibility, and supports compliance obligations for externally managed and privileged access paths.