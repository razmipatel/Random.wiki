## HLD Appendix – SailPoint and Entra ID Integration via iRequest

**Document Status:** Draft  
**Project:** PRJ0022625 – SailPoint to Entra ID Integration  
**Parent Document:** AIB Identity and Access Management – Core HLD

### Document History

| Version | Date | Author | Description |
| --- | --- | --- | --- |
| 0.1 | 17 Jun 2025 | Razmi Patel | Initial draft |
| 0.2 | dd Mmm 2025 | Razmi Patel | Expanded security, integration & attestation design |

### Contributors / Approvals

*(To be aligned with main Identity HLD)*

| Name | Role | Area |
| --- | --- | --- |
| Razmi Patel | Lead Solution Architect | Cloud Foundations / Identity |
| Ian Seery | Identity Lead | AIB IDM |
| Sean O’Higgins | Solution Architect | Infosys / SailPoint |
| Komal Jaidka | Delivery Lead | Accenture |
| Kenny / KTSL | iRequest Service Engineering | ServiceNow/BMC Team |
| Declan O’Reilly | Approver | ETec |
| Leandro Ueki | Approver – Security | CISO |
| Sathish Ganapathy | Approver – EA Strategy | Enterprise Architecture |
| Frank Boylan | Business Stakeholder | AIB IDM |

### Confidentiality

This document is **AIB Internal – Confidential** and must not be shared outside AIB without explicit approval from the Information Security and Legal teams.

* * *

## 1. Solution Overview

This High-Level Design outlines the integration of SailPoint and Microsoft Entra ID using iRequest (built on BMC Remedy) as the interface for request initiation and approval workflow. The goal is to automate the provisioning and lifecycle management of B2B identities and, separately, enable the management of cloud-only Azure RBAC groups—used for both B2B and standard users—through custom SailPoint API integrations.

In addition to Azure RBAC groups, the custom SailPoint API connector will support the management of **Entra ID built-in roles** and, where technically feasible, the **assignment and removal of Microsoft 365 compliance roles** (including Purview roles) through governed iRequest request paths and SailPoint governance.

As part of the overall solution:

- **B2B compliance management** will be delivered, including centralised management of third-party identities and implementation of access certification and review processes, ensuring access is appropriate and up-to-date and aligned with governance and compliance policies.
- A **quarterly attestation process** will be implemented to periodically review, validate and remove outdated access for B2B accounts, Entra ID PIM roles, M365 role groups and Azure RBAC cloud-only groups, ensuring alignment with AIB governance and regulatory expectations.
- The project **excludes CyberArk and privileged AZZ account creation**; scope is limited to Entra ID identity management, Entra built-in roles/M365 roles and PIM-enabled group access for standard and B2B users.

This HLD is an appendix to the wider AIB Identity & Access Management HLD and focuses specifically on SailPoint ↔ iRequest ↔ Entra ID.

* * *

## 2. Components and Capabilities

Delivery is segmented into three main components:

1. **Onboarding of the new Entra ID Application into SailPoint IdentityIQ**

    - Replace the existing “Azure AD” application with a new “Entra ID” application.
    - Support B2B identity management, aggregated Azure accounts, groups, roles, role groups, and PIM eligible groups.
    - Extend aggregation to include M365 compliance role groups where feasible.
2. **Integration of iRequest and SailPoint IdentityIQ**

    - New and updated iRequest forms (TPAA, AELZ, PUR) to request B2B access, Azure RBAC group access, Entra built-in role and M365 role assignments.
    - REST APIs in SailPoint (custom plugin) consumed by iRequest to:

        - Create/update/delete B2B identities.
        - Assign/remove RBAC group membership and PIM eligibility.
        - Assign/remove Entra built-in roles and M365 compliance roles (via PIM or role groups).
    - Return of status, error codes and identity data back to iRequest.
