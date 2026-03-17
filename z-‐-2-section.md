## Security & Identity / Access Model

### Identity Types

The solution recognises and governs multiple identity types in order to support both internal workforce access and external partner access within a consistent governance framework.

- **Standard AIB staff identity**

    - Source of authority: **SAP HR / on-premises Active Directory → SailPoint → Entra ID**
    - Staff identities are correlated using the **5-digit staff ID** as the primary matching attribute.
- **B2B guest identities**

    - Managed through a new SailPoint identity type: **“B2B User”**
    - Key attributes include:

        - Username
        - Email address
        - First name
        - Last name
        - Partner company
        - Manager / sponsor
        - Staff ID, where applicable
        - Start date
        - End date
        - Department

This model provides a clear distinction between workforce and external identities while ensuring both are subject to governance, lifecycle management, and compliance controls.

### Identity Relationships

The design supports the concept that a single individual may be represented by more than one digital identity, depending on the access model and operating context.

Examples include:

- A **standard staff identity**
- A **B2B guest identity**
- A separate **AZZ or cloud-admin aligned identity**, where required

Where multiple identities relate to the same individual, correlation is maintained through the **staff ID** and other defined identity-matching rules. This allows SailPoint to preserve identity lineage, support attestation activities, and improve visibility of access held by the same person across different identity types.

* * *

## Authorisation Objects

The following authorisation objects are within scope of the governance model.

### Azure RBAC cloud-only groups

- These are the primary **Entra ID security groups** used to control access to Azure subscriptions, management groups, and workload resources within the Enterprise Landing Zone.
- Access to these groups is governed through **Privileged Identity Management (PIM)** using **eligible assignment** rather than direct standing access.
- This control applies to both **internal staff** and **B2B users**, including privileged administrative scenarios where elevated access must be controlled and time-bound.

### B2B baseline groups

- These groups provide the foundational access posture for B2B users from a specific partner organisation.
- Naming pattern: **AZZ-RBAC-B2B-&lt;PartnerName&gt;**  
Example: **AZZ-RBAC-B2B-Globant**
- These groups are assigned as a **birth-right entitlement** for all B2B users associated with the relevant partner.
- Their primary purpose is to:

    - Support **Conditional Access policy targeting**
    - Scope and segment **partner access**
    - Establish a baseline control boundary for external identities in Entra ID

### Entra ID Access Packages

- Access Packages are used as the governed request mechanism for access to approved Azure-related resources.
- Naming pattern: **AP-&lt;PartnerName&gt;-AZZ-RBAC-Access**  
Example: **AP-Globant-AZZ-RBAC-Access**
- Each Access Package grants access to one or more approved **Entra ID security groups**, including groups configured for **PIM eligible membership**.
- Access Packages provide the user-facing access request and approval experience, while also supporting policy-based control for internal and external users.
- Within this design, Access Packages are used to grant controlled access into the **Azure Enterprise Landing Zone** and associated workloads.

* * *

## Access Control and Privileged Identity Management

The access model is based on **least privilege**, **controlled elevation**, and **clear approval ownership**.

### Least privilege

- All Azure-related Entra ID RBAC groups are managed as **PIM-enabled eligible groups** wherever privileged or elevated access is required.
- This ensures users do not retain permanent standing access to sensitive roles or administrative group memberships.
- Direct, permanent assignment of human identities to privileged access groups is discouraged and permitted only through a formally governed exception process.

### Approval routing

Approval responsibility is aligned to the nature of the access being requested.

- **B2B identity lifecycle approvals**

    - Approved by the relevant **partner relationship manager**, sponsor, or designated business owner
- **Access Package approvals**

    - Approved by the relevant **workload owner**, application owner, or delegated access approver

This separation ensures that:

- Identity creation and partner sponsorship are approved by the accountable business relationship owner
- Resource access is approved by the owner of the protected Azure resource or service

* * *

## Service Principals and Credentials

A dedicated **service principal** will be established to support API-driven integration between SailPoint and Entra ID.

### SailPoint Entra ID connector application

The SailPoint Entra ID connector application will use **Microsoft Graph application permissions** to perform the required operations in Entra ID, including:

- B2B invitation and user lifecycle management
- Entra ID group management
- Entra ID Access Package aggregation and management
- Entra ID role aggregation and administration, where required
- PIM-related group or role operations, where supported by Microsoft Graph and the connector implementation

Permissions granted to the service principal will be restricted to the **minimum set required** to support the agreed delivery scope and operational workflows.

### Credential storage and protection

- Connector credentials will be stored securely in **CyberArk**, within the SailPoint-managed safe
- Secrets will be retrieved at runtime through approved configuration mechanisms
- No client secrets, credentials, or sensitive tokens will be embedded in SailPoint code, workflow XML, or clear-text configuration files

### SPAdmin service identity

- All SailPoint object creation, workflow execution, and administrative configuration will be performed using the **SPAdmin** service identity rather than named human accounts
- SPAdmin is restricted to the **identity platform administration boundary**
- It is not intended for end-user access or application-level privilege outside the SailPoint administration context

This approach improves traceability, reduces dependency on individual administrators, and supports stronger operational control.

* * *

## Network Security

Communication between SailPoint and Entra ID will use secure outbound connectivity to Microsoft cloud services.

- **SailPoint → Entra ID / Microsoft Graph**

    - Outbound HTTPS traffic will traverse the **AIB-managed proxy**
    - Communication will be limited to approved **Microsoft Graph endpoints** and Microsoft-published service URLs
- **Transport security**

    - All traffic will be encrypted using **TLS 1.2 or higher**
    - No inbound connectivity from Entra ID to SailPoint is required for this integration model

This design aligns with standard enterprise integration patterns by ensuring API traffic is encrypted, routed through controlled egress points, and restricted to approved Microsoft service endpoints.