3. **Identity Governance & Compliance**

    - SailPoint as the **authoritative source** for B2B identities and as the primary governance engine for Entra entitlements.
    - Quarterly attestation campaigns for:

        - B2B accounts.
        - Azure RBAC cloud-only groups.
        - Entra ID PIM roles (built-in roles).
        - M365 role groups where possible.
    - Integration with AIB’s existing logical application / attestation model.

* * *

## 3. Security & Identity / Access Model

### 3.1 Identity Types

The solution recognises and governs multiple identity types:

- **Standard AIB staff identity**

    - Source: SAP HR/On-prem AD → SailPoint → Entra ID.
    - Correlated via 5-digit staff ID.
- **Privileged AZZ identities**

    - Pattern: `azz_<staffID>`.
    - Managed by the wider Identity Enablement and PAM programmes (out of scope here, but consumed by PUR where required).
- **B2B Guest identities**

    - New SailPoint **Identity Type: “B2B User”**.
    - Attributes include (non-exhaustive): Username, Email, First Name, Last Name, Partner Company, Manager, Staff ID (when present), Start/End Dates, Department, Type.
- **Service Identities**

    - Service account naming and ownership mapped to Identity Warehouse.
    - Administrator attribute holds responsible staff ID.

Relationships:

- A single human can own multiple identities (standard staff + B2B + AZZ).
- Links between identities are maintained via staff ID and other correlation rules.

### 3.2 Authorisation Constructs

The following Entra constructs are governed:

- **Azure RBAC cloud-only groups (ELZ groups)**

    - Used for subscription and workload access.
    - Enforced via PIM (eligible access) for both staff and B2B users.
- **Entra ID built-in roles**

    - Examples: Global Administrator, Security Reader, Application Administrator, etc.
    - Managed via PIM role assignment (eligible, with time-bound activation).
    - Requestable through updated PUR form.
- **M365 roles and compliance roles**

    - Examples: Defender, Exchange, Purview roles.
    - Represented in SailPoint as role groups / entitlements.
    - Requestable via PUR and subject to attestation campaigns where aggregated.
- **B2B base groups**

    - Pattern: `AZZ-RBAC-B2B-<Partner>` (e.g. `AZZ-RBAC-B2B-Globant`).
    - Applied as birth-right group for all B2B users from that partner.
    - Used for **Conditional Access** policies and scoping of B2B access.

### 3.3 Access Control & PIM

- **Least privilege**:

    - All Entra built-in roles and Azure RBAC groups are managed as PIM **eligible** roles/groups.
    - Direct, permanent assignment is discouraged and allowed only under controlled exception processes.
- **Group and role ownership**:

    - Entra groups and role groups carry metadata:

        - `Owner = <staffID>` (primary owner, typically workstream lead).
        - `Deputy = <staffID>` (backup owner).
        - `privileged = Y/N`.
        - `iRequest = Y` for requestable groups/roles.
- **Approval routing**:

    - iRequest uses group/role metadata and AIB workflows:

        - Workstream owners for ELZ access.
        - Business/application owners for M365/Logical apps.
        - Security/Platform approvers for privileged Entra roles.

### 3.4 Service Principals & Credentials

- **SailPoint Entra ID connector app registration**:

    - Uses **application permissions** to Microsoft Graph:

        - B2B invite & user management.
        - Group and role management.
        - PIM eligible role/group configuration (where supported).
    - Permissions are scoped to the minimum required for the defined operations.
- **Credential storage**:

    - Connector credentials are stored in **CyberArk** (SailPoint safe) and retrieved at runtime via SailPoint configuration.
    - No secrets are stored in SailPoint XML or clear-text configuration.
- **SPAdmin service identity**:

    - All SailPoint object/workflow creation and administration is performed using **SPAdmin**, not human user accounts.
    - SPAdmin is restricted to the Identity platform and is not used for application-level access.

### 3.5 Conditional Access & Network Security

- **Conditional Access**:

    - B2B users are constrained by CA policies that target:

        - B2B base groups (per partner).
        - Device/compliance conditions as defined by CISO and Azure Security.
- **Network paths**:

    - iRequest → SailPoint: internal connectivity within AIB; authentication via secure APIs.
    - SailPoint → Entra ID: outbound HTTPS via AIB egress (proxy/firewall) to Microsoft Graph endpoints.
    - All traffic is encrypted (TLS 1.2+); Graph endpoints are accessed via Microsoft-published URLs.

### 3.6 Data Protection & Privacy

- Only attributes required for identity governance, access routing and audit are stored in SailPoint and iRequest.
- Sensitive attributes are:

    - Stored in AIB-controlled systems (SailPoint DB, iRequest DB) with AIB data protection controls.
    - Logged in a minimised fashion – logs avoid sensitive free-text fields; focus on IDs, timestamps, decision outcomes.
- Retention of identity and audit data follows bank-wide retention policies (see NFR section).

* * *

## 4. Business Requirements Analysis

*(Content as in current HLD – Business, Technical and Functional requirement tables, aligned with the signed-off Requirements document. You can simply retain your existing tables here.)*

* * *

## 5. Scope and Assumptions

### 5.1 In Scope

- B2B guest identity management in Entra ID (create, update, delete, lifecycle).
- PIM-based Azure RBAC group access for standard, privileged and B2B users.
- **Entra ID built-in role management** (PIM eligible assignments).
- **Microsoft 365 role / compliance role management** where exposed via Entra role groups and aggregation (including Purview, Defender, Exchange role sets).
- iRequest integration with SailPoint via custom REST APIs.
- Form development and updates:

    - Trusted Partner Azure Access (TPAA) form.
    - Azure Enterprise Landing Zone (AELZ) form.
    - Updated Privileged User Request (PUR) form.
- Quarterly attestation automation for Entra entitlements.

### 5.2 Out of Scope

- CyberArk account vaulting and privileged AZZ account provisioning (covered by separate PAM programme).
- Native Azure AD Privileged Access Groups implementation (beyond what is needed to support PIM for group membership).
- Non-Microsoft SaaS integrations (future phases).

### 5.3 Assumptions

- SailPoint is the **system of fulfilment** for B2B and Entra entitlement changes.
- All access management uses **PIM-based enforcement** for privileged groups and roles.
- Guest invites are restricted to **whitelisted partner domains** defined and maintained by AIB.
- Group and role lists for requestable entitlements are curated in Entra ID and synchronised to SailPoint.
- Quarterly attestations are aligned to AIB governance and regulatory requirements and approved by CISO.

* * *

## 6. Dependencies and Risks

### 6.1 Key Dependencies

- Completion of iRequest ↔ SailPoint integration by the IT PAM / Identity Enablement project (underpinning the PUR and other forms).
- SailPoint Professional Services delivery of custom Entra ID connector and API plugins.
- Availability of stable non-prod Entra tenant(s) aligned to SailPoint Dev/PP/Prod.
- AIB IDM team defining and maintaining:

    - Partner base groups.
    - Role and group metadata (Owner, Deputy, privileged, iRequest).
    - Role lists for Entra built-in and M365 roles.

### 6.2 Risk Register (Summary)

| ID | Risk | Impact | Likelihood | Mitigation |
| --- | --- | --- | --- | --- |
| R1 | Delay in IT PAM iRequest–SailPoint API delivery | Slips overall go-live | Medium | Phase integration; mock APIs for early testing; track as programme dependency. |
| R2 | Over-privileged connector SP in Entra | Security exposure | Low-Med | Enforce least-privilege Graph scopes; Security review; periodic role review. |
| R3 | Incomplete group/role metadata (Owner, iRequest flag, etc.) | Approval/attestation gaps | Medium | Data validation scripts; onboarding checklist; owner training. |
| R4 | High volume of B2B requests exceeding design assumptions | Performance & SLA issues | Low | Capacity/performance testing; monitor and scale SailPoint/iRequest resources. |
| R5 | Misalignment with wider IAM roadmap (SailPoint, PAM, ELZ) | Rework / integration complexity | Low | Align with Identity Enablement governance forums; review at ARB/TDA. |

* * *

## 7. As-Is Architecture

*(Retain your current narrative and diagram describing email/CRQ-based B2B onboarding, manual RBAC management, manual quarterly reviews and limited SailPoint integration.)*

## Current Processes – B2B and AZZ-RBAC Access

### Current B2B User Creation Process

Today, B2B onboarding is performed **manually** by the Identity Management team after a change request (CR) has been raised and approved.

1. A change request is submitted to the Identity Management team, typically based on an email or service request from the sponsoring AIB team.
2. The Identity team validates the request details (partner company, user list, business justification, required access, duration).
3. B2B guest accounts are created in Entra ID using one of two approaches:

    - **One-off invites** created directly in the Entra portal for individual users, or
    - **Mass invites** using a Microsoft Graph PowerShell script against a CSV list of external users.
4. Where required, the Identity team manually assigns the initial Azure RBAC or application groups to the new B2B users.
5. Status of completion is communicated back to the requester by email and/or CR closure notes.

This process is heavily manual, dependent on scripts and portal access by the Identity team, and does not provide a standardised self-service request experience for business users.

### Current B2B User Removal / Leaver Process

B2B leaver processing is also manual and initiated via change requests or ad-hoc communication:

1. The sponsoring AIB team raises a change request (or sends an email) requesting removal of B2B access for one or more external users.
2. The Identity team locates the guest accounts in Entra ID and manually:

    - Removes the users from any assigned Azure RBAC or application groups.
    - Disables and subsequently deletes the B2B guest accounts after a defined retention period.
3. Completion is recorded in the CR and, where applicable, confirmed back to the requester.

There is no centralised, automated lifecycle trigger from SailPoint for B2B leavers; the process relies on manual CRs and Identity team intervention.

### Current AZZ-RBAC Group Access Management

Access to AZZ-RBAC groups (cloud-only Azure RBAC groups used for subscription and workload access) is also managed manually:

1. A change request is submitted to the Identity Management team, identifying:

    - The user or group of users.
    - The target AZZ-RBAC group(s).
    - The access justification and required duration.
2. After approvals, the Identity team uses the Entra portal to manually add the user(s) to the appropriate AZZ-RBAC group(s).
3. Users are granted **PIM-eligible** access only; they must activate the role via PIM to obtain just-in-time access.
4. When access is no longer required, a further change request is raised and the Identity team manually removes the user(s) from the AZZ-RBAC group(s).

The process is consistent with least-privilege (PIM-eligible access only) but is time-consuming, error-prone and lacks full end-to-end traceability between the original request and the Entra configuration.

### Current Quarterly Attestation / Access Review Process

Quarterly access reviews for Defender, Azure and other privileged access are currently carried out outside SailPoint:

1. Access data is exported from Microsoft Defender / Entra ID into a spreadsheet.
2. Users are grouped by Line Manager or business owner, and the spreadsheet is emailed to each reviewer.
3. Line Managers manually review each user’s access and reply (or annotate the spreadsheet) to confirm whether access should be retained or removed.
4. The Identity team collates responses and manually removes access in Entra ID and/or Defender based on the reviewed spreadsheets.
5. Tracking of completion, evidence and audit history is maintained manually (e.g. via email threads and stored spreadsheets).

Further details of the existing manual attestation process are documented in the AIB internal wiki:  
**[Quarterly Access Reviews – Current Process]** *(link to be inserted by AIB)*.

* * *

## 8. To-Be Architecture

In the To-Be solution described in this HLD:

- Manual B2B creation, removal and bulk invite processes will be replaced by **two new iRequest forms** integrated with SailPoint, which will orchestrate approvals and automate B2B lifecycle management in Entra ID.
- Manual AZZ-RBAC group updates will be replaced by the **updated Privileged User Request (PUR) form**, driving automated PIM-eligible AZZ-RBAC access via SailPoint provisioning.
- Quarterly manual spreadsheet-based reviews will be replaced by **SailPoint attestation campaigns** for B2B identities, AZZ-RBAC groups, Entra built-in roles and M365 role groups, providing centralised evidence and audit.
### 8.1 To-Be Application Architecture

*(As per your existing description; reference your updated diagram.)*

- **iRequest** – Access request and workflow engine, hosting TPAA, AELZ and PUR forms; orchestrates approvals and invokes SailPoint APIs.
- **SailPoint IdentityIQ** – Identity governance and administration platform; manages identity warehouse, provisioning and attestation.
- **Microsoft Entra ID** – Identity and access platform providing authentication and authorisation for Azure and M365; accessed via Microsoft Graph and (for some M365 compliance roles) supplemental scripts.
- **CyberArk** – Secure storage for SailPoint connector credentials (no direct user interaction in this scope).

### 8.2 To-Be Data Architecture & Attribute Model

#### 8.2.1 Identity Warehouse Model

Key entities:

- **Identity** – Master record per human or B2B identity.
- **Account** – Entra ID account (standard, AZZ, B2B, service).
- **Entitlement** – Groups, roles, role groups (including M365 roles).
- **Logical Application** – Aggregations of entitlements for business apps (e.g. Defender, Purview).

B2B Identity attributes (examples):

- Username (e.g. `John Smith (Globant)`).
- Email, First Name, Last Name, Personal Title.
- Partner Company.
- Type = `B2B User`.
- Manager (staff ID), Department.
- Start Date (optional), Termination Date (End Date).
- Staff ID (when a corresponding staff identity exists).

Service identities:

- Identity name pattern: `EntraID <AccountName>` (e.g. `EntraID ITConfig@aib.ie`).
- Administrator attribute = owner staff ID.

#### 8.2.2 Group / Role Attribute Model

For Entra groups and role groups, the following are aggregated and used:

- Standard attributes: Display name, description, dirSyncEnabled, etc.
- Custom attributes:

    - `Owner` – 5-digit staff ID of primary owner.
    - `Deputy` – 5-digit staff ID of deputy owner.
    - `privileged = Y/N`.
    - `iRequest = Y` for requestable entitlements.
    - Logical application mapping (via existing `Logical-AP` mechanisms).

These attributes drive:

- Visibility in iRequest drop-downs (only `iRequest = Y`).
- Approval routing (Owner/Deputy).
- Inclusion/exclusion from attestation (privileged groups and `iRequest = Y`).

### 8.3 Data Synchronisation Pattern

*(Reuse and slightly extend your existing table.)*

| Entity | Source | Target | Mode |
| --- | --- | --- | --- |
| B2B User Identity | SailPoint | Entra ID | Create/Update/Delete via Graph on approval |
| Group Membership | SailPoint | Entra ID | Add/Remove membership; Set PIM eligibility |
| Role Assignments | SailPoint | Entra ID | Add/Remove PIM role assignment |
| M365 Role Groups | Entra / PS | SailPoint | Aggregated via connector + script |
| Identity Warehouse | SailPoint | SailPoint DB | Insert/Update near-real time |

### 8.4 To-Be Technology Architecture

*(As in your current HLD, with explicit mention of M365 role aggregation via PS script.)*

* * *

## 9. Integration & API Design

### 9.1 Integration Overview

The integration pattern is:

- **iRequest → SailPoint**

    - iRequest calls custom SailPoint REST APIs exposed by IIQ plugins:

        - B2B user create/update/delete.
        - RBAC group add/remove.
        - PIM role/eligible group assignment.
        - M365 role group assignment where applicable.
- **SailPoint → Entra ID**

    - SailPoint uses the Entra connector and Microsoft Graph application permissions to:

        - Send B2B invitations and create guest users.
        - Add/remove users from groups and role groups.
        - Manage PIM eligibility for roles and groups.
    - A supplemental PowerShell-driven aggregation is used for M365 compliance roles where the connector is limited.

### 9.2 API Inventory (Logical)

*(You can adapt the URIs to your actual naming.)*

| Domain | API URI (Logical) | Description | Method(s) |
| --- | --- | --- | --- |
| B2B Users | `/api/b2b/users` | Create/update/delete B2B identities and trigger provisioning | POST, PUT, DELETE |
| B2B Users | `/api/b2b/users/{id}/delete` | On-demand B2B deletion via TPAA/iRequest | POST |
| Groups | `/api/entra/groups` | Add/remove users from PIM-enabled RBAC groups (AELZ) | POST |
| PIM Roles | `/api/entra/pim/roles` | Assign/remove eligible Entra built-in roles (PUR) | POST, DELETE |
| Role Groups | `/api/entra/rolegroups` | Assign/remove role groups representing M365 roles | POST, DELETE |
| Lookup | `/api/lookups/groups` | Provide iRequest with requestable group lists (iRequest=Y) | GET |
| Lookup | `/api/lookups/roles` | Provide iRequest with Entra built-in & M365 role lists | GET |

### 9.3 Authentication & Authorisation

- iRequest authenticates to SailPoint APIs using mutually agreed secure mechanism (e.g. OAuth2 client credentials or API key, aligned with AIB standards).
- SailPoint authenticates to Microsoft Graph using:

    - Entra app registration with certificate-based client credentials.
    - Application roles/scopes restricted to required operations.
- Authorisation is enforced at:

    - iRequest level via workflows and approvers.
    - SailPoint level via policies and object permissions.
    - Entra level via the app registration’s effective permissions.

### 9.4 Error Handling & Retry

- Error conditions covered include:

    - User already exists in SailPoint/Entra.
    - Missing Entra group/role information in SailPoint.
    - Connectivity failures between SailPoint and Entra.
    - Group assignment/role assignment failures.
- Behaviours:

    - **Automatic retries** (e.g. every 2 hours up to 40 attempts) for transient failures.
    - On final failure, a **manual work item** is raised for the IDM workgroup, with email notification.
    - Status and error messages are returned to iRequest for end-user transparency.

### 9.5 Sequence Flows (Narrative)

You’ll attach sequence diagrams; the HLD will reference them:

- **Seq-01: B2B Onboarding (TPAA)**

    - iRequest TPAA submit → Approval → SailPoint B2B create API → SailPoint creates identity and Entra guest (via Graph) → Adds base group and any requested entitlements → Sends invite email → Updates iRequest with success/failure.
- **Seq-02: Azure RBAC Access Request (AELZ)**

    - iRequest AELZ submit → Approval (Value Stream owner + Security) → SailPoint group assignment API → SailPoint adds user as PIM-eligible member of requested RBAC group(s) → Status returned to iRequest.
- **Seq-03: Entra Built-in Role / M365 Role Assignment (PUR)**

    - iRequest PUR submit → Multi-stage approval (Business Owner, Platform Owner, Security) → SailPoint PIM role/rolegroup API → Graph updates eligible roles/role groups → Campaigns later attest these assignments.
- **Seq-04: Attestation-driven Revocation**

    - Reviewer revokes entitlement/account in SailPoint campaign → Workflow removes membership or deletes B2B account in Entra → Provisioning logs updated and optionally surfaced to iRequest/BI.

* * *

## 10. Attestation & Compliance Design

### 10.1 Campaign Types

- **Entitlement Review Campaigns**

    - Quarterly reviews of:

        - Entra RBAC groups (including ELZ groups).
        - Entra built-in roles (where assigned).
        - M365 role groups (where in scope).
    - Reviewers: group/role owners (Workstream leads, service owners).
- **Account Review Campaigns**

    - Quarterly or semi-annual review of:

        - B2B identities (Identity Type = B2B User).
        - Service accounts.
    - Reviewers: line managers (for staff-linked accounts) and application/service owners.

### 10.2 Actions & Downstream Effects

- **Revoke entitlement** in a campaign:

    - SailPoint workflow removes the account from the relevant group/role/rolegroup in Entra.
    - Provisioning transaction logs updated.
- **Revoke B2B account**:

    - SailPoint deletes the Entra B2B account (guest user) and updates the identity warehouse.
    - Any dependent entitlements are also removed.

### 10.3 Exclusions & Birth-Right Access

- Groups that are:

    - Birth-right (e.g. partner base groups), or
    - Derived via nested membership not requestable via iRequest  
are flagged such that:
    - `iRequest != Y` and/or excluded by SailPoint’s existing exclusion rule.
- This ensures that only **requestable** entitlements are in scope for attestation campaigns, avoiding noise.

### 10.4 Reporting and Evidence

- Attestation decisions and provisioning changes are:

    - Logged in SailPoint (campaign evidence, decision history).
    - Exposed to BI or reporting solutions as required for audit.
- Campaign definitions and schedules are owned by the IDM team and approved by CISO.

* * *

## 11. Non-Functional Requirements (NFRs)

### 11.1 Performance

- **Target**:

    - B2B creation + invite + base group assignment: &lt; X minutes under normal load.
    - RBAC group or role assignment: typically &lt; 5 minutes end-to-end (iRequest to Entra).
- Bulk operations (e.g. CSV uploads of multiple users/groups) are queued and processed in batches; SLAs may be longer but are predictable.

### 11.2 Scalability

- Designed to support:

    - Thousands of B2B users across multiple partners.
    - Hundreds of RBAC groups, Entra roles and M365 role groups.
- SailPoint tasks (aggregation, provisioning, campaigns) are tuned using partitioning and scheduling.

### 11.3 Availability & Resilience

- iRequest and SailPoint follow their own HA/DR patterns.
- If Entra Graph is unavailable:

    - Requests queue in SailPoint with retry behaviour.
    - iRequest displays pending status; no manual instructions to use Azure Portal except in defined break-glass situations (documented in runbooks).

### 11.4 Audit, Logging & Retention

- All key operations (B2B lifecycle, entitlement changes, campaign revocations) are audited in SailPoint.
- Error conditions are logged with sufficient detail (identity, entitlement, error code, timestamp).
- Retention:

    - Identity and entitlement history retained inline with AIB’s security and regulatory requirements (e.g. ≥ 7 years for privileged access evidence).

* * *

## 12. Operational & Support Model

### 12.1 Support Responsibilities

| Area | Team / Owner |
| --- | --- |
| SailPoint platform & connector | AIB IDM / Infosys SailPoint Team |
| iRequest forms & workflows | iRequest Service Engineering (KTSL) |
| Entra ID roles & groups | Entra Admin / Cloud Platform Team |
| B2B partner configuration | IDM + Relationship Managers |

### 12.2 BAU Processes

- **Onboarding new partner**:

    - Create partner base group in Entra.
    - Configure CA policies.
    - Add partner to TPAA form lists and whitelists.
- **Changing group/role metadata**:

    - IDM updates Owner, Deputy, privileged, iRequest flag and logical app mappings.
    - Changes flow into iRequest lookups and attestation scopes.
- **Handling failed provisioning**:

    - IDM monitors SailPoint provisioning failures.
    - Manual work item queue for IDM workgroup; remedial action taken and item closed.

### 12.3 Runbooks

Runbooks (operational procedures) will be maintained in AIB’s knowledge platform and cover:

- B2B invite failure and retry.
- RBAC assignment failures.
- Incorrect manager or end date – use of iRequest processes for manager change and extension.
- Emergency removal of B2B users (on-demand via TPAA).

* * *

## 13. Environments, Release & Migration Strategy

### 13.1 Environment Mapping

| SailPoint Env | Entra Env | Provisioning State |
| --- | --- | --- |
| SP Dev | Entra Test | Provisioning enabled |
| SP PP | Entra Prod | Provisioning disabled (test only) |
| SP Prod | Entra Prod | Provisioning enabled |

iRequest non-prod environments are aligned accordingly.

### 13.2 Deployment Approach

- Custom connector and plugins are:

    - Developed and tested in SP Dev.
    - Promoted to SP PP for integration/UAT.
    - Deployed to SP Prod after change approvals (CAB) and ARB/TDA acceptance.
- Configuration changes (forms, workflows, metadata) follow AIB SDLC and change management.

### 13.3 Migration from Existing Azure AD Application

- Existing “Azure AD” application in SailPoint is replaced by new “Entra ID” application.
- Migration steps:

    - Configure and test new Entra connector in Dev/PP.
    - Perform controlled re-aggregation of accounts and entitlements.
    - Validate correlation and identity mappings.
    - Flip production provisioning from old app to new app during a controlled change window.

* * *

## 14. API & Event Changes

*(Fill this section as needed to align with AIB API governance; below is a suggested minimal content.)*

### 14.1 APIs

| Domain / Owner | API URI (Logical) | Description | Methods |
| --- | --- | --- | --- |
| Identity / SailPoint | `/api/b2b/users` | B2B lifecycle (create, update, delete) | POST, PUT, DELETE |
| Access / SailPoint | `/api/entra/groups` | RBAC group membership management | POST |
| Access / SailPoint | `/api/entra/pim/roles` | PIM built-in role eligibility assignments | POST, DELETE |
| Access / SailPoint | `/api/entra/rolegroups` | M365 role group assignments | POST, DELETE |

### 14.2 Events

If required, SailPoint can publish events (e.g. via existing patterns) on:

- Successful B2B creation/deletion.
- Entitlement add/remove.
- Attestation revocation outcome.

* * *

## 15. Tech Debt

At this stage:

- No deliberate new technical debt is introduced by this design.
- Legacy patterns (manual B2B, manual RBAC updates) are being **retired**, reducing existing tech debt in Identity operations.
- Any compromises (e.g. using a PowerShell script for M365 compliance role aggregation) are documented with a view to replace them with native connector capabilities in future SailPoint/Entra releases.

* * *

## 16. New Technology Registration

No new products are introduced. Existing platforms (SailPoint, iRequest, Entra ID, CyberArk) are reused.  
If new SailPoint connector versions or additional libraries are introduced, they will be registered as per AIB Product Registration process.

* * *

## 17. Decision Options and Rationale

*(Keep your existing table; you already have a solid options analysis comparing manual processes, native Entra capabilities and SailPoint-based integration.)*

* * *

## 18. Requirements Traceability Matrix (RTM – Summary)

A full RTM will be maintained (e.g. in Excel or Jira), mapping each requirement (#1–#98) to design sections and components.

Example structure:

| Requirement ID | Short Name | HLD Section(s) | Component(s) |
| --- | --- | --- | --- |
| 1–7 | B2B user add/manage | 3.1, 8.2, 9.2, 9.5 | SailPoint, Entra Connector |
| 21–23 | Partner base groups & invite restrictions | 3.2, 3.5, 9.5, 13.3 | Entra, SailPoint, iRequest |
| 36–37, 46 | Entra built-in & M365 roles | 3.2, 8.2, 9.2, 10.1 | SailPoint, Entra, iRequest |
| 42, 49–52, 96–98 | Quarterly attestation & B2B compliance | 10, 8.2.2, 11, 12 | SailPoint |
| 79–82 | Connector credentials & SPAdmin | 3.4, 3.6, 11 | SailPoint, CyberArk |
| 80 | Environment mapping | 13.1 | All |

* * *

## 19. Glossary

*(Keep your existing glossary, with any additions for Purview/M365 roles if helpful.)*